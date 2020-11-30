### Differentiation of parts

This is an involved subject.  Ideally, the different parts of a composition are distinct.  If the piece starts slow (i.e. with a low note density per measure - not tempo change), then the next section should be more dense, then less again, etc.  If a part is staccato, it may be followed by a legato section.  If a piece never changes, it is monotonous!

[Example 1](../blob/main/ex-09-01.pl)

### Alternation math

```perl
if ($i % 2 == 0) {
  $score->n('qn', $pitch, $vol);
  $score->r('qn');
}
else {
  $score->n('hn', $pitch, $vol);
}
```

### Counting beats

```perl
my $count = 0;
my $sizes = { %MIDI::Simple::Length };
...
$score->n($duration, $pitch);
$count += $sizes->{$duration};
```

### Doing something by probability

   - With [Math::Random::Discrete](https://metacpan.org/pod/Math::Random::Discrete) or [List::Util::WeightedChoice](https://metacpan.org/pod/List::Util::WeightedChoice)

   - With [Statistics::Distribution::Generator](https://metacpan.org/pod/Statistics::Distribution::Generator)

### Do something evolutionary

   - With [AI::Genetic](https://metacpan.org/pod/AI::Genetic) or [AI::Genetic::Pro](https://metacpan.org/pod/AI::Genetic::Pro)

### In the wild

#### Exhibit A

   - With [Music::Interval::Barycentric](https://metacpan.org/pod/Music::Interval::Barycentric)

[barycenter4](https://github.com/ology/Music/blob/master/barycenter4) (beat counting, evolutionary)

#### Exhibit B

   -With [Music::Tension::Cope](https://metacpan.org/pod/Music::Tension::Cope)

[cope-genetic](https://github.com/ology/Music/blob/master/cope-genetic) (beat counting, evolutionary)