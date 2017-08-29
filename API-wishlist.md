| Parameter | Status | Proposed by? | Description |
| --------- | ------ | ------------ | ----------- |
| `uri`     | Live   |              | Perform an identifier lookup, results in a 30x redirect to the item if found |
| `q`       | Live   |              | Locate items containing the specified text |
| `limit`   | Live   |              | Limit the resultset to _n_ items |
| `offset`  | Live   |              | Return results starting at item #_n_ |
| `media`   | Live   |              | _Restrict_ results to those _Creative Works_ and _Concepts_ which have associated media of the specified class (`any`, `collection`, `dataset`, `video`, `image`, `interactive`, `software`, `audio`, `text`, or class URI) |
| `type`    | Live   |              | _Restrict_ results to those _Creative Works_ and _Concepts_ which have associated media delivered as the specified MIME type (e.g., `text/html`, `audio/mp4`) |
| `for`     | Live   |              | _Include_ media whose _restricted-audience URI_ matches the given URI |
| `score`   | Live   |              | Set the _minimum_ prominence score that items must have to appear in results |
| `mode`    | Live   |              | Set to `autocomplete` in order to perform stem matching |
| `lang`    | Live   |              | When performing text-based queries, specify the language of the search terms (e.g., `cy-GB`) |
| `about`   | Proposed | MM | _Restrict_ results to those items which have one or more of the specified concept URIs as a topic |