## Hansard
| What | Example Link |
|------|--------------|
| List | https://www.leg.bc.ca/parliamentary-business/overview/42nd-parliament/5th-session/debate-transcripts |
| html | https://www.leg.bc.ca/hansard-content/Debates/42nd5th/20240516am-Hansard-n440.html |
| direct html | https://lims.leg.bc.ca/hdms/file/Debates/42nd5th/20240516am-Hansard-n440.html |
| pdf | https://www.leg.bc.ca/hansard-content/Debates/42nd5th/20240516am-Hansard-n440.pdf |

### HTML Tags and Attributes (2017-current)
Each section is in a div tag, which has a `data-fk` attribute used to link directly to a video (see [#fk](#fk)).

Votes are in a `table.division-table`. Both YEAS and NAYS are part of the same table, so it needs to be processed linearly. The headings for YEAS and NAYS use the `division-header` class on a `p` tag in a single-celled row (these two properties along with the contents are the only ways to distinguish them from other rows). Votes are by last name in a `division-name` class following the YEAS/NAYS header (usually 3 per row, but who cares). The first name initial is used to disambiguate between two of the same last names. The final row can contain blank spaces for names if there aren't enough to fill it.

Blurbs are each in their own p tag which separate who is speaking. They each contain a `class` specifying the context, `data-timefromstart` is the number of seconds since beginning which I think syncs up with the video, and `data-timeofday` is the exact datetime when the blurb began in `YYYYMMDDhhmmss` format. Not all contexts contain the time (procedure related classes don't).

Possible contexts (`class=`):
* `speaker-begins` - Someone is starting a speech, contains a span with `class="attribution"`, an id, and their name in the text (can contain their title, initial, last name), also has a colon.
* `speaker-continues` - Should retain the same speaker as previously.
* `timeline` - I don't quite understand this one, contains an `a` tag with `class="timestamp"`, `id` in the format `debateId:time` i.e. `439B:1340` (script URL contains `n439.html`), time is 1:40pm. I think it only really matters in older debate scripts (and PDF).
* `procedure-heading` - They are moving on to a specific procedure. The text can contain `<br>`. For example, `Introduction and<br>First Reading of Bills`.
* `subject-heading` - Specific subject within the procedure. Bills contain a link with `name` attribute starting with the word `bill` followed by the bill number, followed by its reading. For example, `<a name="billm227-1R"></a>` is for bill M227 and is the first reading. This is followed by the bill title, for example `BILL M227 — SOCIAL WORKERS <br>AMENDMENT ACT, 2024`. There can be extra whitespace and newlines in it as well.
* `styleline` - Seems like a narration of what is happening that isn't spoken.
* `styleline-time` - Same as above but it involves a time.
* `blockquote` - This is just part of the speech from the previous blurb, but it's quoted from something (they are reading directly from something).
* `motion` - Part of the speech from the previous blurb, but is a request for a motion.
* `motion-indented` - This is just a part of the motion, but contains whatever formatting.
* `chair-change` - Person in chair switched or whatever.
* `chair-change-mid-speech` - Same as above but while someone is speaking.
* `amendment` - Providing amendments to whatever is being discussed.

### HTML Tags and Attributes (2008-2017)
Similar to the 2017 version with the following differences:
* Everything is at the top level of the body so there are a few extra tags and things are kind of mushed together.
* No data timestamps on blurbs.
* No video link.
* All classes are in upper camel case.
  * Amendments are combined i.e. `AmendmentLevel1`.
  * `TimeLine` - Entirely different. Is a broken video link with the number of seconds passed in the text between square brackets.
  * `StyleLineTime` - Doesn't necessarily involve a time.
  * `SpeakerBegins` - Doesn't contain an id.

### HTML Tags and Attributes (1970-2007)
* No classes.
* Timestamps are placed every 15 minutes with `align="right"`.
* `p` is used for blurbs.
* `blockquote` is used for amendments.
* The person speaking (attribution) has their name bolded instead, same text formatting as the others.
* `h2` for subject change.
* `align="center"` either for page numbers or topics (i.e. bills) which will be bolded.

## Video
Videos are linked from Hansard list as well. They go as far back as 2003. Important to note that the closed captions are **NOT** reliable or accurate.

| What | Example Link |
|------|--------------|
| video list | https://videoarchive.leg.bc.ca/Harmony/en/View/EventListView/20241012/320 |
| video list for specific day | https://videoarchive.leg.bc.ca/Harmony/en/View/Calendar/20241007 |
| video | https://videoarchive.leg.bc.ca/Harmony/en/PowerBrowser/PowerBrowserV2/20241012/320/14296 |

### Video Link Parameters
The only real important part of the video URL is the final number which is the video ID (i.e. 14296), the other 2 numeric components are simply the search date and search filter from the previous page and can be zero'd. There is also an alternative URL, see the [fk parameter](#fk).

#### viewMode
Display layout.

| Value | Description |
|-------|-------------|
| 0     | Default layout with home button and header. |
| 1     | No home button bar. |
| 2     | Home button bar without the home button. |
| 3     | Video only, stretched to be the entire page. |
| 4     | No home bar, no title. |

#### mediastarttime
The point in time that the video will start at, in the format `YYYYMMDDhhmmss`. You can't seek before this time.

#### mediaendtime
The point in time that the video will end at, in the format `YYYYMMDDhhmmss`. You can't seek or watch after this time (video ends).

#### startposition
The number of seconds after the true beginning of the video to start at. Not influenced by `mediastarttime`.

#### fk
Load video by a name instead of by index. For example: `https://videoarchive.leg.bc.ca/Harmony/en/PowerBrowser/PowerBrowserV2?fk=202405151330-house`. Used to link videos directly from the Hansard scripts, which have this exact name in the `data-fk` attribute.


## Bills
| What | Example Link |
|------|--------------|
| Web List | https://www.bclaws.gov.bc.ca/civix/content/bills/?xsl=/templates/browse.xsl |
| API List | https://www.bclaws.gov.bc.ca/civix/content/bills |
| Bill | https://www.bclaws.gov.bc.ca/civix/document/id/bills/billsprevious/3rd42nd:gov11-3 |

The list is actually difficult to navigate through, it's best to simply refer directly to the bill since they have a more uniform URL schema. The downside is that the current session is under a different namespace. Bill documents in this format are available as far back as 1996.

The URL format is `https://www.bclaws.gov.bc.ca/civix/document/id/bills/{namespace}/{session}{parliament}:{type}{index}-{reading}`

* `namespace` - Either `billscurrent` or `billsprevious`
* `session` - `1st`, `2nd`, `3rd`, etc.
* `parliament` - `41st`, `42nd`, etc.
* `type` - `gov` for government bills, `m` for members' bills, `pr` for private bills
* `index` - Bill index, starting from 1 (for actual bill numbers, members bills add 200, private bills add 400)
* `reading` - `1`, `2`, or `3` for first, second, third reading respectively

For example, if the Hansard debate has a reference to `billm227-1R`, in this case the link would contain `:m27-1`.

## Members
### New Member Pages
* Example: https://www.leg.bc.ca/members/39th-Parliament/Falcon-Kevin
* Direct: https://dyn.leg.bc.ca/mla-bio?name=Falcon-Kevin&parliament=39th

Members have individual pages with portrait and short biography. Starts from the 36th parliament. This is the type of page to be linked from the "Elsewhere" section on their page.

### Old Lists
* Example: https://www.leg.bc.ca/hansard-content/Index/35th1st/alphamla.htm

From `29th1st` (1970) to `37th6th` (2005). Contains a list of all MLAs, their party affiliation, and their constituency.

### Historical Lists
* [Electoral History of British Columbia (Supplement, 2002-2013)](http://www.llbc.leg.bc.ca/public/pubdocs/bcdocs2014_2/543259/2002-2013-electionhistory.pdf)
* [Electoral History of British Columbia (Supplement, 1987-2001)](http://www.llbc.leg.bc.ca/public/pubdocs/bcdocs/354968/electhistvol2.pdf)
* [Electoral History of British Columbia 1871-1986](http://www.llbc.leg.bc.ca/public/PubDocs/bcdocs2018/37907/37907_Electoral_history_of_British_Columbia_1871_1986.pdf)

### Other Sources
* [Wikipedia](https://en.wikipedia.org/wiki/1st_Parliament_of_British_Columbia) seems to have all the members of parliaments listed for all sessions.
* [WikiData](https://www.wikidata.org/) - Linked from Wikipedia, has some information about most people already in machine readable format (image, birth, death, gender).
* [Parliamentarians](https://lop.parl.ca/sites/ParlInfo/default/en_CA/People/parliamentarians) - Federal site but anyone who held a federal role in any capacity will also have all their provincial roles listed alongside their birth, death, gender, and professions.
* [Dictionary of Canadian Biography](https://www.biographi.ca/en/) - Used as a source for some Wikipedia articles, has portraits of people.

## Disclosures
TODO

## Abbreviations
Possible abbreviations.

* **Amdt** - Amendment
* **Sec** - Section
* **Q** - Question
* **A** - Answer
* **M** - Motion (or Member bill)
* **1R** - First reading
* **2R** - Second reading
* **3R** - Third reading
* **C** - Committee state
* **RA** - Royal assent
* **PR** - Private bill

## Other Datasets
* [BC Data Catalogue](https://catalogue.data.gov.bc.ca/)
  * [BC Data Catalogue API](https://open.canada.ca/data/en/dataset/a2a2130b-e853-49e8-9b30-1d0c735aa3d9)
* [Legislative Library of British Columbia](https://llbc.ent.sirsidynix.net/client/en_GB/main)
  * [Publications and Collections](https://www.leg.bc.ca/learn/legislative-library/library-publications)
* [British Columbia Government Publications](https://vufind.llbc.leg.bc.ca/)
* [BC Laws Publications](https://www.bclaws.gov.bc.ca/)
* [BCER GIS Open Data Portal](https://data-bc-er.opendata.arcgis.com/)
* [UBC Library Open Collections](https://open.library.ubc.ca/)
* Historical
  * [ProQuest British Columbia Historical Newspapers](https://discover.clarivate.com/ProQuest_BCHistoricalNewspapers) (from as far back as 1884)
  * [BC Historical Newspapers - UBC Library Open Collections](https://open.library.ubc.ca/collections/bcnewspapers)
  * [BC Archives](https://search-bcarchives.royalbcmuseum.bc.ca/)
  * [MemoryBC](https://www.memorybc.ca/actor/browse)
  * [Archived Journals of the Legislative Assembly](https://archives.leg.bc.ca/civix/content/leg_archives/legarchives/?xsl=/templates/browse.xsl) (from as far back as 1851)


## Other Sites
* [Elections BC](https://elections.bc.ca/)

