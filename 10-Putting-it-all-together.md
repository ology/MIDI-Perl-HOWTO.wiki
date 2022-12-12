### Examples in the wild

#### Exhibit A

[blue-monk](https://github.com/ology/Music/blob/master/blue-monk) (Not an algorithmic composition, but illustrative nonetheless.)

#### Exhibit B

[drum-circle](https://github.com/ology/Music/blob/master/drum-circle)

#### Exhibit C

[polygenic](https://github.com/ology/Music/blob/master/polygenic)

#### Exhibit D

[chordal](https://github.com/ology/Music/blob/master/chordal)

#### Exhibits E

[progressive](https://github.com/ology/Music/blob/master/progressive) and [algo-progression](https://github.com/ology/Music/blob/master/algo-progression)

#### Exhibits F

* Here is my detailed write-up (with audio) of a handy, jazz improv [practice tool](https://ology.github.io/2022/11/25/twelve-bar-jazz-practice/).

* And here is its cousin: [Rock-Tool](https://github.com/ology/Rock-Tool)

### What to do with the results?

   - Import into a [digital audio workstation](https://en.wikipedia.org/wiki/Digital_audio_workstation) (DAW).

   - Reassign better patches.

   - Add better drums.

   - Use the generated MIDI bits within a larger composition.

   - Turn into an MP3 on the command-line:

`timidity foo.mid -Ow -o - | ffmpeg -i - -acodec libmp3lame -ab 64k foo.mp3`
