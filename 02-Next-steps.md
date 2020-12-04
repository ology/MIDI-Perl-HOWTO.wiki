### Playing a MIDI file

   - With [VLC](https://www.videolan.org/vlc/index.html) in a GUI

   - On the command-line with [timidity](http://timidity.sourceforge.net/)

   `> timidity ex-01-04.pl.mid`

   `> timidity -c ~/timidity.cfg ex-01-04.pl.mid`

   ```
   > cat ~/timidity.cfg
   # https://timtechsoftware.com/general-midi-soundfont-download/
   soundfont /Users/gene/Downloads/GeneralUser_GS_SoftSynth_v144.sf2
   ```

### Using subroutines for tracks, and playing them simultaneously

[Example 1](../blob/main/ex-02-01.pl)