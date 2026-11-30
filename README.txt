SAFE-GRID benchmark data and scoring

This repository publishes the frozen evaluation artifact accompanying the
manuscript Safe-Grid: Input Timing and Cold-Start Transfer in Day-Ahead Load
Forecasting. The article is a manuscript in preparation, not an accepted paper.

Authors, in order: Sai Kalyani Rachapalli; Siddhartha Patnala; Manoj Pammina.

Download the dataset, predictions and standalone scorer:
https://github.com/sai-kalyani-22/SAFE-GRID-benchmark/releases/tag/v1.0.0

Archive: SAFE-GRID-DA20-private-candidate-v1.zip
Bytes: 887819059
SHA-256: a2cafa63843913b6db0421d6e0d9ee588093edcbad1fe98b02161c16454c8964

The artifact contains 20 U.S. balancing authorities: hourly task data, warmup,
exact forecast origins and evaluation indexes, normalization, saved predictions,
analysis tables, source provenance and a standalone scorer. Training covers
2022-01-08 to 2023-12-31; validation is 2024; primary evaluation is 2025;
robustness covers January-October 2026. Scoring does not train or select models.

Use the scorer README and pinned protocol.yaml inside the archive. Numerical
acceptance reproduced 225 baseline entries and 28 analysis tables; 1,485 summary
metrics agreed at six decimal places. This is reproduction from saved
predictions, not independent model retraining.

The archive retains its original filename and bytes, including historical
private-candidate and author-placeholder fields. PUBLIC_RELEASE_STATUS.json
supersedes only publication status and author credit. It does not alter data,
predictions, protocol choices, checksums or the original execution record.

The input archive is PUDL Raw EIA Form 930 version 99.0.0:
https://doi.org/10.5281/zenodo.23856424
That DOI identifies the upstream input, not this derived benchmark.
Weather sources are NOAA HRRR and NOAA/NCEI LCD/GHCNh.

Retain the source-specific terms and attribution in LICENSES.md inside the
archive. The scorer is Apache-2.0. No new blanket licence is assigned to
upstream data or to the combined dataset by this deposit. The historical
licence notice records the pre-release review stage; the author's explicit
publication approval on 2026-11-30 supersedes its pending-publication status.

No third-party literature full texts are included. This public repository
contains the approved benchmark and its metadata, not the private working
research repository or the complete training implementation.
