Welcome to the digifujam wiki!

# intro

* dance
* cheer
* graffiti

# tour

* rooms
* identity / name / color

# sampled instruments



# Sequencer Arpeggiator Modes

A step sequencer is not an arpeggiator, but 7jam's sequencer is flexible enough that it can be transformed to do an arpeggiator's job,
and much more. The green area of the sequencer is where this is configured.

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

## Fill Downwards Mode

## Arpeggiator modes

## Random Mode

## As Played Mode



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