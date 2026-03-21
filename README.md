# SPAS: Sub-National Population by Age and Sex

A public-domain collection of sub-national age and sex distributions for low- and middle-income countries, compiled from multiple international demographic data programs.

## Overview

This repository contains vector layers (GeoPackages) with population age-sex structure at sub-national administrative levels. The collection spans over 1,000 individual datasets from the 1960s to the present, covering countries across Africa, the Americas, Asia, Europe, and Oceania.

Each dataset pairs demographic tabulations of age and sex with sub-national boundary files, enabling spatially explicit analysis of population composition at fine geographic scales.

## Data Sources

The collection draws on four principal categories of data:

### Demographic and Health Surveys (DHS)
Household survey micro-data with age and sex from household rosters. Over 350 surveys from the late 1980s to 2023, covering 80+ countries. Spatial linkage via the Spatial Data Repository (SDR) shapefiles, additional geographic variables, and GPS cluster coordinates (where available).

### IPUMS-International (IPUMS-I)
Random samples of census micro-data, curated by the Minnesota Population Center. Over 300 datasets from the 1960s to 2020, with linked sub-national boundary files (harmonized and un-harmonized versions). Covers countries in Latin America, Asia, Africa, and Europe.

### Integrated Historical GIS (IHGIS)
<!-- TODO: Expand when SPAS_Documentation_JRC_V1.docx is available -->
Historical census tabulations with associated boundary files, providing additional temporal depth for selected countries.

### National Statistical Offices (NSO)
Tabulated age-sex data obtained directly from country statistical offices or via on-line REDATAM cross-tabulation tools. Includes census-year tabulations supplemented in some cases by tailored shapefiles. Coverage is being extended on an ongoing basis.

### Additional Sources
- **U.S. Census Bureau International Programs (USCB):** Full-census tabulations of age and sex at sub-national levels 1-3, adjusted and linked to boundary files.
- **Multiple Indicator Cluster Surveys (MICS):** UNICEF-supported survey micro-data from 1999 to 2023, with boundary files from IPUMS-I collaboration or GADM.
- **World Fertility Surveys (WFS):** Early survey micro-data (1974-1980) with matched sub-national boundaries.
- **REDATAM:** Full census micro-data for Latin American countries.

## Data Format

Datasets are distributed as **GeoPackage (.gpkg)** files containing:
- Vector geometries of sub-national administrative boundaries
- Attribute tables with population counts or percentages by age group and sex
- Metadata on the data source, year, and administrative level

<!-- TODO: Add details on naming conventions, age-group definitions, and variable schemas -->

## Spatial Framework

Sub-national boundaries are preserved in their original, year-specific form rather than forced into artificially harmonized units. This approach retains meaningful spatial variation and avoids the information loss inherent in lowest-common-denominator boundary harmonization.

Where applicable, demographic data can be linked to the Global Human Settlement Layer (GHSL) built-up land rasters (100 m resolution, 1975-present) to identify within-administrative-unit settlement patterns.

## Known Data Quality Considerations

Users should be aware of known measurement issues in the underlying sources:

- **Under-5 undercount:** Census and survey sources systematically undercount children under age 5 relative to UN World Population Prospects benchmarks (typically < 3 percentage points).
- **Age exaggeration at 60+:** Reported percentages of the elderly tend to exceed corrected estimates by 1-2 percentage points.
- **Age heaping:** Over-concentration of reported ages on digits ending in 0 (and to a lesser extent 5), especially pronounced for ages 60 and above.

These patterns are documented in detail in Montgomery et al. (2025).

## Citation

If you use this collection, please cite:

> Montgomery, M.R., Agu, E.J., Balk, D., Carioli, A., Leyk, S., Noi, E., Zhu, T.P., and Martinez, J.F. (2026). Subnational Population and Administrative Spatial (SPAS) Data Collection.

Users are recommended to refer to the specific country-year-collection GeoPackage used in their work <!-- TODO: add example filename --> and include the date of download.

## Related Projects

- [Gridded Population of the World (GPW)](https://sedac.ciesin.columbia.edu/data/collection/gpw-v4)
- [Global Human Settlement Layer (GHSL)](https://human-settlement.emergency.copernicus.eu/)
- [WorldPop](https://www.worldpop.org/)
- [IPUMS-International](https://international.ipums.org/international/)
- [DHS Program](https://dhsprogram.com/)
- [MICS (UNICEF)](https://mics.unicef.org/)

## Team

- Mark R. Montgomery (Stony Brook University)
- Emanuel Agu (CUNY Institute for Demographic Research)
- Deborah Balk (CUNY Institute for Demographic Research)
- Alessandra Carioli (Joint Research Centre, European Commission)
- Stefan Leyk (University of Colorado, Boulder)
- Evgeny Noi (University of Bristol)
- Juan F. Martinez (CIESIN, Columbia University)
- Tsu P. Zhu (CUNY Institute for Demographic Research)

## License

See [LICENSE](LICENSE) for details.
