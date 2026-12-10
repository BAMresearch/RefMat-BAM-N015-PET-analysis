# RefMat BAM-N015 PET data

This directory contains raw in-house measurement data acquired during the characterization of the BAM-N015 reference material and during the homogeneity and stability studies. The data focus on the hydrodynamic diameter of poly(ethylene terephthalate) nanoparticles and consist of instrument-generated raw data and associated measurement records. Dynamic light scattering (DLS) was used to measure the hydrodynamic diameter of the particles in accordance with ISO 22412. Data processing, statistical evaluation, and the resulting assessment of homogeneity and stability are provided in the associated analysis repository: https://github.com/BAMresearch/RefMat-BAM-N015-PET-analysis

## Availability

It can be found as a dataset on Zenodo: https://zenodo.org/records/25055039

## Expected Contents

    2022_2023_2024_stability
    2025_ALV_homogeneity
    2025_Litesizer_500_homogeneity
    data_2025-08-13
    data_2025-10-06
    CITATION.cff
    LICENSE
    README.md

## Checksums

    md5sum -b RefMat-BAM-N015-PET-data-v1.0.0.zip 

    a73208522c0a6cb32338810cf68d6c7f *RefMat-BAM-N015-PET-data-v1.0.0.zip

    sha256sum -b RefMat-BAM-N015-PET-data-v1.0.0.zip 

    b31b621ed6a5311fe0de6412f3baaddea898d81c9ab1e8247a1a55f2840f6dd7 *RefMat-BAM-N015-PET-data-v1.0.0.zip

    b2sum -b RefMat-BAM-N015-PET-data-v1.0.0.zip

    642448d110e0c62e163d92fa8925ce1487f717c8fc94a0f4b8ba9780913146dbe4acebc06d5b68f3da2bec2bf35ed8c8abf6cd51afc2eb5b37c35bd9d6194a5c *RefMat-BAM-N015-PET-data-v1.0.0.zip

## License

This dataset is licensed under the Creative Commons Attribution 4.0 International license (CC BY 4.0).

SPDX-License-Identifier: CC-BY-4.0

You are free to share and adapt the data for any purpose, including commercial purposes, provided that appropriate credit is given, a link to the license is provided, and any changes are indicated.

The full license text is available at:
https://creativecommons.org/licenses/by/4.0/legalcode

Unless otherwise stated, all files in this repository are covered by this license. Third-party materials, if any, are excluded from this license and remain subject to their respective terms.

## Recommended citation

Please cite the raw measurement data as follows:

Bundesanstalt für Materialforschung und –prüfung (BAM), Unter den Eichen 87, 12205 Berlin, Germany (2026).
Instrument-generated raw data from dynamic light scattering measurements for the characterization of the BAM-N015 reference material and the assessment of its homogeneity and stability.
Version 1.0.0.
https://doi.org/10.5281/zenodo.25055039

## Commands for prepare & publish

Validate the `CITATION.cff` in this folder:

    cffconvert --validate 2>&1 | less

Create the archive for upload:

    zip -r RefMat-BAM-N015-PET-data-v1.0.0.zip data* 20* README.md LICENSE CITATION.cff
