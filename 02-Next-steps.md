![](clown-feet.jpg?raw=true)

### Playing a MIDI file

   - With [VLC](https://www.videolan.org/vlc/index.html) in a GUI

   - On the command-line with [timidity](http://timidity.sourceforge.net/)

   `> timidity ex-01-04.pl.mid`

   `> timidity -c ~/timidity.cfg ex-01-04.pl.mid`

   ```
   > cat ~/timidity.cfg
   # https://timtechsoftware.com/general-midi-soundfont-download/
   #soundfont /Users/gene/Music/GeneralUser_GS_SoftSynth_v144.sf2
   # https://member.keymusician.com/Member/FluidR3_GM/index.html
   soundfont /Users/gene/Music/FluidR3_GM.sf2
   ```

### Using subroutines for tracks, and playing them simultaneously

Using filthy globals: [Example 1](../blob/main/ex-02-01.pl)

With proper variable passing: [Example 2](../blob/main/ex-02-02.pl)