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

### Doing something by probability

   - With [Math::Random::Discrete](https://metacpan.org/pod/Math::Random::Discrete) or [List::Util::WeightedChoice](https://metacpan.org/pod/List::Util::WeightedChoice)

   - With [Statistics::Distribution::Generator](https://metacpan.org/pod/Statistics::Distribution::Generator)

### Doing something evolutionary

   - With [AI::Genetic::Pro](https://metacpan.org/pod/AI::Genetic::Pro) 

### Counting beats

```perl
my $count = 0;
my $sizes = { %MIDI::Simple::Length };
...
$count += $sizes->{$duration};
```
