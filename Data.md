## Hansard
| What | Example Link |
|------|--------------|
| List | https://www.leg.bc.ca/parliamentary-business/overview/42nd-parliament/5th-session/debate-transcripts |
| html | https://www.leg.bc.ca/hansard-content/Debates/42nd5th/20240516am-Hansard-n440.html |
| direct html | https://lims.leg.bc.ca/hdms/file/Debates/42nd5th/20240516am-Hansard-n440.html |
| pdf | https://www.leg.bc.ca/hansard-content/Debates/42nd5th/20240516am-Hansard-n440.pdf |

## Video
Video is linked from Hansard list as well.

| What | Example Link | Notes |
|------|--------------|-------|
| video list | https://videoarchive.leg.bc.ca/Harmony/en/View/EventListView/20241012/320 | |
| video list for specific day | https://videoarchive.leg.bc.ca/Harmony/en/View/Calendar/20241007 | |
| video only w/ time range | https://videoarchive.leg.bc.ca/Harmony/en/PowerBrowser/PowerBrowserV2/20241012/320/14296?viewMode=3&mediastarttime=20240516095948&mediaendtime=20240516173948 | |
| video | https://videoarchive.leg.bc.ca/Harmony/en/PowerBrowser/PowerBrowserV2/20241012/320/14296 | |

### Video Parameters
Example of a full URL with params: `https://videoarchive.leg.bc.ca/Harmony/en/PowerBrowser/PowerBrowserV2/20241012/320/14296?viewMode=3&mediastarttime=20240516095948&mediaendtime=20240516173948`

The only real important part of the URL is the final number which is the video ID (i.e. 14296), the other 2 numeric components are simply the search date and search filter from the previous page and can be zero'd. There is also an alternative URL, see the [fk parameter](#fk).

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
The point in time that the video will start at, in the format YYYYMMDDHHMMSS. You can't seek before this time.

#### mediaendtime
The point in time that the video will end at, in the format YYYYMMDDHHMMSS. You can't seek or watch after this time (video ends).

#### startposition
The number of seconds after the true beginning of the video to start at. Ignores mediastarttime.

#### fk
Load video by a name instead of by index. For example: `https://videoarchive.leg.bc.ca/Harmony/en/PowerBrowser/PowerBrowserV2?fk=202405151330-house`. Used to link videos directly from the Hansard scripts, which have this exact name in the `data-fk` attribute.

## Other Datasets
* [BC Data Catalogue](https://catalogue.data.gov.bc.ca/)
  * [BC Data Catalogue API](https://open.canada.ca/data/en/dataset/a2a2130b-e853-49e8-9b30-1d0c735aa3d9)
* [Legislative Library of British Columbia](https://llbc.ent.sirsidynix.net/client/en_GB/main)
  * [Publications and Collections](https://www.leg.bc.ca/learn/legislative-library/library-publications)
* [British Columbia Government Publications](https://vufind.llbc.leg.bc.ca/)
* [BC Laws Publications](https://www.bclaws.gov.bc.ca/)
* [BCER GIS Open Data Portal](https://data-bc-er.opendata.arcgis.com/)
* [UBC Library Open Collections](https://open.library.ubc.ca/)
* Historical Newspapers
  * [ProQuest British Columbia Historical Newspapers](https://discover.clarivate.com/ProQuest_BCHistoricalNewspapers) (from as far back as 1884)
  * [BC Historical Newspapers - UBC Library Open Collections](https://open.library.ubc.ca/collections/bcnewspapers)

## Other Sites
* [Elections BC](https://elections.bc.ca/)

