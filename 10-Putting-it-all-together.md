### Exhibit A

[drum-circle](https://github.com/ology/Music/blob/master/drum-circle)

### Exhibit B

[polygenic](https://github.com/ology/Music/blob/master/polygenic)

### Exhibit C

[chordal](https://github.com/ology/Music/blob/master/chordal)

### What to do with the results?

   - Import into a [digital audio workstation](https://en.wikipedia.org/wiki/Digital_audio_workstation) (DAW)

   - Reassign better patches

   - Add better drums

   - Imagination!

   - Turn into an MP3 on the command-line

`timidity -c ~/timidity.cfg foo.mid -Ow -o - | ffmpeg -i - -acodec libmp3lame -ab 64k ~/Music/foo.mp3`
