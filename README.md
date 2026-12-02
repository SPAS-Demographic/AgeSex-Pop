# SPAS: Sub-National Population by Age and Sex

An openly available collection of sub-national age and sex distributions, compiled from multiple international demographic data programs.

## Overview

The collection consists of vector layers with population age-sex structure at sub-national administrative levels, enabling spatially explicit analysis of population composition at fine geographic scales. The data are distributed through the JRC (see [Data Access](#data-access)); this repository holds documentation only.

The collection spans over 1,800 individual datasets from the 1970s to the present, covering countries across Africa, the Americas, Asia, Europe, and Oceania.

## Data Access

The SPAS collection is published by the European Commission's Joint Research Centre (JRC) as **GHS-SPAS R2026**:

- **JRC Data Catalogue:** https://data.jrc.ec.europa.eu/dataset/37cd23da-4a31-44c4-b574-512fea196d34
- **data.europa.eu:** https://data.europa.eu/data/datasets/37cd23da-4a31-44c4-b574-512fea196d34?locale=en
- **DOI:** [10.2905/JRC.BC91D70](https://doi.org/10.2905/JRC.BC91D70)

## Data Format

Datasets are distributed as **GeoPackage (.gpkg)** files containing:
- Vector geometries of sub-national administrative boundaries
- Attribute tables with population counts or percentages by age group and sex
- Metadata on the data source, year, and administrative level

Each file holds a single layer, and its name is the dataset's `DatasetID` as listed in the SPAS Data Guide, for example `KEN_1999_IPUMS_District.gpkg` (country ISO3 code, year, source program, spatial unit).

## Spatial Framework

Sub-national boundaries are preserved in their original, year-specific form. This approach retains meaningful spatial variation and avoids the information loss inherent in lowest-common-denominator boundary harmonization.


## Known Data Quality Considerations

Users should be aware of known measurement issues in the underlying sources:

- **Under-5 undercount:** Census and survey sources systematically undercount children under age 5 relative to UN World Population Prospects benchmarks (typically < 3 percentage points).
- **Age exaggeration at 60+:** Reported percentages of the elderly tend to exceed corrected estimates by 1-2 percentage points.
- **Age heaping:** Over-concentration of reported ages on digits ending in 0 (and to a lesser extent 5), especially pronounced for ages 60 and above.

These patterns are documented in detail in Montgomery et al. (2025).

## Citation

If you use this collection, please cite:

> Montgomery, Mark R.; Agu, Emanuel J.; Carioli, Alessandra; Leyk, Stefan; Zhu, Tsu P.; Martinez, Juan F.; Berg, Aleksander; Balk, Deborah (2026): GHS-SPAS R2026 - Global Human Settlement Subnational Population by Age and Sex data Collection. European Commission, Joint Research Centre [Dataset]. doi: [10.2905/JRC.BC91D70](https://doi.org/10.2905/JRC.BC91D70)

Users are recommended to refer to the specific country-year-collection GeoPackage used in their work (e.g. `KEN_1999_IPUMS_District.gpkg`) and include the date of download.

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
- Alessandra Carioli (Joint Research Centre, European Commission)
- Stefan Leyk (University of Colorado, Boulder)
- Tsu P. Zhu (CUNY Institute for Demographic Research)
- Juan F. Martinez (CIESIN, Columbia University)
- Aleksander Berg (University of Colorado, Boulder)
- Deborah Balk (CUNY Institute for Demographic Research)
- Evgeny Noi (University of Bristol)

## License

The code and documentation in this repository are released under the GNU GPL v3.0 (see [LICENSE](LICENSE)). The data are not covered by this license: they are subject to the terms stated on the [JRC Data Catalogue page](https://data.jrc.ec.europa.eu/dataset/37cd23da-4a31-44c4-b574-512fea196d34).
