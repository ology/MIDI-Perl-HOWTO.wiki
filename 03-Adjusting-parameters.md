![](goes-to-11.jpg?raw=true)

### Setting channels, patches, and note volume

Use the [MIDI::Util](https://metacpan.org/pod/MIDI::Util#set_chan_patch) `set_chan_patch($score, $channel, $patch)` function to set the channel and the patch.

To set an individual note volume, add `'v' . $num` as an argument to the `$score->n()` method, where `$num` is an integer from 0 to 127.

[Example 1](../blob/main/ex-03-01.pl)

### Tempo as "beats per minute"

[Example 2](../blob/main/ex-03-02.pl)

### MIDI control change messages

[These](https://www.midi.org/specifications-old/item/table-3-control-change-messages-data-bytes-2) can be used to set a *few* of the many listed MIDI parameters, like reverb, chorus, and pan.  Unfortunately, things like attack (CC#73) do not seem to work, even if you are using [General MIDI, Level 2](https://en.wikipedia.org/wiki/General_MIDI_Level_2).

```
my $channel = 0; # 0-15
my $pan = 10;
my $pan_value = 63; # 0-127
$score->control_change($channel, $pan, $pan_value);
```

And here's how to set the reverb (CC#91 0-127):

```
my $channel = 0;
my $verb = 91;
my $verb_value = 0; # No reverb
$score->control_change($channel, $verb, $verb_value);
```