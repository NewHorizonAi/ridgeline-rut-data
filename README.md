# Ridgeline county updates

This repository supplies data for the offline Rut screen in Ridgeline Hunt Planner. The app comes with a working dataset. An update adds to that dataset and remains available offline after installation.

## Channel v1

[Latest revision](v1/latest.json) points to a cumulative, signed JSON file named by revision, such as [revision 1](v1/1.json). The app verifies an ECDSA P-256 signature over the UTF-8 body before saving it. Only the numeric revision is used to construct the download path. Older files stay available for clients with a cached index.

The records contain public county FIPS codes, recurring calendar windows, source descriptions and limitations. Downloads are identical for every location. There are no individual stands, tracks, property files, or personal sightings here.

## Revision 2, December 13, 2026

[Revision 2](v1/2.json) retains revision 1 and supplies 245 additional county lookups in ten states. At the 3,109 county sample locations in the contiguous US and DC, 2,882 now have some timing guidance. This count includes broad estimates. Of the 245 additions, three use county movement records, two use local studies, 24 pair state guidance with a local movement date in the notes, and 216 provide broader guidance. The app keeps finer mapped timing wherever available.

These windows describe whitetails only. Range maps screen which counties to include. They cannot establish a local breeding date or the presence of deer at an individual stand. In particular, a missing date should never be interpreted as proof of absence. The bell curve illustrates a seasonal window. It cannot predict sightings or determine whether hunting is permitted.

### Local evidence

* **Delaware**. From [Delaware DSHS Public Crash Data](https://data.delaware.gov/Transportation/Public-Crash-Data/827n-m6xc/data), 15,623 September through December reports coded for deer in 2010 through 2025 give smoothed movement peaks near November 7 in New Castle, November 10 in Sussex and November 12 in Kent. Each band extends seven days on either side. These reflect road crossings and reporting. [State context](https://news.delaware.gov/2026/10/13/delaware-drivers-urged-to-watch-for-deer/).
* **Santa Cruz County, Arizona**. A study north of Patagonia used 22 fetuses across two study areas to estimate conception in the first week of January. See [Bristow, 1997 Deer/Elk Workshop, pp. 40-43](https://blackrangenaturalist.org/the-natural-history-of-the/reference-material/1997_wafwa_deer-elk-worksho.pdf#page=44).
* **Wahkiakum County, Washington**. Mainland observations at the [Julia Butler Hansen refuge](https://www.fws.gov/locations/julia-butler-hansen-refuge-columbian-white-tailed-deer) put the peak by the second week of November. See the reproduction section of the [WDFW 2023 review](https://wdfw.wa.gov/sites/default/files/publications/02329/wdfw02329.pdf#page=12). Neither local study represents a countywide survey.

### How road records were checked

County-day counts use local report dates in Delaware, observation dates in Idaho and collection dates in Montana. For estimates we require 100 fall records, five represented years, a smoothed peak at least 14 days from either edge, and a shift of no more than seven days when dropping any autumn. Smoothing uses a Gaussian kernel with a seven-day standard deviation.

For each year, we refit using the other years and counted held-out events in equal 15-day windows. A county that failed the training checks used the state peak. The comparison uses a statewide fit on the same training years.

| Data | Fall records | County model with fallback | State model |
| --- | ---: | ---: | ---: |
| Delaware 2010-25 | 15,623 | 4,144 | 4,090 |
| Idaho 2017-25 | 5,317 | 1,015 | 1,027 |
| Montana 2017-25 | 15,269 | 2,885 | 2,932 |

Delaware's advantage was modest. Idaho and Montana retain agency breeding guidance. The notes identify stable November road peaks for six Idaho counties and 18 Montana counties. Traffic, migration and collection schedules can all affect the peaks. These tests measure historical road activity only.

### Broader evidence and range checks

* **Idaho and Montana**. Mid to late November is represented by November 11-30. Sources include the [Idaho management plan](https://idfg.idaho.gov/sites/default/files/plan-deer-white-tailed-2020-25.pdf#page=15), [Idaho road observations](https://gisportal-idfg.idaho.gov/hosting/rest/services/Roadkill/Roadkill_Observations/FeatureServer/1), [Montana Field Guide](https://fieldguide.mt.gov/speciesDetail.aspx?elcode=AMALC02020), [Montana FWP distribution](https://www.arcgis.com/home/item.html?id=58ba75cf84f24465926205d7c1fd2f20) and [Montana DOT carcass data](https://www.arcgis.com/home/item.html?id=9f565a5d9e414c6fa4e74e35a04903ce).
* **Colorado and Wyoming**. The Fort Collins Natural Areas teaching collection (chapter 12, Artiodactyla, white-tailed deer account near maps 12-5 and 12-6) suggests early November, shown as November 1-10. The original PDF link has moved. See [Colorado Parks and Wildlife range](https://services5.arcgis.com/ttNGmDvKQA7oeDQ3/arcgis/rest/services/CPWSpeciesData/FeatureServer/195) and [Wyoming Game and Fish seasonal range](https://www.arcgis.com/home/item.html?id=3c006ed85e244237bd5272af09d01671). We use a [Northern Great Plains guide](https://gf.nd.gov/private-lands/landowner-resources/habitat-development/farm-ranch-guide/white-tailed-deer) for Campbell, Crook and Weston, and [Yellowstone guidance](https://www.nps.gov/yell/learn/nature/white-tailed-deer.htm) in Park County.
* **Texas**. Where [TPWD regional timing](https://tpwd.texas.gov/huntwild/hunt/planning/rut_whitetailed_deer/) is missing, [Texas A&M AgriLife](https://wildlife.tamu.edu/wildlifemanagement/deer/) provides a general mid-November through early December guide. We display November 11 through December 10. [Gould regions](https://www.arcgis.com/home/item.html?id=78fa98507f564bd6aabd4c3697863111) and [Panhandle notes](https://tpwd.texas.gov/landwater/land/habitats/high_plains/ungulates/) provide county context.
* **Arizona and southwestern New Mexico**. [University of Arizona](https://crittr.arizona.edu/species/white-tailed-deer) supports January in southern Arizona. Other mapped Coues areas use the late December through January window from [Boone and Crockett](https://aws.boone-crockett.org/s3fs-public/atoms/files/FC_Spring96_CouesWhitetail.pdf). See [Arizona Game and Fish](https://www.azgfd.com/species/white-tailed-deer/), [New Mexico Wildlife Notes](https://wildlife.dgf.nm.gov/download/coues-deer/?wpdmdl=44249) and the [New Mexico distribution maps on page 2](https://wildlife.dgf.nm.gov/download/new-mexico-deer-hunting-prospects/?wpdmdl=45001). Page 4 concerns mule deer and was excluded.
* **Washington and Oregon**. [WDFW District 1](https://wdfw.wa.gov/sites/default/files/publications/02737/Prospects_2026_Region%201_District%201.pdf#page=21) indicates mid-November, displayed as November 11-20. See the [eastern Washington map, figure 19](https://wdfw.wa.gov/sites/default/files/2026-06/2026-master-hunter-handbook.pdf#page=65), [Land Mammals of Oregon](https://downloads.regulations.gov/FWS-R1-ES-2014-0045-0044/content.pdf), [Oregon's Columbian whitetail backgrounder](https://downloads.regulations.gov/FWS-R1-ES-2014-0045-0022/content.pdf#page=2) and the WDFW review above. The Lower Columbia regional guide spans the second and third weeks of November.
* **Other northern locations**. The [US Forest Service species review](https://research.fs.usda.gov/feis/species-reviews/odvi) supports a broad November window for northern populations in parts of Wyoming, Washington and Oregon where no finer local timing was verified. The [USGS GAP whitetail range](https://doi.org/10.5066/F7KS6QN9) is a coarse historical screen. We use [Census county boundaries](https://www2.census.gov/geo/tiger/GENZ2025/shp/cb_2025_us_county_500k.zip) and keep the original maps and incident records out of the download.

## Revision 1

Revision 1 adds South Carolina statewide guidance, October 18 through November 14, based on the [South Carolina DNR deer FAQ, question 12](https://dnr.sc.gov/wildlife/deer/faqsdeer.html). The [agency map](https://dnr.sc.gov/wildlife/deer/reproductionmap.html) shows local variation. This general window applies only where the app has no existing estimate. It is not a county survey or a prediction of sightings.

County identifiers follow the [U.S. Census Bureau](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.html). Agency attribution identifies the sources of the seasonal guidance. Ridgeline is an independent project.
