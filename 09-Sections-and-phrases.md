![](xanakis.jpg?raw=true)

### Differentiation of parts

This is an involved subject.  Ideally, the different parts of a composition are distinct.  If the piece starts slow (i.e. with a low note density per measure - not tempo change), then the next section should be more dense, then less again. Start quiet and soft? Follow with loud.  If a part is staccato and edgy, it may be followed by a smooth legato section.  Low register first, then higher register next.  Etc, etc.  If a piece never changes, it is monotonous!

However that being said, consider ["Thursday Afternoon"](https://www.youtube.com/watch?v=TTHF2Dfw1Dg) by Brian Eno. Brilliant.

[Example 1](../blob/main/ex-09-01.pl) (legato/staccato)

### Modulo arithmetic

If we want to stay within a range, say the chromatic scale of all notes, use the `%` operator:

```perl
use Data::Dumper::Compact qw(ddc);
use Music::Scales qw(get_scale_notes);
my @notes = get_scale_notes('C', 'chromatic');
my %tritones = map { $notes[$_] => $notes[ ($_ + 6) % @notes ] } 0 .. $#notes;
print ddc(\%tritones);
```

### Alternation math

If we want to change phrases every other iteration (of `$i` as in the above example), we can also use the `%` operator:

```perl
if ($i % 2 == 0) {
  $score->n('qn', $pitch);
  $score->r('qn');
}
else {
  $score->n('hn', $pitch);
}
```

### Counting beats

If we want to count quarter-notes, do this with [MIDI::Util](https://metacpan.org/pod/MIDI::Util):

```perl
use MIDI::Util qw(dura_size);
...
my $count = 0;
...
$score->n($duration, $pitch);
$count += dura_size($duration);
```

### Do something statistically

   - With [Math::Random::Discrete](https://metacpan.org/pod/Math::Random::Discrete), as mentioned earlier, or [List::Util::WeightedChoice](https://metacpan.org/pod/List::Util::WeightedChoice)

   - With [Statistics::Distribution::Generator](https://metacpan.org/pod/Statistics::Distribution::Generator)

### Do something evolutionary

   - With [AI::Genetic::Pro](https://metacpan.org/pod/AI::Genetic::Pro)

### Do something "quantum"

   - With, for instance [Quantum::Superpositions::Lazy](https://metacpan.org/pod/Quantum::Superpositions::Lazy)

### Do something with motif fragments

#### Exhibits A & B

[in-c-randomized](https://github.com/ology/Music/blob/master/in-c-randomized)

[dice-game](https://github.com/ology/Music/blob/master/dice-game)