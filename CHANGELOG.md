# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.27.0] - 2026-12-31

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.42.0 → 0.43.0 (minor)

## [1.26.1] - 2026-12-31

### Changed
- Maven wrapper: use the script-only wrapper of maven-wrapper 3.4.0 without the `maven-wrapper.jar`

## [1.26.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.41.0 → 0.42.0 (minor)

## [1.25.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.39.0 → 0.41.0 (minor)

## [1.24.0] - 2026-12-30

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.38.0 → 0.39.0 (minor)
- **org.codehaus.mojo:license-maven-plugin**: 2.10.1 → 2.11.0 (minor)

## [1.23.0] - 2026-12-27

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.37.1 → 0.38.0 (minor)

## [1.22.0] - 2026-12-23

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.36.0 → 0.37.1 (minor)

## [1.21.0] - 2026-12-22

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.35.0 → 0.36.0 (minor)

## [1.20.0] - 2026-12-20

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.34.0 → 0.35.0 (minor)

## [1.19.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.33.0 → 0.34.0 (minor)

## [1.18.0] - 2026-12-18

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.32.0 → 0.33.0 (minor)

## [1.17.0] - 2026-12-17

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.31.0 → 0.32.0 (minor)

## [1.16.0] - 2026-12-16

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.30.0 → 0.31.0 (minor)

## [1.15.0] - 2026-12-16

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.29.0 → 0.30.0 (minor)

## [1.14.0] - 2026-12-13

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.28.0 → 0.29.0 (minor)

## [1.13.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.27.0 → 0.28.0 (minor)

## [1.12.0] - 2026-12-09

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.26.0 → 0.27.0 (minor)
- **org.codehaus.mojo:license-maven-plugin**: 2.10.0 → 2.10.1 (patch)

## [1.11.0] - 2026-12-06

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.25.0 → 0.26.0 (minor)

## [1.10.0] - 2026-12-03

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.24.0 → 0.25.0 (minor)

## [1.9.0] - 2026-12-02

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.23.0 → 0.24.0 (minor)

## [1.8.1] - 2026-12-01

### Changed
- Publish releases to Maven Central again

## [1.8.0] - 2026-11-29

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.22.0 → 0.23.0 (minor)

## [1.7.0] - 2026-11-26

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.21.0 → 0.22.0 (minor)

## [1.6.0] - 2026-11-26

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.20.1 → 0.21.0 (minor)
- **org.codehaus.mojo:license-maven-plugin**: 2.9.0 → 2.10.0 (minor)

## [1.5.1] - 2026-11-25

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.20.0 → 0.20.1 (patch)

## [1.5.0] - 2026-11-22

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.19.0 → 0.20.0 (minor)

## [1.4.0] - 2026-11-18

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.18.0 → 0.19.0 (minor)

## [1.3.2] - 2026-11-18

### Changed
- Build with Java 25, which the pipeline's recording of the deployed files needs, so that releases are mirrored

## [1.3.1] - 2026-11-18

### Fixed
- Deploy releases to the jEAP Nexus repository again, after the validation on Maven Central, as the jEAP parent does, which also restores the SBOM for the pipeline's Trivy scan

### Changed
- Do not wait for the publication on Maven Central, only for its validation, as the jEAP parent does
- Mirror the published artifacts to the further jEAP repositories

## [1.3.0] - 2026-11-15

### Dependencies
- **org.codehaus.mojo:license-maven-plugin**: 2.8.0 → 2.9.0 (minor)

## [1.2.0] - 2026-11-09

### Dependencies
- **org.codehaus.mojo:license-maven-plugin**: 2.7.1 → 2.8.0 (minor)

## [1.1.1] - 2026-10-27

### Dependencies
- **org.jacoco:jacoco-maven-plugin**: 0.8.15 → 0.8.16 (patch)

## [1.1.0] - 2026-09-17

### Dependencies
- **org.jacoco:jacoco-maven-plugin**: 0.8.12 → 0.8.15 (patch)
- **org.codehaus.mojo:license-maven-plugin**: 2.4.0 → 2.7.1 (minor)

## [1.0.3] - 2025-02-07

### Changed

- Maven central publication

## [1.0.2] - 2024-11-01

### Changed

- Prepared OSS distribution

## [1.0.1] - 2024-11-01

### Changed

- Removed colon after heading in template

## [1.0.0] - 2024-11-01

### Added

- Third-party license list file template for the Maven License Plugin
