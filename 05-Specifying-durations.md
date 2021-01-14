![](slide-rule.jpg?raw=true)

### MIDI-Perl shortcuts

MIDI-Perl has typing shortcuts for note duration values.  For a quarter-note this is 'qn'.  For a whole-note this is 'wn'.  A dotted half-note is indicated with 'dhn'.  An eighth-note triplet is indicated with 'ten'.

Also, for completeness sake, MIDI duration can be given as `'d' . $num`, where `$num` can be any integer from 1 on up.  A quarter-note is equal to `d96`.  But in this tutorial, we will be concerned with the traditional valued, note duration shortcuts as previously described.

Please use the [midi-simple-dump](https://github.com/ology/Music/blob/master/midi-simple-dump) program to inspect these values (and more). Hunting through the MIDI-Perl documentation can leave you scratching your head...

### Higher resolution note durations

For finer grained note durations, like 32nd, 64th, and 128th notes, use the [Music::Duration](https://metacpan.org/pod/Music::Duration) module.  These are given the typing shortcuts 'y', 'x', and 'o' respectively.  So for example, 'yn' would be a 32nd note, and 'ton' would be a 128th note triplet!

[Example 1](../blob/main/ex-05-01.pl) (And try replacing "Music::Duration" with "MIDI::Simple", then re-run.)

### Duration partitions

A span of length (like a measure of 4 beats) can be partitioned into smaller fragments with the [Music::Duration::Partition](https://metacpan.org/pod/Music::Duration::Partition) module, thus making a rhythmic motif.

[Example 2](../blob/main/ex-05-02.pl)