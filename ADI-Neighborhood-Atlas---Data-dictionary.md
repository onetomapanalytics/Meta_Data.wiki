## [ADI Neighborhood Atlas](https://github.com/onetomapanalytics/Meta_Data/wiki/Area-Deprivation-Index-%28ADI%29-Neighborhood-Atlas) - Data dictionary

### Block Group ADI Files

| **Variable** |  **Description**  |
|--------------|-------------------|
| GISJOIN      | Key linkage field to the block group shapefile served by NHGIS |
| FIPS         | The block group Census ID |
| ADI_NATRANK  | National percentile of block group ADI score |
| ADI_STATERNK | State-specific decile of block group ADI score |
| STATE        | State number |

### Zip+4 ADI Files

| **Variable** |  **Description**  |
|--------------|-------------------|
| TYPE |  P indicates post office; U indicates unique zip code; standard zip codes are left blank |
| ZIPID |  The 9-digit zip code ID  |
| FIPS |  The block group Census ID |
| GISJOIN |  Key linkage field to the block group shapefile served by NHGIS |
| ADI_NATRANK |  National percentile of block group ADI score |
| ADI_STATERNK |  State-specific decile of block group ADI score |