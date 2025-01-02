![](single-notes.jpg?raw=true)

### At random!

Please refer to the examples [1](../blob/main/ex-04-01.pl), [2](../blob/main/ex-04-02.pl), and [3](../blob/main/ex-04-03.pl) on the [Selecting pitches](https://github.com/ology/MIDI-Perl-HOWTO/wiki/04-Selecting-pitches) page.

### By interval choice

   - With [Music::VoiceGen](https://metacpan.org/pod/Music::VoiceGen)

[Example 1](../blob/main/ex-07-01.pl)

### By mathematical computation

   - With [Music::Voss](https://metacpan.org/pod/Music::Voss)

Exhibit A

[kiloparsec](https://github.com/ology/Music/blob/master/kiloparsec)

   - With [Math::Random::Discrete](https://metacpan.org/pod/Math::Random::Discrete)

For example, check out the SYNOPSIS of [Music::RhythmSet::Voice](https://metacpan.org/pod/Music::RhythmSet::Voice)

### Bass-lines versus lines in higher registers

For a bass-line we should make sure it does not conflict in an ugly way with other parts.  To achieve this we can have it only play notes in say, a [pentatonic scale](https://en.wikipedia.org/wiki/Pentatonic_scale), as is done in the [#3 example](../blob/main/ex-04-03.pl) above.  Also, bass notes tend to be held longer, say for a whole or half-note.  Too many quick notes for a long time, and it sounds like a solo!

   - With [Music::Bassline::Generator](https://metacpan.org/pod/Music::Bassline::Generator)

Exhibit B

[algo-progression](https://github.com/ology/Music/blob/master/algo-progression)

(And even though its name doesn't give it way, you can use the above Bassline generator module to produce notes in a higher octave. These can then be rhythmically phrased with [Music::Duration::Partition](https://metacpan.org/pod/Music::Duration::Partition) to make a melodic line based on named chords!)

### Phrasing and pauses

This bit requires creativity!  That being said, phrases *can* be generated with the previously covered [partitioning module](https://metacpan.org/pod/Music::Duration::Partition) combined with logical pitch generation...

### Traditional techniques

   - With [Music::MelodicDevice::Transposition](https://metacpan.org/pod/Music::MelodicDevice::Transposition)

   - With [Music::MelodicDevice::Inversion](https://metacpan.org/pod/Music::MelodicDevice::Inversion)

   - With [Music::MelodicDevice::Ornamentation](https://metacpan.org/pod/Music::MelodicDevice::Ornamentation)

   - With [Music::Canon](https://metacpan.org/pod/Music::Canon)

Exhibit C

[inversion](https://github.com/ology/Music-MelodicDevice-Inversion/blob/main/eg/single-note-line)

Exhibit D

[ode-to-joy](https://github.com/ology/Music-MelodicDevice-Ornamentation/blob/main/eg/ode-to-joy)

### Allowed instrument voicings

If we are to write a piece for the oboe patch, we should code such that the range of notes is within the possibilities for an oboe.  "The commonly accepted range for the oboe extends from B♭3 to about G6", according to [wikipedia](https://en.wikipedia.org/wiki/Oboe).  Same goes for the all other instruments.