* Exhibit A

[polygenic](https://github.com/ology/Music/blob/master/polygenic)

* Exhibit B

[chordal](https://github.com/ology/Music/blob/master/chordal)

* What to do with the results?

1. Turn into an MP3 on the command-line

`timidity -c ~/timidity.cfg foo.mid -Ow -o - | ffmpeg -i - -acodec libmp3lame -ab 64k ~/Music/foo.mp3`

2. Import into a digital audio workstation (DAW)

3. Reassign better patches

4. Add better drums

5. Imagination!