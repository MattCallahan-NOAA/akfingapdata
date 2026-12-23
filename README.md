
## akfingapdata

<!-- badges: start -->

<!-- badges: end -->

This package provides functions to download
[gap_product](https://afsc-gap-products.github.io/gap_products/) tables
from the AKFIN database using web services.

## UPDATE LOG

12/22/2026 Package updated to use views that include pre-joined haul and
survey information in output.

## Installation

``` r
# devtools::install_github("MattCallahan-NOAA/akfingapdata")
```

## Authentication

In order to use this package you must be authorized to view these data.
Please contact <matt.callahan@noaa.gov> for assistance setting up web
service credentials. Authorized users will be issued a secret text
string in a .txt file, which will be in the format of 1234r..:abcd2..
The create_token function encrypts this secret string to authenticate
access to these data. The create_token function accepts a defined
variable as the secret string, the filepath to the textfile, or a
keyring package service input. This token is valid for about ten
minutes. If it expires you will get an error asking you to provide a
valid token. You must define the function output as token as in the
example below.

``` r
library(akfingapdata)
library(tidyverse)
library(keyring)
library(kableExtra)

token<-create_token("callahan_akfin_api") # keyring input
# token<-create_token("Callahan_token.txt") file version
```

## Metadata

A good first step is to download the column descriptions for these data.
The authors of these tables mercifully named columns in such a way that
no column has different definitions in different tables, so one metadata
table will suffice for all tables.

``` r
metadata<-get_gap_metadata_column()
head(metadata %>% dplyr::select(metadata_colname,metadata_colname_long, metadata_units)) %>%kable()
```

| metadata_colname | metadata_colname_long | metadata_units |
|:---|:---|:---|
| HAUL | Haul number | ID key code |
| HAUL_TYPE | Haul sampling type | ID key code |
| HAULJOIN | Haul ID | ID key code |
| TAXONOMIST | Taxonomist | text |
| ID_RANK | Lowest taxonomic rank | text |
| ITIS | Integrated taxonomic information system (ITIS) serial number | ID key code |

## Lookup tables

Some functions require survey_definition_id, species_code, area_id,
start_year, and end_year as parameters.  
In order to correctly define these parameters, first download the
species lookup table.

``` r
# download species_code
# The akfin_taxonomic_groups table supersedes the akfin_taxonomic_classification table, these tables have the same structure, except the groups table has a group column designating which group code a species corresponds to for species that have comps calculated at the group level rather than individually. 
taxa<- get_gap_taxonomic_groups()
#> Time Elapsed: 2.27 secs

# find species codes for shortraker rockfish
 taxa %>% filter(grepl("shortraker", tolower(common_name))) %>%
   dplyr::select(group_code, species_code, species_name, common_name) %>% kable()
```

| group_code | species_code | species_name      | common_name         |
|-----------:|-------------:|:------------------|:--------------------|
|      30576 |        30576 | Sebastes borealis | shortraker rockfish |

The GAP_PRODUCTS data structure uses the survey_definition_id column to
specify which survey (region) data belong to.

``` r
# The survey name can be found in the cruise table.
cruise <- get_gap_cruise()
#> Time Elapsed: 0.2 secs

cruise %>%
  group_by(survey_definition_id) %>% 
  summarize(survey_name = unique(survey_name)) %>% kable()
```

| survey_definition_id | survey_name |
|---:|:---|
| 47 | Gulf of Alaska Bottom Trawl Survey |
| 52 | Aleutian Islands Bottom Trawl Survey |
| 78 | Eastern Bering Sea Slope Bottom Trawl Survey |
| 98 | Eastern Bering Sea Crab/Groundfish Bottom Trawl Survey |
| 143 | Northern Bering Sea Crab/Groundfish Survey - Eastern Bering Sea Shelf Survey Extension |

The design_year field notes the year of survey design. Biomass, agecomp,
and sizecomp estimates are provided for one design year only. As of
summer 2025, for all surveys except the GOA, indices use the most recent
survey design year. The GOA survey design changed in 2025 and old
estimates were not recalculated with the new design, therefore in the
GOA 1990-2023 use the 2024 design year and 2025 onward use the 2025
design year.

``` r
# download survey design
survey_design<-get_gap_survey_design()
#> Time Elapsed: 0.09 secs

survey_design %>% 
  group_by(survey_definition_id) %>%
  reframe(design_year = unique(design_year)) %>% kable()
```

| survey_definition_id | design_year |
|---------------------:|------------:|
|                   47 |        2024 |
|                   47 |        2025 |
|                   52 |        1991 |
|                   78 |        2023 |
|                   98 |        2022 |
|                  143 |        2022 |
|                  143 |        2025 |

The get_gap_area() function provides the akfin_area table, which
contains area_id descriptions. Biomass, sizecomp, and agecomp estimates
are provided at the area_id level. Determining the correct area_id is
one crux to replicate results from pre-gap_products tables. Area_ids are
grouped by area types e.g “REGION”, “REGULATORY AREA”, “STRATUM”. The
akfin_area table has records for each design_year, so if joining the
area descriptions to biomass estimates, design_year needs to be
specified to avoid duplicates.

``` r
area <- get_gap_area()
#> Time Elapsed: 0.29 secs

unique(area$area_type)
#> [1] "SUBAREA"                  "STRATUM"                 
#> [3] "DEPTH"                    "REGION"                  
#> [5] "REGULATORY AREA"          "INPFC BY DEPTH"          
#> [7] "INPFC"                    "NMFS STATISTICAL AREA"   
#> [9] "REGULATORY AREA BY DEPTH"
```

The get_gap_stratum_groups() function shows which strata are in each
AREA_ID (for non “STRATUM” area_ids).

``` r
stratum_groups <- get_gap_stratum_groups()
#> Time Elapsed: 0.34 secs

# which stata are in the Western GOA?
area %>%
  filter(design_year ==2025,
         survey_definition_id==47,
         area_type=="REGULATORY AREA",
         area_name == "Western GOA"
         ) %>%
  dplyr::select(area_id)
#>   area_id
#> 1     805

stratum_groups %>%
  filter(design_year == 2025,,
         survey_definition_id==47,
         area_id == 805) %>% kable()
```

| area_id | survey_definition_id | design_year | stratum | akfin_load_date      |
|--------:|---------------------:|------------:|--------:|:---------------------|
|     805 |                   47 |        2025 |      14 | 2026-11-17T00:00:00Z |
|     805 |                   47 |        2025 |      15 | 2026-11-17T00:00:00Z |
|     805 |                   47 |        2025 |     113 | 2026-11-17T00:00:00Z |
|     805 |                   47 |        2025 |     211 | 2026-11-17T00:00:00Z |
|     805 |                   47 |        2025 |     511 | 2026-11-17T00:00:00Z |

## Data tables

Each table has a separate function to pull data from it. Agecomp,
Biomass, Catch, CPUE, Length, Sizecomp, and Specimen tables have
hundreds of thousands to over 100 million rows. Parameters are built
into the web services and functions to prevent enormous downloads.
Default parameters are as follows: survey_definition_id= 98 (Bering
Sea), area_id = 1 (EBS Subarea 1), species_code=21740 (Pollock),
start_year = 1990, and end_year = 3000. Agecomp, biomass, and sizecomp
are calculated at the area_id level and survey_definition_id and area_id
are built into those tables.

``` r
# Get GOA shortraker, agecomp, biomass, and sizecomp data 
goasr_biomass<-get_gap_biomass(survey_definition_id = 47,
                area_id = 99903,
                species_code = 30576,
                start_year=1990,
                end_year=2023)
#> Time Elapsed: 0.42 secs

goasr_sizecomp<-get_gap_sizecomp(survey_definition_id = 47,
                area_id = 99903,
                species_code = 30576,
                start_year=1990,
                end_year=2023)
#> Time Elapsed: 1.48 secs


head(get_gap_agecomp(survey_definition_id = 47,
                area_id = 99903,
                species_code = 30576,
                start_year=1990,
                end_year=2023))%>% kable()
#> Time Elapsed: 0.53 secs
```

| survey_name | survey_definition_id | year | area_id | species_code | sex | age | population_count | length_mm_mean | length_mm_sd | area_id_footprint | common_name | species_name | area_type | survey_code | depth_min_m | depth_max_m | area_name | area_description | area_km2 | design_year | region | regulatory_area | inpfc_by_depth | inpfc | depth | nmfs_statistical_area | regulatory_area_by_depth | subarea | akfin_load_date | code_name | stock |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|:---|:---|:---|---:|---:|:---|:---|:---|---:|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|---:|
| Gulf of Alaska Bottom Trawl Survey | 47 | 1990 | 99903 | 30576 | 1 | -9 | 1419310 | 610.95 | 93.96 | 99903 | shortraker rockfish | Sebastes borealis | REGION | GOA | 1 | 1000 | All | GOA Region: All Strata | NA | 2024 | NA | NA | NA | NA | NA | NA | NA | NA | 2026-12-07T00:00:00Z | 30576 - shortraker rockfish | 1 |
| Gulf of Alaska Bottom Trawl Survey | 47 | 1990 | 99903 | 30576 | 2 | -9 | 1510395 | 611.68 | 110.53 | 99903 | shortraker rockfish | Sebastes borealis | REGION | GOA | 1 | 1000 | All | GOA Region: All Strata | NA | 2024 | NA | NA | NA | NA | NA | NA | NA | NA | 2026-12-07T00:00:00Z | 30576 - shortraker rockfish | 1 |
| Gulf of Alaska Bottom Trawl Survey | 47 | 1990 | 99903 | 30576 | 3 | -99 | 201929 | NA | NA | 99903 | shortraker rockfish | Sebastes borealis | REGION | GOA | 1 | 1000 | All | GOA Region: All Strata | NA | 2024 | NA | NA | NA | NA | NA | NA | NA | NA | 2026-12-07T00:00:00Z | 30576 - shortraker rockfish | 1 |
| Gulf of Alaska Bottom Trawl Survey | 47 | 1993 | 99903 | 30576 | 1 | -9 | 2367880 | 598.67 | 115.11 | 99903 | shortraker rockfish | Sebastes borealis | REGION | GOA | 1 | 1000 | All | GOA Region: All Strata | NA | 2024 | NA | NA | NA | NA | NA | NA | NA | NA | 2026-12-07T00:00:00Z | 30576 - shortraker rockfish | 1 |
| Gulf of Alaska Bottom Trawl Survey | 47 | 1993 | 99903 | 30576 | 2 | -9 | 2663239 | 599.72 | 118.42 | 99903 | shortraker rockfish | Sebastes borealis | REGION | GOA | 1 | 1000 | All | GOA Region: All Strata | NA | 2024 | NA | NA | NA | NA | NA | NA | NA | NA | 2026-12-07T00:00:00Z | 30576 - shortraker rockfish | 1 |
| Gulf of Alaska Bottom Trawl Survey | 47 | 1996 | 99903 | 30576 | 1 | -9 | 29630 | 404.16 | 306.53 | 99903 | shortraker rockfish | Sebastes borealis | REGION | GOA | 1 | 1000 | All | GOA Region: All Strata | NA | 2024 | NA | NA | NA | NA | NA | NA | NA | NA | 2026-12-07T00:00:00Z | 30576 - shortraker rockfish | 1 |

Note that Eastern Bering Sea stratum level age compositions are
calculated using “EBS STANDARD” and “EBS STANDARD PLUS NW” girds. The
get_gap_agecomp() function has an optional area_id_footprint argument
that specifies which footprint to use (default is 99900 “EBS STANDARD
PLUS NW”).

CPUE, Length, and Specimen tables contain haul level data. The web
service joins the haul and cruises tables to allow querying by survey.

``` r
# Get cpue, length frequency, and specimens at a haul level for GOA shortraker


# The CPUE table includes zeros and thus has many more records
goasr_cpue<-get_gap_cpue(survey_definition_id = 47,
                species_code = 30576,
                start_year=1990,
                end_year=2023)
#> Time Elapsed: 9.32 secs

# The length table has ~4 million rows as of 2025 so loads may be slow. 
goasr_length<-get_gap_length(survey_definition_id = 47,
                species_code = 30576,
                start_year=1990,
                end_year=2023)
#> Time Elapsed: 7.75 secs


# The specimen table contains length, sex, weight, and age data for individual fish.
goasr_specimen<-get_gap_specimen(survey_definition_id = 47,
                species_code = 30576,
                start_year=1990,
                end_year=2023)
#> Time Elapsed: 5.25 secs

head(goasr_specimen)
#>   specimen_id species_code length_mm sex weight_g age maturity gonad_g
#> 1          31        30576       560   2     3078  NA       NA      NA
#> 2         158        30576       800   2     9450  NA       NA      NA
#> 3         159        30576       770   2     7835  NA       NA      NA
#> 4         160        30576       670   2     5570  NA       NA      NA
#> 5         161        30576       740   2     7735  NA       NA      NA
#> 6         162        30576       770   2     8225  NA       NA      NA
#>   specimen_subsample_method specimen_sample_type age_determination_method
#> 1                         7                    1                       NA
#> 2                         7                    1                       NA
#> 3                         7                    1                       NA
#> 4                         7                    1                       NA
#> 5                         7                    1                       NA
#> 6                         7                    1                       NA
#>           common_name      species_name year survey_definition_id
#> 1 shortraker rockfish Sebastes borealis 2017                   47
#> 2 shortraker rockfish Sebastes borealis 2019                   47
#> 3 shortraker rockfish Sebastes borealis 2019                   47
#> 4 shortraker rockfish Sebastes borealis 2019                   47
#> 5 shortraker rockfish Sebastes borealis 2019                   47
#> 6 shortraker rockfish Sebastes borealis 2019                   47
#>                          survey_name survey_code cruisejoin hauljoin haul
#> 1 Gulf of Alaska Bottom Trawl Survey         GOA       -715   -16731  128
#> 2 Gulf of Alaska Bottom Trawl Survey         GOA       -731   -19529  232
#> 3 Gulf of Alaska Bottom Trawl Survey         GOA       -731   -19529  232
#> 4 Gulf of Alaska Bottom Trawl Survey         GOA       -731   -19529  232
#> 5 Gulf of Alaska Bottom Trawl Survey         GOA       -731   -19529  232
#> 6 Gulf of Alaska Bottom Trawl Survey         GOA       -731   -19529  232
#>   haul_type performance      date_time_start duration_hr distance_fished_km
#> 1         3           0 2017-06-27T00:00:00Z       0.278              1.490
#> 2         3           0 2019-07-18T00:00:00Z       0.270              1.466
#> 3         3           0 2019-07-18T00:00:00Z       0.270              1.466
#> 4         3           0 2019-07-18T00:00:00Z       0.270              1.466
#> 5         3           0 2019-07-18T00:00:00Z       0.270              1.466
#> 6         3           0 2019-07-18T00:00:00Z       0.270              1.466
#>   net_width_m net_measured net_height_m stratum latitude_dd_start
#> 1      17.217            1        6.985      35          57.93660
#> 2      17.780            1        6.142      40          59.96585
#> 3      17.780            1        6.142      40          59.96585
#> 4      17.780            1        6.142      40          59.96585
#> 5      17.780            1        6.142      40          59.96585
#> 6      17.780            1        6.142      40          59.96585
#>   latitude_dd_end longitude_dd_start longitude_dd_end station depth_gear_m
#> 1        57.92796          -153.3054        -153.2863 202-131          151
#> 2        59.97037          -143.6760        -143.6514 319-174          188
#> 3        59.97037          -143.6760        -143.6514 319-174          188
#> 4        59.97037          -143.6760        -143.6514 319-174          188
#> 5        59.97037          -143.6760        -143.6514 319-174          188
#> 6        59.97037          -143.6760        -143.6514 319-174          188
#>   depth_m bottom_type surface_temperature_c gear_temperature_c wire_length_m
#> 1     158        <NA>                  10.9                5.4           457
#> 2     194        <NA>                  11.9                6.3           549
#> 3     194        <NA>                  11.9                6.3           549
#> 4     194        <NA>                  11.9                6.3           549
#> 5     194        <NA>                  11.9                6.3           549
#> 6     194        <NA>                  11.9                6.3           549
#>   gear accessories      akfin_load_date design_year                 region
#> 1  172         129 2026-11-18T00:00:00Z        2024 GOA Region: All Strata
#> 2  172         129 2026-11-18T00:00:00Z        2024 GOA Region: All Strata
#> 3  172         129 2026-11-18T00:00:00Z        2024 GOA Region: All Strata
#> 4  172         129 2026-11-18T00:00:00Z        2024 GOA Region: All Strata
#> 5  172         129 2026-11-18T00:00:00Z        2024 GOA Region: All Strata
#> 6  172         129 2026-11-18T00:00:00Z        2024 GOA Region: All Strata
#>       regulatory_area            inpfc_by_depth                      inpfc
#> 1 CENTRAL GOA - INPFC  Kodiak Area 1-100 meters  Kodiak Area 1-1000 meters
#> 2 EASTERN GOA - INPFC Yakutat Area 1-100 meters Yakutat area 1-1000 meters
#> 3 EASTERN GOA - INPFC Yakutat Area 1-100 meters Yakutat area 1-1000 meters
#> 4 EASTERN GOA - INPFC Yakutat Area 1-100 meters Yakutat area 1-1000 meters
#> 5 EASTERN GOA - INPFC Yakutat Area 1-100 meters Yakutat area 1-1000 meters
#> 6 EASTERN GOA - INPFC Yakutat Area 1-100 meters Yakutat area 1-1000 meters
#>                    depth nmfs_statistical_area regulatory_area_by_depth subarea
#> 1 All areas 1-100 meters                    NA                       NA      NA
#> 2 All areas 1-100 meters                    NA                       NA      NA
#> 3 All areas 1-100 meters                    NA                       NA      NA
#> 4 All areas 1-100 meters                    NA                       NA      NA
#> 5 All areas 1-100 meters                    NA                       NA      NA
#> 6 All areas 1-100 meters                    NA                       NA      NA
#>                     code_name stock
#> 1 30576 - shortraker rockfish     1
#> 2 30576 - shortraker rockfish     1
#> 3 30576 - shortraker rockfish     1
#> 4 30576 - shortraker rockfish     1
#> 5 30576 - shortraker rockfish     1
#> 6 30576 - shortraker rockfish     1
```

To query more than one species (or area) at a time use the lapply
function or a for loop.

``` r
# Get rougheye and shortraker biomass for the WGOA
taxa %>% filter(grepl("rougheye", common_name))
#>   group_code species_code        species_name
#> 1      30050        30050                <NA>
#> 2      30051        30051 Sebastes aleutianus
#>                                common_name id_rank database  database_id
#> 1 rougheye and blackspotted rockfish unid.    <NA>    WORMS         <NA>
#> 2                        rougheye rockfish species    WORMS 2.74771E+005
#>   genus_taxon subfamily_taxon family_taxon superfamily_taxon infraorder_taxon
#> 1    Sebastes      Sebastinae   Sebastidae              <NA>             <NA>
#> 2    Sebastes      Sebastinae   Sebastidae              <NA>             <NA>
#>   suborder_taxon order_taxon superorder_taxon subclass_taxon class_taxon
#> 1  Scorpaenoidei Perciformes             <NA>           <NA>   Teleostei
#> 2  Scorpaenoidei Perciformes             <NA>           <NA>   Teleostei
#>   superclass_taxon subphylum_taxon phylum_taxon kingdom_taxon
#> 1      Actinopteri      Vertebrata     Chordata      Animalia
#> 2      Actinopteri      Vertebrata     Chordata      Animalia
#>        akfin_load_date infraclass_taxon
#> 1 2026-11-17T00:00:00Z             <NA>
#> 2 2026-11-17T00:00:00Z             <NA>

myspecies <- c(30050, 30051)

goa_resr_biomass<-lapply(myspecies, FUN = function(x) get_gap_biomass(
  survey_definition_id = 47,
  area_id = 805,
  species_code = x,
  start_year=2007,
  end_year=2023)) %>%
  bind_rows() %>%
  arrange(year)
#> Time Elapsed: 0.22 secs
#> Time Elapsed: 0.18 secs


head(goa_resr_biomass)
#>                          survey_name survey_definition_id year area_id
#> 1 Gulf of Alaska Bottom Trawl Survey                   47 2007     805
#> 2 Gulf of Alaska Bottom Trawl Survey                   47 2007     805
#> 3 Gulf of Alaska Bottom Trawl Survey                   47 2009     805
#> 4 Gulf of Alaska Bottom Trawl Survey                   47 2009     805
#> 5 Gulf of Alaska Bottom Trawl Survey                   47 2011     805
#> 6 Gulf of Alaska Bottom Trawl Survey                   47 2011     805
#>   species_code n_haul n_weight n_count n_length cpue_kgkm2_mean cpue_kgkm2_var
#> 1        30050    204        0       0        0        0.000000        0.00000
#> 2        30051    204       15      15       15        9.302360       19.36829
#> 3        30050    194        0       0        0        0.000000        0.00000
#> 4        30051    194       15      15       15       11.844262       39.75353
#> 5        30050    161        0       0        0        0.000000        0.00000
#> 6        30051    161        5       5        5        5.464892        7.46587
#>   cpue_nokm2_mean cpue_nokm2_var biomass_mt biomass_var population_count
#> 1        0.000000       0.000000     0.0000        0.00                0
#> 2        9.727109      11.764364   596.6316    79674.17           623874
#> 3        0.000000       0.000000     0.0000        0.00                0
#> 4        8.330015      12.116536   759.6633   163531.69           534268
#> 5        0.000000       0.000000     0.0000        0.00                0
#> 6        3.231812       2.242676   339.9194    28884.78           201021
#>   population_var                              common_name        species_name
#> 1              0 rougheye and blackspotted rockfish unid.                <NA>
#> 2    48394352408                        rougheye rockfish Sebastes aleutianus
#> 3              0 rougheye and blackspotted rockfish unid.                <NA>
#> 4    49843060538                        rougheye rockfish Sebastes aleutianus
#> 5              0 rougheye and blackspotted rockfish unid.                <NA>
#> 6     8676712314                        rougheye rockfish Sebastes aleutianus
#>         area_type survey_code depth_min_m depth_max_m   area_name
#> 1 REGULATORY AREA         GOA           1        1000 Western GOA
#> 2 REGULATORY AREA         GOA           1        1000 Western GOA
#> 3 REGULATORY AREA         GOA           1        1000 Western GOA
#> 4 REGULATORY AREA         GOA           1        1000 Western GOA
#> 5 REGULATORY AREA         GOA           1        1000 Western GOA
#> 6 REGULATORY AREA         GOA           1        1000 Western GOA
#>      area_description area_km2 design_year region regulatory_area
#> 1 WESTERN GOA - INPFC       NA        2024     NA              NA
#> 2 WESTERN GOA - INPFC       NA        2024     NA              NA
#> 3 WESTERN GOA - INPFC       NA        2024     NA              NA
#> 4 WESTERN GOA - INPFC       NA        2024     NA              NA
#> 5 WESTERN GOA - INPFC       NA        2024     NA              NA
#> 6 WESTERN GOA - INPFC       NA        2024     NA              NA
#>   inpfc_by_depth inpfc depth nmfs_statistical_area regulatory_area_by_depth
#> 1             NA    NA    NA                    NA                       NA
#> 2             NA    NA    NA                    NA                       NA
#> 3             NA    NA    NA                    NA                       NA
#> 4             NA    NA    NA                    NA                       NA
#> 5             NA    NA    NA                    NA                       NA
#> 6             NA    NA    NA                    NA                       NA
#>   subarea      akfin_load_date                                        code_name
#> 1      NA 2026-11-18T00:00:00Z 30050 - rougheye and blackspotted rockfish unid.
#> 2      NA 2026-11-18T00:00:00Z                        30051 - rougheye rockfish
#> 3      NA 2026-11-18T00:00:00Z 30050 - rougheye and blackspotted rockfish unid.
#> 4      NA 2026-11-18T00:00:00Z                        30051 - rougheye rockfish
#> 5      NA 2026-11-18T00:00:00Z 30050 - rougheye and blackspotted rockfish unid.
#> 6      NA 2026-11-18T00:00:00Z                        30051 - rougheye rockfish
#>   stock
#> 1     1
#> 2     1
#> 3     1
#> 4     1
#> 5     1
#> 6     1

# trying the same thing with the other functions produces the same generic error as when the token is expired.
```

## Cruise and haul tables

Haul and cruise level details are available for download as well. This
information is largely prejoined into the data tables. Download these
tables in full and manipulate in R.

``` r
gap_haul<-get_gap_haul()
#> Time Elapsed: 26.16 secs

gap_cruise<-get_gap_cruise()
#> Time Elapsed: 0.3 secs

head(gap_haul)
#>   year survey_definition_id                        survey_name survey_code
#> 1 2005                   47 Gulf of Alaska Bottom Trawl Survey         GOA
#> 2 2005                   47 Gulf of Alaska Bottom Trawl Survey         GOA
#> 3 2005                   47 Gulf of Alaska Bottom Trawl Survey         GOA
#> 4 2005                   47 Gulf of Alaska Bottom Trawl Survey         GOA
#> 5 2005                   47 Gulf of Alaska Bottom Trawl Survey         GOA
#> 6 2005                   47 Gulf of Alaska Bottom Trawl Survey         GOA
#>   cruisejoin hauljoin haul haul_type performance      date_time_start
#> 1       -608   -13062  183         3        0.00 2005-07-02T00:00:00Z
#> 2       -608   -13063  184         3        0.00 2005-07-02T00:00:00Z
#> 3       -608   -13064  185         3        1.11 2005-07-02T00:00:00Z
#> 4       -608   -13065  186         3        0.00 2005-07-02T00:00:00Z
#> 5       -608   -13066  187         3        0.00 2005-07-03T00:00:00Z
#> 6       -608   -13067  188         3        0.00 2005-07-03T00:00:00Z
#>   duration_hr distance_fished_km net_width_m net_measured net_height_m stratum
#> 1       0.256              1.431      15.470            1        7.524      31
#> 2       0.266              1.495      15.668            1        7.417      31
#> 3       0.258              1.440      15.705            1        7.581      31
#> 4       0.262              1.477      15.127            1        7.225      31
#> 5       0.257              1.462      16.420            1        6.550     330
#> 6       0.262              1.478      15.949            1        6.668     330
#>   latitude_dd_start latitude_dd_end longitude_dd_start longitude_dd_end station
#> 1          57.46529        57.47803          -151.1313        -151.1304 228-121
#> 2          57.45372        57.45961          -151.2179        -151.2399 227-121
#> 3          57.61075        57.62205          -151.0859        -151.0754 229-124
#> 4          57.83390        57.82148          -150.5573        -150.5644 235-129
#> 5          57.53942        57.53059          -150.1437        -150.1611 240-122
#> 6          57.49053        57.48185          -150.1499        -150.1679 240-121
#>   depth_gear_m depth_m bottom_type surface_temperature_c gear_temperature_c
#> 1           79      87           4                  10.3                7.3
#> 2           83      90           4                  10.7                7.2
#> 3           71      79        <NA>                  10.6                7.7
#> 4           79      86        <NA>                  11.3                6.7
#> 5          326     333        <NA>                  12.6                4.5
#> 6          468     475        <NA>                  12.9                4.0
#>   wire_length_m gear accessories      akfin_load_date design_year
#> 1           320  172         129 2026-11-18T00:00:00Z        2024
#> 2           320  172         129 2026-11-18T00:00:00Z        2024
#> 3           274  172         129 2026-11-18T00:00:00Z        2024
#> 4           320  172         129 2026-11-18T00:00:00Z        2024
#> 5           823  172         129 2026-11-18T00:00:00Z        2024
#> 6          1097  172         129 2026-11-18T00:00:00Z        2024
#>                   region     regulatory_area             inpfc_by_depth
#> 1 GOA Region: All Strata CENTRAL GOA - INPFC   Kodiak Area 1-100 meters
#> 2 GOA Region: All Strata CENTRAL GOA - INPFC   Kodiak Area 1-100 meters
#> 3 GOA Region: All Strata CENTRAL GOA - INPFC   Kodiak Area 1-100 meters
#> 4 GOA Region: All Strata CENTRAL GOA - INPFC   Kodiak Area 1-100 meters
#> 5 GOA Region: All Strata CENTRAL GOA - INPFC Kodiak Area 301-500 meters
#> 6 GOA Region: All Strata CENTRAL GOA - INPFC Kodiak Area 301-500 meters
#>                       inpfc                    depth nmfs_statistical_area
#> 1 Kodiak Area 1-1000 meters   All areas 1-100 meters                  <NA>
#> 2 Kodiak Area 1-1000 meters   All areas 1-100 meters                  <NA>
#> 3 Kodiak Area 1-1000 meters   All areas 1-100 meters                  <NA>
#> 4 Kodiak Area 1-1000 meters   All areas 1-100 meters                  <NA>
#> 5 Kodiak Area 1-1000 meters All areas 301-500 meters                  <NA>
#> 6 Kodiak Area 1-1000 meters All areas 301-500 meters                  <NA>
#>   regulatory_area_by_depth subarea
#> 1                     <NA>    <NA>
#> 2                     <NA>    <NA>
#> 3                     <NA>    <NA>
#> 4                     <NA>    <NA>
#> 5                     <NA>    <NA>
#> 6                     <NA>    <NA>
```

## Split Fractions

This table shows what proportion of fish are in the eastern or western
GOA. Its proper use is beyond the scope of this package documentation.
Use with caution. It is downloaded in its entirety.

``` r
split_fractions<-get_gap_split_fractions()
#> Time Elapsed: 0.19 secs
```
