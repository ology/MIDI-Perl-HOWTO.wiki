* Setting channels, patches, and note volume

Use the [MIDI::Util](https://metacpan.org/pod/MIDI::Util) set_chan_patch($score, $channel, $patch) function to set the channel and the patch.

To set an individual note volume, add `'v' . $num` as an argument to the `$score->n()` method.

[Example 1](../blob/main/ex-03-01.pl)

* Tempo as "beats per minute"

[Example 2](../blob/main/ex-03-02.pl)

* MIDI control change messages