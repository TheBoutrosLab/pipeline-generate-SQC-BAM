# Changelog

All notable changes to the pipeline-name pipeline.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Update release action to use GitHub App

## [2.1.1] - 2026-12-04

### Changed

- Trigger Nextflow configuration tests with `pull_request` instead of `pull_request_target`

## [2.1.0] - 2026-11-20

### Changed

- Disable `ociAutoPull` when library or cache dir is given

## [2.0.0] - 2026-10-30

### Changed

- Update to support Nextflow v25.10.5

## [1.5.2] - 2026-10-09

### Changed

- Update config submodule to fix task property access

## [1.5.1] - 2026-10-06

### Changed

- Update module submodule with CRAM validation handling

## [1.5.0] - 2026-08-28

### Changed

- Tar process logs on success

## [1.4.0] - 2026-07-08

### Added

- Add Singularity containerization profile

## [1.3.0] - 2026-05-29

### Changed

- Bump `pipeval_version` from `4.0.0-rc.2` to `5.2.0`

### Removed

- Usage of `addParams`
- Unnecessary `.command.*` output channels from processes

## [1.2.0] - 2026-04-28

### Added

- Add containerization profiles

### Changed

- Use `TheBoutrosLab` submodules
- Update SAMtools `v1.20` to `v1.23`
- Update Picard `v3.1.0` to `v3.4.0`
- Update mosdepth `v0.3.8` to `v0.3.13`
- Generalize resource allocations

## [1.1.0] - 2025-05-01

### Added

- Add `CollectHsMetrics`
- Add `intervals_bed` option
- Add `mosdepth` quantize workflow
- Add `mosdepth` coverage windows workflow
- Add `FastQC` workflow
- Add per readgroup and per library functionality
- Add `process_afterscript`
- Add Nextflow version requirement to `README`

### Changed

- Change to more descriptive algorithm names
- Fixed `CollectWgsMetrics` params equal to zero bug
- Update SAMtools 1.18 to 1.20
- Update NFTest for FastQC and new test sample
- Update repository/pipeline description
- Update Nextflow configuration test workflows

## [1.0.0] - 2024-03-12

### Changed

- Standardized input structure

## [1.0.0-rc.1] - 2024-03-08

### Added

- Add `schema.yaml`
- Add `template.config`
- Add `Qualimap bamqc`
- Add `CollectWgsMetrics`
- Add `F4.config`
- Add NFTest
- Add `SAMtools stats` process
- Add `CODEOWNERS`
- Add example input YAMLs
- Add pipeline-Nexflow-config as submodule
- Add pipeline-Nextflow-module as submodule
- Add workflow to build and deploy documentation GitHub Pages
- Add workflow to run Nextflow configuration regression tests

### Changed

- Changed pipeline name `pipeline-SQC-DNA` to `pipeline-generate-SQC-BAM`
- Use defaults for `CollectWgsMetrics` parameters
- Pipeline name in output dir changed to `generate-SQC-BAM`
- Changed `remove_duplicates` option to `samtools_remove_duplicates`
- Update flow chart in README
- Update README template
- Update PR template
- Use external `indexFile` function
- Allow multiple BAM input
- Input `read_length` through YAML
- Use `sanitize_uclahs_cds_id` from `pipeline-Nextflow-config`
- Update SAMtools 1.16.1 -> 1.18

[1.0.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.0.0-rc.1...v1.0.0
[1.0.0-rc.1]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/releases/tag/v1.0.0-rc.1
[1.1.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.0.0...v1.1.0
[1.2.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.1.0...v1.2.0
[1.3.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.2.0...v1.3.0
[1.4.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.3.0...v1.4.0
[1.5.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.4.0...v1.5.0
[1.5.1]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.5.0...v1.5.1
[1.5.2]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.5.1...v1.5.2
[2.0.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v1.5.2...v2.0.0
[2.1.0]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v2.0.0...v2.1.0
[2.1.1]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v2.1.0...v2.1.1
[unreleased]: https://github.com/TheBoutrosLab/pipeline-generate-SQC-BAM/compare/v2.1.1...HEAD
