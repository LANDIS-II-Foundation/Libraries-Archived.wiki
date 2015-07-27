# Harvest Management Library
This library is one of the [Harvest Libraries](HarvestLibraries). It provides data types for harvesting forests: management areas, stands, prescriptions. It also includes algorithms for stand ranking, stand selection and site selection.

## Custodian
Eric Gustafson

## Source Code
[Browse the project’s trunk](https://github.com/LANDIS-II-Foundation/Libraries/tree/master/harvest-mgmt/trunk)

## Binary Releases
The library [is distributed](LibraryReleaseProcess) as a [NuGet](Nuget) package at [landis-ii feed](https://www.myget.org/gallery/landis-ii) at myget.org.

## Roadmap

Future versions

* Functionality needed for Harvest extensions v3.0
    * Pre-salvage treatment [v1.1]
* Functionality for future releases (may or may not be in v3.0)
    * Metadata library

## Release History

Version 1.1 (alpha 2) -- August 2015
* Resolution for GitHub Issue-2 (Time span of subscribed harvests)
* Enable pre-salvage harvest (new stand requirement tied to Base BDA) and using percentage of stands as harvest target
* Fix bug which was impacting the ability of stands to meet the MinTimeSinceLastHarvest requirement. The initial time since harvest wasn’t being initialized correctly
* Resolution for GitHub Issue-4 (Duplicate entries in harvest Summarylog.csv)
 
Version 1.0.0 (official release) -- 19 February 2015
* Updated project to use the official release of [SiteHarvestLib](SiteHarvestLibrary) v1.0.0

Version 1.1 (alpha 1) -- 5 February 2015
* Resolution for GoogleCode Issue-4 (extra info in prescription file)

Version 1.0 (release candidate 1) -- 22 January 2015
* The library's API has stabilized
* Updated the project to use the new multi-file staging scripts in SDK v6 release 05.
* Updated [Site Harvest Library](SiteHarvestLibrary) dependency to v1.0.0-rc1
* Resolution for GoogleCode Issue-26 (patch-cutting)

Version 0.7 -- 8 December 2014
* Library now interacts with the Land Use extension via the "LandUse.AllowHarvest" site variable.

Version 0.6 -- 3 December 2014
* Library now released as NuGet package instead of as a zip file.

Version 0.5 -- 24 October 2014
* First release after the original Harvest library was split into two libraries (this library and the [Site Harvest Library](SiteHarvestLibrary).