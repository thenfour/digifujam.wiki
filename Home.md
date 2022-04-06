Welcome to the digifujam wiki!

# intro

* dance
* cheer
* graffiti

# tour

* rooms
* identity / name / color

# sampled instruments



# Sequencer Mapping / Arpeggiator Modes

A step sequencer is not an arpeggiator, but 7jam's sequencer is flexible enough that it can be transformed to do an arpeggiator's job,
and a lot of things in between. The green area of the sequencer toolbar is where this is configured.

The main parameter here is `MODE`

![image](https://user-images.githubusercontent.com/3672094/161979994-4375692c-2e96-4544-b683-e5cef801b1dd.png)

## Sequencer mode

This is the basic sequencer mode, it's a looping step sequencer. It plays the notes in the pattern as they were written. Notes you play on your keyboard will play like normal, independent of the sequencer.

## Transposing Sequencer Mode

This plays the sequence as it's written, except the whole sequence gets transposed to the key you are playing on your keyboard. You can specify a base note (if the pattern is in C, then base note would be C).

![image](https://user-images.githubusercontent.com/3672094/161980855-66b4fd12-0120-43ed-b01b-6ace222967b5.png)


For example if you write a bassline in C, set the base note to C4. When you play C4 on your keyboard, the sequence plays as it's written. If you play D4, the sequence gets transposed up 1 whole tone so it's now in D.

If you're playing multiple notes on your keyboard, the lowest note will be used in this calculation.

This would be useful if you really want to specify transposition by playing a single note. If you want the sequence to follow a whole harmonic scale, then you can choose either `Chord Scale`, `Transposing Chord Scale`, `Spread`, `Fill Up`, or `Fill Down` modes.

## Chord Scale Mode

The chord you play on your keyboard determines the allowed notes in the "scale", and individual sequencer notes are adjusted to conform to that scale. It does not therefore matter which octave you play your chord in; sequenced notes will never move more than 6 semitones away from their original location. That's why the "octave restrict" button is not available in this mode.

Examples:

* A sequence like `C4 D4 E4`. You hold on your keyboard `C4 D4 Eb4`. The resulting sequence will output `C4 D4 Eb4`. The `E` got adjusted to `Eb`.
* A sequence like `C4 D4`. You hold on your keyboard `D5 F#5`. The resulting sequence will output `D5 F#5`. Both notes got adjusted. Octave did not change despite playing higher on your keyboard.
* A sequence like `C4 D4`. You hold on your keyboard `C4`. The resulting sequence will output `C4`. Both notes' nearest "chord tone" is `C4`.

This is geared towards accompaniment or melody parts, where you just want to be able to conform to a scale, and want to keep the original sequencer note as closely as possible.

## Transposing Chord Scale Mode

This combines `Chord Scale` and `Transposing Sequencer` modes together. The sequence is transposed based on your lowest playing note, and then each individual note is adjusted to conform to one of the notes you're playing on your keyboard.

This would be good for bass lines, where the base note is very important to changing harmony.



## Spread Mode

The chord you play on your keyboard gets stretched to fill the notes specified in the sequencer. So the bottom note that appears in the sequence will be the bottom note you're holding on your keyboard. And the top note will be the top note. And everything in between is interpolated.

Example:

* Sequence is `C4 D4 E4`. You hold on your keyboard `A#4 F5 A#5`. The output will be `A#4 F5 A#5`. `C4` gets mapped to your lowest note, which is `A#4`, etc.
* Sequence is `C4 D4`. You hold on your keyboard `E4 G4 B4`. The output will be `E4 B4`. The lowest and highest notes got mapped, but the sequence doesn't contain any middle note so the `G4` gets removed.
* Sequence is `C4 D4 E4 G4`. You hold on your keyboard `C#4 D#4`. The output will be `C#4 D#4`.

The concept of "lowest note in the sequence" and "highest note in the sequence" are across the entire pattern, not just each vertical chord.

Closely related to `Chord Scale` mode, but some significant differences.

* PROS: This mode lets you effectively replace a voicing with your own, so you have more control over the output.
* CONS: It does not play as nicely with any "`transposing`" mode, because the base note will get included in the voicing. In that case better to use `Chord Scale`, `Transposing Chord Scale`, `Fill Up`, or `Fill Down` modes.

## Fill Upwards Mode

This is getting closer to arpeggiator territory. Notes that you hold on your keyboard are mapped to notes in the sequencer, from bottom to top, one by one. And when the sequence runs out of held notes, it repeats your chord up an octave. Because sequences tend to have more notes than you're playing live, this tends to spread your notes over a wide range. When that happens, things shift octaves to center over the original notes.

Examples:

* Sequence: `C4 D4 E4`, You play on your keyboard `F4 G4 A4`. Output: `F4 G4 A4`. All 3 notes got mapped in sequence to your playing notes, from lowest to highest.
* Sequence: `C4 D4 E4`. You play on your keyboard `F4 G4`. Output: `F4 G4 F5`. The first 2 notes got mapped as above. But `E4` wraps back around to the first note you're playing (`F4`), and it gets placed up an octave. Thus `F5`.
* Sequence: `C4 D4 E4 F4 G4 A4`. You play on your keyboard `F4 G4`. Output: `F3 G3 F4 G4 F5 G5`. Your mapped notes start to extend pretty high, so 7jam shifts the output down an octave to center over the original notes.

This would be fine for bass lines, almost acting like the `Transposing` modes without having to specify a base note. But it breaks down if the base note is somewhere in the middle of the pattern. Therefore I don't recommend it for bass lines. There, better to use `Transposing Chord Scale` or just `Transposing Sequence`.

This is more suited as an arpeggiator mode, which follows the sequenced shape closely, and allows octave repetition.

## Fill Downwards Mode

This is exactly the same as `Fill upwards` mode, except the mapping happens from top to bottom. There won't really be much difference in the overall behavior except it will be clearer what the top note is.

## Arpeggiator modes

All of the `Arpeggiator: ` modes completely ignore the notes in the sequencer. They just use the shape and rhythm of the sequenced pattern to play the notes you're holding, in a predetermined order.

It's far from static though, because polyphony and note length in the sequence can produce pretty rich stuff you'll never get out of a real arpeggiator.

And with the octave restrict mode, it becomes even more dynamic, sticking to the range of the original sequence. If you're sidechaining to multiple sequencers this way, things get dynamic & wild.

An interesting behavior of this is that notes are played in sequence, without any concept of where it is in the sequencer pattern. So if the sequencer has 4 notes, and you're holding 3 notes on your keyboard, then things are different every other loop of the sequence. Example: Sequence is `C4 D4 E4 F4`. You are holding `F#5 G#5 A#5`. The output will be like, `F#5 G#5 A#5 F#5 | G#5 A#5 F#5 G#5 ` etc.


## Random Mode

For each sequenced note, plays a randomly chosen note that you're playing on your keyboard. With octave restrict enabled, it at least tries to keep to the range of the original sequence.

I haven't found a good use for this but it's here for completeness.

## As Played Mode

Outputs the exact chord you're playing on your keyboard, for every note of the sequenced pattern. Basically you get what you're playing, but snapped to the rhythm of the sequencer. It's effectively a quantizer.


# Sequencer Mapping Sidechaining

When the sequencer is in an arpeggiator mode, or otherwise wants MIDI input to perform mapping (i.e. anything that's not normal `Sequencer mode`), you have the option of side-chaining that MIDI input to a different instrument. In other words, you can make a sequence in 1 instrument, and have it be controlled by another.

A specific practical example: Someone is playing big piano chords but you can't keep up. You take the bass instrument, make a simple sequence and set it up as `Transp Chord Scale`, and then sidechain it to the piano. Now your bassline is playing in perfect harmony with the piano.

There are a couple ways to do this.

## First, the least obvious but most useful

<kbd>SHIFT</kbd>+<kbd>Click</kbd> the little blue sequencer indicator to set the seq sidechain to the instrument you're holding. It will switch from blue to red, and you now feed MIDI input to that sequencer. This only is available when all of the following conditions pass:

1. You're controlling an instrument
2. The other instrument is not being controlled by anyone
3. The other instrument's sequencer is ready to play and configured with a mode which accepts MIDI input (its indicator will be blue in this case).

![image](https://user-images.githubusercontent.com/3672094/161995968-53c161fc-d29a-4dd9-a688-53fe1af572a4.png)

See above:

* Acoustic pianos has a dotted border: This means it's a sidechain input source.
* Electric Pianos is in sequencer mode (green indicator); cannot be sidechained.
* Acoustic guitars has a gray indicator meaning the sequencer is turned off
* Electric Guitars has a blue indicator so it can be sidechained by <kbd>SHIFT</kbd>+<kbd>Click</kbd>
* Brass Solo has a red indicator; its input is sidechained (in this example, from Acoustic pianos)

Note: <kbd>CTRL</kbd>+<kbd>Click</kbd> the indicator to reset it and stop sidechaining for that instrument.

## From the sequencer editor

![image](https://user-images.githubusercontent.com/3672094/161996966-96f9bf26-c316-4429-95cf-3f74b935980b.png)

Here, sidechain is enabled, indicated by the red `SC` button. Click to set the MIDI input to some other instrument. <kbd>CTRL</kbd>+<kbd>Click</kbd> to reset it and stop listening to other instruments for MIDI input.




# Sequencer Latching Modes

All the arpeggiation / mapping modes except `Sequencer mode` depend on you playing your keyboard for MIDI input, in order to perform a mapping. There are various ways of "holding" or "latching" the notes you're playing, so you can take your hand off the keyboard and keep your mapping going.

## Off

Notes do not latch. You can use the sustain pedal of course, but you'll also be sustaining the instrument's playing notes.

## Play sequencer

Like `OFF` mode, but when you aren't playing notes, the sequence plays as-written.

## Sustain pedal latch

The problem with using a sustain pedal to latch notes is that the synthesizer will also sustain its notes, which is unlikely what you want. This mode disables the sustain pedal in your instrument, so you're free to use it for latching notes.

## Sustain pedal latch + Sequencer

Same as `Sustain pedal latch` but when all notes are off, the sequence plays as-written.

## Auto

Sustain pedal is not used for latching. Instead, keys you play are "sticky". You can just press a chord, let it go, and it keeps playing. There is more magic to it than that but it should be intuitive.

To release all notes, double-tap any key.


## Auto + Sequencer

Same as `Auto` mode, but when all notes are off, the sequence plays as-written.

# sequencer

# quantization

# room patches

# synthesizer usage

# radio

# persistent identity

# user roles, performances, moderation

# moderation features

# discord integration

# hotkeys

# error reporting features

# latency
## monitoring
## Windows 10

go to control panel sound settings, select device, "configure", and make sure you're on Stereo (not surround).