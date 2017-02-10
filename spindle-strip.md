`spindle-strip` is a workflow module for [Twine](https://github.com/bbcarchdev/twine) which removes triples which aren't relevant for further processing according to the [rulebase](https://github.com/bbcarchdev/spindle/blob/develop/twine/rulebase.ttl).

You can test `spindle-strip` by using the `dump-nquads` processor:

```
$ twine -Dtwine:workflow=spindle-strip,dump-nquads input.trig
