![](chord-harmony.jpg?raw=true)

### Constructing chords at random - Oof!

[Example 1](../blob/main/ex-08-01.pl)

### Constructing chords by name

[Example 2](../blob/main/ex-08-02.pl)

Here, the handy [Music::Chord::Note](https://metacpan.org/pod/Music::Chord::Note) module is used.

Another option, if wanting to construct guitar chords, is to use the [MIDI::Chord::Guitar](https://metacpan.org/pod/MIDI::Chord::Guitar) module.

#### Exhibit A

[modal-chords](https://github.com/ology/Music/blob/master/modal-chords)

#### Exhibit B

[autumn-leaves](https://github.com/ology/MIDI-Chord-Guitar/blob/main/eg/autumn-leaves)

### Use a dyad

Sometimes a dyad (2-note "chord", like the I and V notes) suffices to give the impression that chords are happening if there is a melodic line, which effectively adds the third note.

[Example 3](../blob/main/ex-08-03.pl)

### Inversions

Say we have a chord like C major (C4-E4-G4), and we want the first or second inversion.  Sure, we *could* just rewrite it to be E4-G4-C5 or G4-C5-E5.  But that's not programming (and in this case, *gymnastics*).

[Example 4](../blob/main/ex-08-04.pl)

### Neo-Riemannian operations

Perform Neo-Riemannian operations on major and minor triads, and seventh chords with the excellent [Music::NeoRiemannianTonnetz](https://metacpan.org/pod/Music::NeoRiemannianTonnetz) module.

And here is an example: [nro](https://github.com/ology/Music/blob/master/nro)

And here is a not-so-simple example: [nro-chain](https://github.com/ology/Music/blob/master/nro-chain)

### Chord progressions

This is what we are really after.  Here is an example of a randomized state machine that selects chords from the major scale using the default settings of the [Music::Chord::Progression](https://metacpan.org/release/Music-Chord-Progression) module:

[Example 5](../blob/main/ex-08-05.pl)

#### Exhibit C

[chord-melody](https://github.com/ology/Music/blob/master/chord-melody)

### Allowed instrument voicings

If we are to write a piece for the oboe patch, we should code such that the range of notes is within the possibilities for an oboe.  "The commonly accepted range for the oboe extends from B♭3 to about G6", according to [wikipedia](https://en.wikipedia.org/wiki/Oboe).  Same goes for the all other instruments.