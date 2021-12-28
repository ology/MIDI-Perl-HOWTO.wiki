![](single-notes.jpg?raw=true)

### Random!

Please refer to the examples [1](../blob/main/ex-04-01.pl), [2](../blob/main/ex-04-02.pl), and [3](../blob/main/ex-04-03.pl) on the [Selecting pitches](https://github.com/ology/MIDI-Perl-HOWTO/wiki/04-Selecting-pitches) page.

### By logical choice…

   - With [Music::VoiceGen](https://metacpan.org/pod/Music::VoiceGen)

[Example 1](../blob/main/ex-07-01.pl)

### By mathematical computation

   - With [Music::Voss](https://metacpan.org/pod/Music::Voss)

#### Exhibit A

[kiloparsec](https://github.com/ology/Music/blob/master/kiloparsec)

### Bass-lines versus lines in higher registers

For a bass-line we should make sure it does not conflict in an ugly way with other parts.  To achieve this we can have it only play notes in say, a [pentatonic scale](https://en.wikipedia.org/wiki/Pentatonic_scale), as is done in the [#3 example](../blob/main/ex-04-03.pl) above.  Also, bass notes tend to be held longer, say for a whole or half-note.  Too many quick notes for a long time, and it sounds like a solo!

   - With [MIDI::Bassline::Walk](https://metacpan.org/pod/MIDI::Bassline::Walk) for jazz-like playing

Exhibit B

[algo-progression](https://github.com/ology/Music/blob/master/algo-progression)

### Phrasing and pauses

This bit requires creativity and cannot really be programmed!  But, that being said, phrases *can* be generated with the previously covered [partitioning module](https://metacpan.org/pod/Music::Duration::Partition) combined with logical pitch generation...

### Traditional counterpoint techniques

   - With [Music::MelodicDevice::Transposition](https://metacpan.org/pod/Music::MelodicDevice::Transposition)

   - With [Music::MelodicDevice::Inversion](https://metacpan.org/pod/Music::MelodicDevice::Inversion)

   - With [Music::MelodicDevice::Ornamentation](https://metacpan.org/pod/Music::MelodicDevice::Ornamentation)

   - With [Music::Canon](https://metacpan.org/pod/Music::Canon)

Exhibit C

[single-note-line](https://github.com/ology/Music-MelodicDevice-Inversion/blob/main/eg/single-note-line)

Exhibit D

[ode-to-joy](https://github.com/ology/Music-MelodicDevice-Ornamentation/blob/main/eg/ode-to-joy)