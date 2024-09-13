7jam hosts an [Icecast2](https://icecast.org/) server which acts as a radio.

Rooms have a fixed equalizer & metadata display. Enable these with the admin controls.

**In order to stream to 7jam, you will to obtain the password from a mod.**

## Streaming to 7jam from foobar2000 (Windows only)

[TODO]

## Streaming to 7jam from [Mixxx](https://mixxx.org/) (Windows, Linux, MacOS)

1. In Mixxx settings, under Live Broadcasting, create a new Connection.

<img width="1209" alt="image" src="https://github.com/user-attachments/assets/1510a9a8-48ba-4b3b-bedb-2c61d0fed768">

2. Set the following settings:
  * Type: Icecast 2
  * Host: `radio.7jam.io`
  * Port: `42200`
  * Login: `source`
  * Mount: `/7jam`
  * Password: the password
  * Format (under "Encoding"): Ogg Vorbis

3. Fill in Stream Info. `Stream name` and `Description` are shown live on 7jam.
<img width="907" alt="image" src="https://github.com/user-attachments/assets/5c74daa8-5268-4e5d-83d2-0ca68aa29fca">

4. Check "Dynamically update Vorbis metadata". 
<img width="309" alt="image" src="https://github.com/user-attachments/assets/e0c38c54-02ed-4272-bae7-d01bfbadecfa">

5. When you are ready to stream, click the "On Air" button in the top-right of the UI.

## Streaming to 7jam manually with IceS and curl (Linux, MacOS, requires terminal)

For a more barebones approach, you can stream directly using Icecast's own project, IceS. Download and extract the package from https://icecast.org/ices/ , which will create a folder called `ices-3.0.2`. From a terminal, run:

```bash
$ cd path/to/where/you/extracted/ices-3.0.2
$ ./configure
$ make
$ sudo make install
$ type ices
```

There are many ways to use `ices`, but the simplest by far is "playlist mode", where you create a text file representing tracks to play. To use playlist mode, we first create a playlist, say in `playlist.txt`, containing paths to your tracks, one per line:

```
my-cool-track-1.ogg
my-cool-track-2.ogg
my-cool-track-3.ogg
```

Then, create an XML configuration for ices file similar to:

```xml
<?xml version="1.0"?>
<ices>
    <background>0</background>

    <loglevel>4</loglevel>
    <consolelog>1</consolelog>

    <stream>
        <!-- metadata used for stream listing (not currently used) -->
        <metadata>
            <name>Stream name to be displayed</name>
            <genre>DIGIFU</genre>
            <description>Stream description to be displayed</description>
        </metadata>

        <input>
            <module>playlist</module>
            <param name="type">basic</param>
            <param name="file">/path/to/your/playlist.txt</param>
            <!-- random play -->
            <param name="random">0</param>
            <!-- if the playlist get updated that start at the beginning -->
            <param name="restart-after-reread">0</param>
            <!-- if set to 1 , plays once through, then exits. -->
            <param name="once">1</param>
        </input>

        <instance>
            <!-- Server details:
                You define hostname and port for the server here, along with
                the source password and mountpoint.  -->
            <hostname>radio.7jam.io</hostname>
            <port>42200</port>
            <password>[enter the password here]</password>
            <mount>/7jam</mount>
            <yp>0</yp>   <!-- allow stream to be advertised publicly on YP, default 0 -->

            <reconnectdelay>2</reconnectdelay>
            <reconnectattempts>5</reconnectattempts> 

            <maxqueuelength>500</maxqueuelength>

            <encode>
                <nominal-bitrate>256000</nominal-bitrate> <!-- bps. e.g. 64000 for 64 kbps -->
                <samplerate>48000</samplerate>
                <channels>2</channels>
            </encode>
        </instance>

	</stream>
</ices>
```

You can copy most of this verbatim, but be sure to enter the password, and set the stream name and description that you would like to be shown on the site.

To start your stream, simply run `ices path/to/your/xml/file.xml`.

Metadata is **updated manually, through an HTTP request, in real time**. This is what the foobar2000 plugin and Mixxx do in the background. Copy the following into a file called `7jam-meta.sh`:

```bash
#!/usr/bin/env bash

pass="$1"; shift
title="$1"; shift
artist="$1"; shift

curl --get -D- -u source:"$pass" \
  --data-urlencode mode=updinfo \
  --data-urlencode mount=/7jam \
  --data-urlencode title="$title" \
  --data-urlencode artist="$artist" \
  https://radio.7jam.io/admin/metadata.xsl
```

To update the title/artist metadata on the site, run:

```bash
$ bash 7jam-meta.sh thepasswordgoeshere 'new title' 'new artist'
```