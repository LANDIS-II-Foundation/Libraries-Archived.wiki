## Introduction

These are design patterns that we have found useful when developing LANDIS-II extensions.

## Log Files
### Format
Use CSV (comma-separated value) format for tabular data. It facilitates loading the data into a spreadsheet.

### Column Order
If the log file has multiple columns of data per species, group columns with the same data type together rather by species. For example:

    data X  data X       data X  data Y  data Y       data Y
    spp-1   spp-2   ...  spp-N   spp-1   spp-2   ...  spp-N
    ------  ------       ------  ------  ------       ------
This allows users to make a quick 'eye-ball' comparison among species and also to quickly graph and compare a particular data type for all species in Excel.

(To Do: replace example with actual design from Biomass Harvest event log after the biomass columns are implemented -- _issue 25 (Need new GitHub issue number_)