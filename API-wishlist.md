Except for `uri`, all of the below parameters can be specified either at the root (to query everything) or within a specific partition or collection in order to fix the scope.

| Parameter | Status | Proposed by? | Description |
| --------- | ------ | ------------ | ----------- |
| `uri`     | Live   |              | Perform an identifier lookup, results in a 30x redirect to the item if found |
| `q`       | Live   |              | Locate items containing the specified text |
| `limit`   | Live   |              | Limit the resultset to _n_ items |
| `offset`  | Live   |              | Return results starting at item #_n_ |
| `class`   | Live   |              | _Restrict_ results to those having the specified class URI |
| `media`   | Live   |              | _Restrict_ results to those _Creative Works_ and _Concepts_ which have associated media of the specified class (`any`, `collection`, `dataset`, `video`, `image`, `interactive`, `software`, `audio`, `text`, or class URI) |
| `type`    | Live   |              | _Restrict_ results to those _Creative Works_ and _Concepts_ which have associated media delivered as the specified MIME type (e.g., `text/html`, `audio/mp4`) |
| `for`     | Live   |              | _Include_ media whose _restricted-audience URI_ matches the given URI |
| `score`   | Live   |              | Set the _minimum_ prominence score that items must have to appear in results |
| `mode`    | Live   |              | Set to `autocomplete` in order to perform stem matching |
| `lang`    | Live   |              | When performing text-based queries, specify the language of the search terms (e.g., `cy-GB`) |
| `about`   | Proposed | MM | _Restrict_ results to those items which have one or more of the specified concept URIs as a topic |
| `duration` | Proposed | Covatic | _Restrict_ results to works with media whose duration matches the specified value (specify `nnnn` for a minimum duration [more than `nnnn` seconds], and `-nnnn` for a maximum [less than `nnnn` seconds) |
| `date`     | Proposed | | _Restrict_ results to _(a)_ events occurring on the specified date; and _(b)_ works with media which has a publication/broadcast on the specified date |

<br>**Future work for the graph:**

<br>**Strengthen the graph (make it more usable)**<br>
- Put on stable platform
- Proper ETLs to move the data
- Make relationships (between content) queriable
- Make it easy to mass extract for analytics and machine learning (e.g. all content names and descriptions)
- Better search against the content
- Different access requirements for different data

**Widen the graph (add more content)**
- Long form articles (news and sports)
- Interactive
- Bitesize
- Taster
- Recipes
- Weather

**Deepen the graph (add more data for the content)**
- Channel
- Screening times
- Existing tags (as already in the system)
- ML based descriptors (with confidence)
- Key people (director, actors, etc)
- Target audience age
- Audience numbers
- Production costs
- Mood (using http://mood.bbcredux.com/) 

<br>**List of example requests we want to be able to run against the graph:** <br>
- Give me … pieces of content of a specific type with a specific length that cover these topics …
- Give me … pieces of content of a specific type with a specific length that are similar to these pieces of content…
- Tell me how much content we have on …
- Tell me how much content we have on … of length … that was created before …
- Tell me all the names and descriptors of news articles that were created since …
- Tell me the average length of content on … and how that compares based on which year it was created in
- Tell me how many minutes of total content we have on …
- Give me all the descriptions used for content that was created in the last … months