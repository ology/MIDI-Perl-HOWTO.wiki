![](../blob/main/choose-balls.jpg?raw=true)

### Named notes vs MIDI pitch numbers

For MIDI-Perl "C4" and "60" are identical.

### Pre-determined

We really don't have to select anything at all.  Rather, we can just add the right notes to the score.

```perl
for my $note (qw(C4 F4 G4 C5)) {
    $score->n('qn', $note);
}
```

But this page is about selection...

### At random

[Example 1](../blob/main/ex-04-01.pl)

### Within a scale

   - With [Music::Scales](https://metacpan.org/pod/Music::Scales)

[Example 2](../blob/main/ex-04-02.pl)

### Within an array of scales

[Example 3](../blob/main/ex-04-03.pl)

### Converting note formats

   - With [Music::Note](https://metacpan.org/pod/Music::Note)

[Example 4](../blob/main/ex-04-04.pl)