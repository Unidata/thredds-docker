# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [5.12] - 2026-12-06

### Updated

- Updated to TDS 5.12.

## [5.11] - 2026-11-19

### Updated

- Updated to TDS 5.11.

## [5.10] - 2026-10-19

### Updated

- Updated to TDS 5.10, Tomcat 11, and JDK 17.
- Updated HDF5 to 1.14.6, zlib to 1.3.2, and netCDF-C to 4.10.1.
- Updated the container runtime and permissions model to use the security and configurable UID/GID support provided by unidata/tomcat-docker.
- Removed default Tomcat users and credentials; protected TDS functionality now requires site-specific user configuration.
- Removed the bundled TDM service and configuration. TDM is maintained separately in the tdm-docker repository.
- Removed legacy Docker Swarm support.
- Moved Java Preferences storage beneath the persistent TDS content directory.
- Added an option to skip native-library compilation for development builds.

## [5.9] - 2025-07-13
### Updated
- 5.9 release of the Unidata TDS wrapped in a Docker container

## [5.8] - 2025-10-23
### Updated
- 5.8 release of the Unidata TDS wrapped in a Docker container

## [5.7] - 2025-09-18
### Updated
- 5.7 release of the Unidata TDS wrapped in a Docker container
- the threddsIso plugin jar is no longer a separate install
- Docker ENV vars declared in non-deprecated manner
- Docker MAINTAINER is deprecated

## [5.6] - 2025-01-29
### Updated
- 5.6 release of the Unidata TDS wrapped in a Docker container
- switched Docker base image to `unidata/tomcat-docker:10-jdk17`
- updated `docker-compose.yml` and `docker-compose-swarm.yml`
- add thredds iso services to `WEB_INF/lib` directory
- updated Java options (javaopts.sh) for tds 5.6 (https://docs.unidata.ucar.edu/tds/5.6/userguide/running_tomcat.html)
- revised TDM reference link.
- Docker ENV vars declared in non-deprecated manner.

## [5.5] - 2023-05-01
### Updated
- 5.5 release of the Unidata TDS wrapped in a Docker container
- Updated `docker-compose.yml` and `docker-compose-swarm.yml`

## [5.4] - 2023-05-01
### Updated
- 5.4 release of the Unidata TDS wrapped in a Docker container
- Revamped README
- Updated netCDF to 4.9.2
- Updated HDF5 to 1.12.2
- Revamped Dockerfile reducing the number of layers

## [5.3] - 2021-12-21
### Updated
- 5.3 release of the Unidata TDS wrapped in a Docker container

## [5.2] - 2021-12-10
### Updated
- 5.2 release of the Unidata TDS wrapped in a Docker container

## [5.1] - 2021-12-01
### Updated
- 5.1 release of the Unidata TDS wrapped in a Docker container

## [5.0] - 2021-09-20
### Updated
- 5.0 release of the Unidata TDS wrapped in a Docker container
- Based on JDK 11 - OpenJDK
- Dumped Travis (will have to find an alternative)

## [4.6.17] - 2021-09-10
### Updated
- 4.6.17 release of the Unidata TDS wrapped in a Docker container

## [4.6.16.1] - 2021-02-23
### Updated
- 4.6.16.1 release of the Unidata TDS wrapped in a Docker container

## [4.6.15] - 2020-06-16
### Updated
- 4.6.15 release of the Unidata TDS wrapped in a Docker container
- readme revamp
- netcdf version update
- zlib version update
- shorter docker health check interval (10s)

## [4.6.14] - 2019-07-24
### Updated
- 4.6.14 release of the Unidata TDS wrapped in a Docker container
- Improved TDM documentation a bit

## [4.6.13] - 2019-02-12
### Updated
- 4.6.13 release of the Unidata TDS wrapped in a Docker container
- Docker compose to 3.7 version

### Removed
- Configs section in swarm compose

## [4.6.12] - 2018-12-12
### Added
- 4.6.12 release of the Unidata TDS wrapped in a Docker container
- Minor readme improvements
- Updated netCDF and related packages
- ncsos no longer needs a separate
- Use /dev/urandom for random numbers
- Updated to unidata/tomcat-docker:8.5
- Instructions for parameterizing uid/gid

## [4.6.11] - 2017-12-07
### Added
- 4.6.11 release of the Unidata TDS wrapped in a Docker container
- Changed artifacts.unidata.ucar.edu/content/repositories to artifacts.unidata.ucar.edu/repository¯
- Added Docker Swarm configuration and documentation
- Added docker healthcheck feature
- Added parameterization of JNA temporary directory
- Fixed HDF download URL
- Added TDM environment variables for running of the TDM
- Migrated docker-compose to version 3 of docker-compose
- Fixed trailing space
- Added parameterization of docker-compose w/ environment variables
- Changed to version 1.3 of ncsos
- Changed copyright to 2017
- Removed the TDM container which is now in its own repo: unidata/tdm-docker
- Added some information concerning docker-machine
- Added this CHANGELOG

## [4.6.10] - 2017-04-20
### Added
- 4.6.10 release of the Unidata TDS wrapped in a Docker container

[Unreleased]: https://github.com/Unidata/thredds-docker/compare/v5.12...HEAD
[5.12]: https://github.com/Unidata/thredds-docker/compare/v5.11...v5.12
[5.11]: https://github.com/Unidata/thredds-docker/compare/v5.10...v5.11
[5.10]: https://github.com/Unidata/thredds-docker/compare/v5.9...v5.10
[5.9]: https://github.com/Unidata/thredds-docker/compare/v5.8...v5.9
[5.8]: https://github.com/Unidata/thredds-docker/compare/v5.7...v5.8
[5.7]: https://github.com/Unidata/thredds-docker/compare/v5.6...v5.7
[5.6]: https://github.com/Unidata/thredds-docker/compare/v5.5...v5.6
[5.5]: https://github.com/Unidata/thredds-docker/compare/v5.4...v5.5
[5.4]: https://github.com/Unidata/thredds-docker/compare/v5.3...v5.4
[5.3]: https://github.com/Unidata/thredds-docker/compare/v5.2...v5.3
[5.2]: https://github.com/Unidata/thredds-docker/compare/v5.1...v5.2
[5.1]: https://github.com/Unidata/thredds-docker/compare/v5.0...v5.1
[5.0]: https://github.com/Unidata/thredds-docker/compare/v4.6.17...v5.0
[4.6.17]: https://github.com/Unidata/thredds-docker/compare/v4.6.16.1...v4.6.17
[4.6.16.1]: https://github.com/Unidata/thredds-docker/compare/v4.6.15...v4.6.16.1
[4.6.15]: https://github.com/Unidata/thredds-docker/compare/v4.6.14...v4.6.15
[4.6.14]: https://github.com/Unidata/thredds-docker/compare/v4.6.13...v4.6.14
[4.6.13]: https://github.com/Unidata/thredds-docker/compare/v4.6.12...v4.6.13
[4.6.12]: https://github.com/Unidata/thredds-docker/compare/v4.6.11...v4.6.12
[4.6.11]: https://github.com/Unidata/thredds-docker/compare/v4.6.10...v4.6.11
