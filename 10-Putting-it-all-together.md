* Exhibit A

[polygenic](https://github.com/ology/Music/blob/master/polygenic)

* Exhibit B

[chordal](https://github.com/ology/Music/blob/master/chordal)

* What to do with the results?

   - Turn into an MP3 on the command-line

`timidity -c ~/timidity.cfg foo.mid -Ow -o - | ffmpeg -i - -acodec libmp3lame -ab 64k ~/Music/foo.mp3`

   - Import into a digital audio workstation (DAW)

   - Reassign better patches

   - Add better drums

   - Imagination!