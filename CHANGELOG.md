# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.8](https://github.com/jdrouet/git-metrics/compare/v0.2.7...v0.2.8) - 2027-01-01

### Fixed

- *(ci)* publish release binaries when called from release-plz ([#290](https://github.com/jdrouet/git-metrics/pull/290))
- *(git2)* explain revision errors on a repository without commits ([#292](https://github.com/jdrouet/git-metrics/pull/292))
- *(ci)* unblock security audit and clippy on current stable ([#291](https://github.com/jdrouet/git-metrics/pull/291))

### Other

- *(deps)* bump thiserror from 2.0.24 to 2.0.27 ([#305](https://github.com/jdrouet/git-metrics/pull/305))
- *(deps)* bump tracing from 0.1.44 to 0.1.45 ([#302](https://github.com/jdrouet/git-metrics/pull/302))
- *(deps)* bump thiserror from 2.0.21 to 2.0.24 ([#303](https://github.com/jdrouet/git-metrics/pull/303))
- *(deps)* bump tracing-subscriber from 0.3.23 to 0.3.24 ([#301](https://github.com/jdrouet/git-metrics/pull/301))
- *(deps)* bump indexmap from 2.14.2 to 2.15.0 ([#300](https://github.com/jdrouet/git-metrics/pull/300))
- *(deps)* bump clap from 4.6.9 to 4.6.10 ([#295](https://github.com/jdrouet/git-metrics/pull/295))
- *(deps)* bump toml from 1.2.1+spec-1.1.0 to 1.2.3+spec-1.1.0 ([#296](https://github.com/jdrouet/git-metrics/pull/296))
- *(deps)* bump serde_json from 1.0.154 to 1.0.157 ([#298](https://github.com/jdrouet/git-metrics/pull/298))
- *(deps)* bump serde from 1.0.229 to 1.0.230 ([#299](https://github.com/jdrouet/git-metrics/pull/299))
- *(deps)* update cargo dependencies ([#293](https://github.com/jdrouet/git-metrics/pull/293))
- *(deps)* bump actions-rust-lang/setup-rust-toolchain from 1 to 2 ([#286](https://github.com/jdrouet/git-metrics/pull/286))
- *(deps)* bump indexmap from 2.14.0 to 2.14.1 ([#282](https://github.com/jdrouet/git-metrics/pull/282))
- *(deps)* bump thiserror from 2.0.19 to 2.0.20 ([#281](https://github.com/jdrouet/git-metrics/pull/281))
- *(deps)* bump clap from 4.6.5 to 4.6.6 ([#280](https://github.com/jdrouet/git-metrics/pull/280))
- *(deps)* bump clap from 4.6.4 to 4.6.5 ([#279](https://github.com/jdrouet/git-metrics/pull/279))
- *(deps)* update dependencies ([#278](https://github.com/jdrouet/git-metrics/pull/278))
- *(deps)* bump clap from 4.6.1 to 4.6.2 ([#275](https://github.com/jdrouet/git-metrics/pull/275))
- *(deps)* bump mockall from 0.14.0 to 0.15.0 ([#273](https://github.com/jdrouet/git-metrics/pull/273))
- *(deps)* bump actions/cache from 5 to 6 ([#272](https://github.com/jdrouet/git-metrics/pull/272))
- *(deps)* bump actions/checkout from 6 to 7 ([#270](https://github.com/jdrouet/git-metrics/pull/270))

## [0.2.7](https://github.com/jdrouet/git-metrics/compare/v0.2.6...v0.2.7) - 2026-04-26

### Added

- *(cli)* allow overriding config path via --config ([#265](https://github.com/jdrouet/git-metrics/pull/265))

### Fixed

- ignore broken pipe error ([#263](https://github.com/jdrouet/git-metrics/pull/263))
- remove dead code
- clippy linter update

### Other

- *(cli)* replace hand-written verbosity parsing with clap-verbosity-flag ([#264](https://github.com/jdrouet/git-metrics/pull/264))
- *(deps)* bundle dependabot bumps ([#262](https://github.com/jdrouet/git-metrics/pull/262))
- *(deps)* bump actions/cache from 4 to 5 ([#254](https://github.com/jdrouet/git-metrics/pull/254))
- *(deps)* bump nu-ansi-term from 0.50.1 to 0.50.3 ([#238](https://github.com/jdrouet/git-metrics/pull/238))
- *(deps)* bump toml from 0.9.7 to 0.9.8 ([#236](https://github.com/jdrouet/git-metrics/pull/236))
- *(deps)* bump thiserror from 2.0.16 to 2.0.17 ([#235](https://github.com/jdrouet/git-metrics/pull/235))
- *(deps)* bump clap from 4.5.47 to 4.5.48 ([#228](https://github.com/jdrouet/git-metrics/pull/228))
- *(deps)* bump tempfile from 3.22.0 to 3.23.0 ([#230](https://github.com/jdrouet/git-metrics/pull/230))
- *(deps)* bump serde from 1.0.225 to 1.0.228 ([#232](https://github.com/jdrouet/git-metrics/pull/232))
- *(deps)* bump toml from 0.9.6 to 0.9.7 ([#226](https://github.com/jdrouet/git-metrics/pull/226))
- *(deps)* bump toml from 0.9.5 to 0.9.6 ([#225](https://github.com/jdrouet/git-metrics/pull/225))
- *(deps)* bump serde from 1.0.219 to 1.0.224 ([#224](https://github.com/jdrouet/git-metrics/pull/224))
- *(deps)* bump indexmap from 2.11.1 to 2.11.3 ([#223](https://github.com/jdrouet/git-metrics/pull/223))
- *(deps)* bump serde_json from 1.0.143 to 1.0.145 ([#222](https://github.com/jdrouet/git-metrics/pull/222))
- *(deps)* bump tempfile from 3.21.0 to 3.22.0 ([#220](https://github.com/jdrouet/git-metrics/pull/220))
- *(deps)* bump indexmap from 2.11.0 to 2.11.1 ([#221](https://github.com/jdrouet/git-metrics/pull/221))
- *(deps)* bump tracing-subscriber from 0.3.19 to 0.3.20 ([#218](https://github.com/jdrouet/git-metrics/pull/218))
- *(deps)* bump clap from 4.5.46 to 4.5.47 ([#219](https://github.com/jdrouet/git-metrics/pull/219))
- *(deps)* bump clap from 4.5.45 to 4.5.46 ([#217](https://github.com/jdrouet/git-metrics/pull/217))
- *(deps)* bump indexmap from 2.10.0 to 2.11.0 ([#216](https://github.com/jdrouet/git-metrics/pull/216))
- *(deps)* bump actions/checkout from 4 to 5 ([#209](https://github.com/jdrouet/git-metrics/pull/209))
- *(deps)* bump serde_json from 1.0.142 to 1.0.143 ([#214](https://github.com/jdrouet/git-metrics/pull/214))
- *(deps)* bump tempfile from 3.20.0 to 3.21.0 ([#213](https://github.com/jdrouet/git-metrics/pull/213))
- *(deps)* bump clap from 4.5.42 to 4.5.45 ([#210](https://github.com/jdrouet/git-metrics/pull/210))
- *(deps)* bump toml from 0.9.4 to 0.9.5 ([#205](https://github.com/jdrouet/git-metrics/pull/205))
- *(deps)* bump thiserror from 2.0.12 to 2.0.16 ([#215](https://github.com/jdrouet/git-metrics/pull/215))
- *(deps)* bump amannn/action-semantic-pull-request from 5 to 6 ([#212](https://github.com/jdrouet/git-metrics/pull/212))
- *(deps)* bump serde_json from 1.0.141 to 1.0.142 ([#203](https://github.com/jdrouet/git-metrics/pull/203))
- *(deps)* bump toml from 0.9.0 to 0.9.4 ([#202](https://github.com/jdrouet/git-metrics/pull/202))
- *(deps)* bump serde_json from 1.0.140 to 1.0.141 ([#199](https://github.com/jdrouet/git-metrics/pull/199))
- *(deps)* bump clap from 4.5.41 to 4.5.42 ([#201](https://github.com/jdrouet/git-metrics/pull/201))
- *(deps)* bump clap from 4.5.40 to 4.5.41 ([#196](https://github.com/jdrouet/git-metrics/pull/196))
- *(deps)* bump indexmap from 2.9.0 to 2.10.0 ([#194](https://github.com/jdrouet/git-metrics/pull/194))
- *(deps)* bump toml from 0.8.23 to 0.9.0 ([#195](https://github.com/jdrouet/git-metrics/pull/195))
- *(deps)* bump clap from 4.5.39 to 4.5.40 ([#193](https://github.com/jdrouet/git-metrics/pull/193))
- *(deps)* bump toml from 0.8.22 to 0.8.23 ([#192](https://github.com/jdrouet/git-metrics/pull/192))
- *(deps)* bump clap from 4.5.38 to 4.5.39 ([#190](https://github.com/jdrouet/git-metrics/pull/190))
- *(deps)* bump auth-git2 from 0.5.7 to 0.5.8 ([#189](https://github.com/jdrouet/git-metrics/pull/189))
- *(deps)* bump clap from 4.5.37 to 4.5.38 ([#187](https://github.com/jdrouet/git-metrics/pull/187))
- *(deps)* bump tempfile from 3.19.1 to 3.20.0 ([#186](https://github.com/jdrouet/git-metrics/pull/186))

### Changed

- Replace hand-written verbosity parsing with `clap-verbosity-flag`. Adds a `-q`/`--quiet` flag. The `-v` count to log-level mapping is preserved (no flag = silent, `-v` = ERROR, `-vv` = WARN, `-vvv` = INFO, `-vvvv` = DEBUG, `-vvvvv` = TRACE).

### Removed

- Drop `VERBOSITY` environment variable support. Use `-v`/`-q` flags instead.

## [0.2.6](https://github.com/jdrouet/git-metrics/compare/v0.2.5...v0.2.6) - 2025-05-06

### Other

- update Cargo.lock dependencies

## [0.2.5](https://github.com/jdrouet/git-metrics/compare/v0.2.4...v0.2.5) - 2025-04-06

### Fixed

- apply clippy suggestion ([#163](https://github.com/jdrouet/git-metrics/pull/163))

### Other

- *(deps)* bump indexmap from 2.8.0 to 2.9.0 ([#178](https://github.com/jdrouet/git-metrics/pull/178))
- *(deps)* bump clap from 4.5.34 to 4.5.35 ([#177](https://github.com/jdrouet/git-metrics/pull/177))
- *(deps)* bump serde from 1.0.218 to 1.0.219 ([#169](https://github.com/jdrouet/git-metrics/pull/169))
- *(deps)* bump clap from 4.5.33 to 4.5.34 ([#176](https://github.com/jdrouet/git-metrics/pull/176))
- *(deps)* bump indexmap from 2.7.1 to 2.8.0 ([#171](https://github.com/jdrouet/git-metrics/pull/171))
- *(deps)* bump clap from 4.5.31 to 4.5.33 ([#175](https://github.com/jdrouet/git-metrics/pull/175))
- *(deps)* bump tempfile from 3.19.0 to 3.19.1 ([#174](https://github.com/jdrouet/git-metrics/pull/174))
- *(deps)* bump git2 from 0.20.0 to 0.20.1 ([#173](https://github.com/jdrouet/git-metrics/pull/173))
- *(deps)* bump tempfile from 3.18.0 to 3.19.0 ([#172](https://github.com/jdrouet/git-metrics/pull/172))
- *(deps)* bump tempfile from 3.17.1 to 3.18.0 ([#168](https://github.com/jdrouet/git-metrics/pull/168))
- *(deps)* bump thiserror from 2.0.11 to 2.0.12 ([#166](https://github.com/jdrouet/git-metrics/pull/166))
- *(deps)* bump serde_json from 1.0.138 to 1.0.140 ([#167](https://github.com/jdrouet/git-metrics/pull/167))
- *(deps)* bump similar-asserts from 1.6.1 to 1.7.0 ([#164](https://github.com/jdrouet/git-metrics/pull/164))
- *(deps)* bump clap from 4.5.30 to 4.5.31 ([#165](https://github.com/jdrouet/git-metrics/pull/165))
- *(deps)* bump serde from 1.0.217 to 1.0.218 ([#161](https://github.com/jdrouet/git-metrics/pull/161))
- *(deps)* bump tempfile from 3.16.0 to 3.17.1 ([#159](https://github.com/jdrouet/git-metrics/pull/159))
- *(deps)* bump clap from 4.5.29 to 4.5.30 ([#160](https://github.com/jdrouet/git-metrics/pull/160))
- *(deps)* bump clap from 4.5.28 to 4.5.29 ([#157](https://github.com/jdrouet/git-metrics/pull/157))
- *(deps)* bump auth-git2 from 0.5.5 to 0.5.7 ([#158](https://github.com/jdrouet/git-metrics/pull/158))
- *(deps)* bump toml from 0.8.19 to 0.8.20 ([#151](https://github.com/jdrouet/git-metrics/pull/151))
- *(deps)* bump serde_json from 1.0.137 to 1.0.138 ([#148](https://github.com/jdrouet/git-metrics/pull/148))
- *(deps)* bump similar-asserts from 1.6.0 to 1.6.1 ([#144](https://github.com/jdrouet/git-metrics/pull/144))
- *(deps)* bump tempfile from 3.15.0 to 3.16.0 ([#149](https://github.com/jdrouet/git-metrics/pull/149))
- *(deps)* bump clap from 4.5.26 to 4.5.28 ([#150](https://github.com/jdrouet/git-metrics/pull/150))
- *(deps)* bump indexmap from 2.7.0 to 2.7.1 ([#146](https://github.com/jdrouet/git-metrics/pull/146))
- *(deps)* bump serde_json from 1.0.135 to 1.0.137 ([#147](https://github.com/jdrouet/git-metrics/pull/147))
- *(deps)* bump thiserror from 2.0.10 to 2.0.11 ([#143](https://github.com/jdrouet/git-metrics/pull/143))
- *(deps)* bump thiserror from 2.0.9 to 2.0.10 ([#140](https://github.com/jdrouet/git-metrics/pull/140))
- *(deps)* bump clap from 4.5.23 to 4.5.26 ([#141](https://github.com/jdrouet/git-metrics/pull/141))
- *(deps)* bump serde_json from 1.0.134 to 1.0.135 ([#139](https://github.com/jdrouet/git-metrics/pull/139))
- *(deps)* bump git2 from 0.19.0 to 0.20.0 ([#137](https://github.com/jdrouet/git-metrics/pull/137))
- *(deps)* bump tempfile from 3.14.0 to 3.15.0 ([#136](https://github.com/jdrouet/git-metrics/pull/136))
- *(deps)* bump serde from 1.0.216 to 1.0.217 ([#135](https://github.com/jdrouet/git-metrics/pull/135))
- *(deps)* bump serde_json from 1.0.133 to 1.0.134 ([#133](https://github.com/jdrouet/git-metrics/pull/133))
- *(deps)* bump thiserror from 2.0.8 to 2.0.9 ([#134](https://github.com/jdrouet/git-metrics/pull/134))
- *(deps)* bump thiserror from 2.0.6 to 2.0.8 ([#132](https://github.com/jdrouet/git-metrics/pull/132))
- *(deps)* bump human-number from 0.1.3 to 0.1.4 ([#131](https://github.com/jdrouet/git-metrics/pull/131))
- *(deps)* bump serde from 1.0.215 to 1.0.216 ([#129](https://github.com/jdrouet/git-metrics/pull/129))
- display reports in markdown ([#127](https://github.com/jdrouet/git-metrics/pull/127))

## [0.2.4](https://github.com/jdrouet/git-metrics/compare/v0.2.3...v0.2.4) - 2024-12-10

### Added

- report check and diff in markdown (#126)
- create an export command (#84)
- add remote options for diff and check

### Other

- *(deps)* bump thiserror from 2.0.3 to 2.0.4 (#122)
- *(deps)* bump hashbrown from 0.15.0 to 0.15.2 (#124)
- *(deps)* bump tracing-subscriber from 0.3.18 to 0.3.19 (#120)
- *(deps)* bump indexmap from 2.6.0 to 2.7.0 (#121)
- apply clippy suggestions
- *(deps)* bump tracing from 0.1.40 to 0.1.41 (#119)
- *(deps)* bump serde_json from 1.0.132 to 1.0.133 (#117)
- *(deps)* bump mockall from 0.13.0 to 0.13.1 (#116)
- *(deps)* bump clap from 4.5.20 to 4.5.21 (#115)
- *(deps)* bump thiserror from 2.0.1 to 2.0.3 (#113)
- *(deps)* bump serde from 1.0.214 to 1.0.215 (#114)
- *(deps)* bump thiserror from 1.0.66 to 2.0.1 (#112)
- *(deps)* bump tempfile from 3.13.0 to 3.14.0 (#111)
- *(deps)* bump thiserror from 1.0.65 to 1.0.66 (#108)
- *(deps)* bump serde from 1.0.213 to 1.0.214 (#107)
- *(deps)* bump serde from 1.0.210 to 1.0.213 (#106)
- *(deps)* bump thiserror from 1.0.64 to 1.0.65 (#105)
- *(deps)* bump serde_json from 1.0.128 to 1.0.132 (#104)
- *(deps)* bump indexmap from 2.5.0 to 2.6.0 (#100)
- *(deps)* bump clap from 4.5.18 to 4.5.20 (#101)
- *(deps)* bump tempfile from 3.12.0 to 3.13.0 (#98)
- *(deps)* bump clap from 4.5.17 to 4.5.18 (#94)
- *(deps)* bump thiserror from 1.0.63 to 1.0.64 (#96)
- *(deps)* bump human-number from 0.1.2 to 0.1.3 (#97)
- *(deps)* bump rustsec/audit-check from 1.4.1 to 2.0.0 (#95)
- *(deps)* bump auth-git2 from 0.5.4 to 0.5.5 (#93)
- *(deps)* bump clap from 4.5.16 to 4.5.17 (#89)
- *(deps)* bump serde_json from 1.0.127 to 1.0.128 (#90)
- *(deps)* bump serde from 1.0.209 to 1.0.210 (#92)
- *(deps)* bump similar-asserts from 1.5.0 to 1.6.0 (#91)
- *(deps)* bump serde_json from 1.0.125 to 1.0.127 (#88)
- *(deps)* bump serde from 1.0.207 to 1.0.209 (#86)
- *(deps)* bump indexmap from 2.4.0 to 2.5.0 (#87)
- *(deps)* bump clap from 4.5.15 to 4.5.16 (#83)
- *(deps)* bump indexmap from 2.3.0 to 2.4.0 (#82)
- *(deps)* bump thiserror from 1.0.62 to 1.0.63 (#81)
- *(deps)* bump nu-ansi-term from 0.50.0 to 0.50.1 (#80)
- *(deps)* bump mockall from 0.12.1 to 0.13.0 (#79)
- *(deps)* bump serde from 1.0.206 to 1.0.207 (#78)
- *(deps)* bump toml from 0.8.14 to 0.8.19 (#74)
- add permission for check action
- *(deps)* bump serde from 1.0.204 to 1.0.206 (#73)
- *(deps)* bump tempfile from 3.10.1 to 3.12.0 (#76)
- *(deps)* bump indexmap from 2.2.6 to 2.3.0 (#75)
- *(deps)* bump clap from 4.5.9 to 4.5.15 (#72)
- *(deps)* bump actions/checkout from 3 to 4 (#71)
- *(deps)* bump actions/cache from 3 to 4 (#70)
- multiple upgrades (#68)

## [0.2.3](https://github.com/jdrouet/git-metrics/compare/v0.2.2...v0.2.3) - 2024-08-06

### Added
- create init command

## [0.2.2](https://github.com/jdrouet/git-metrics/compare/v0.2.1...v0.2.2) - 2024-08-03

### Added
- create import command ([#66](https://github.com/jdrouet/git-metrics/pull/66))

### Fixed
- add missing checkout for releasing binaries

### Other
- fix readme example
- update readme with current import command state
- execute git check even on push
- replace old actions locations to new ones
- use action for checking metrics ([#65](https://github.com/jdrouet/git-metrics/pull/65))

## [0.2.1](https://github.com/jdrouet/git-metrics/compare/v0.2.0...v0.2.1) - 2024-07-20

### Added
- introduce absolute changes ([#63](https://github.com/jdrouet/git-metrics/pull/63))
- format numbers with unit ([#60](https://github.com/jdrouet/git-metrics/pull/60))
- add colors to output ([#53](https://github.com/jdrouet/git-metrics/pull/53))
- create a check command ([#46](https://github.com/jdrouet/git-metrics/pull/46))

### Other
- add format option to check command
- cross build linux binaries ([#61](https://github.com/jdrouet/git-metrics/pull/61))
- update project goals
- update readme with check command
- move format option to shared module
- make linux-amd64 build run outside of docker ([#56](https://github.com/jdrouet/git-metrics/pull/56))
- update dependencies ([#57](https://github.com/jdrouet/git-metrics/pull/57))
- move writing code out of service ([#52](https://github.com/jdrouet/git-metrics/pull/52))
- move display logic in cmd ([#51](https://github.com/jdrouet/git-metrics/pull/51))
- build deb files for linux ([#50](https://github.com/jdrouet/git-metrics/pull/50))
- make sure the check command answers as expected ([#49](https://github.com/jdrouet/git-metrics/pull/49))
- send a notification after release
- increase coverage for add command
- cover init command
- add license section to readme

## [0.2.0](https://github.com/jdrouet/git-metrics/compare/v0.1.4...v0.2.0) - 2024-06-30

### Added
- [**breaking**] hide previous metrics by default and add option ([#43](https://github.com/jdrouet/git-metrics/pull/43))

### Other
- add image to readme
- update readme to display report
- extract build workflow ([#41](https://github.com/jdrouet/git-metrics/pull/41))
- fix commit lint rules
- Add the repository field to Cargo.toml ([#39](https://github.com/jdrouet/git-metrics/pull/39))
- update condition for triggering deployment

## [0.1.4](https://github.com/jdrouet/git-metrics/compare/v0.1.3...v0.1.4) - 2024-06-19

### Added
- improve error message ([#35](https://github.com/jdrouet/git-metrics/pull/35))

## [0.1.3](https://github.com/jdrouet/git-metrics/compare/v0.1.2...v0.1.3) - 2024-06-18

### Added
- allow to set verbosity with env variable

### Other
- configure to print the metrics diff ([#33](https://github.com/jdrouet/git-metrics/pull/33))
- auto release binaries
- update goals on readme
- update usage in readme

## [0.1.2](https://github.com/jdrouet/git-metrics/compare/v0.1.1...v0.1.2) - 2024-06-04

### Added
- create diff command ([#31](https://github.com/jdrouet/git-metrics/pull/31))

### Fixed
- update metric format to follow prometheus

### Other
- update local refs and service ([#30](https://github.com/jdrouet/git-metrics/pull/30))
- move cli logic to service
- rename Bakend proto
- remove stderr from executor
- rename repository to backend

## [0.1.1](https://github.com/jdrouet/git-metrics/compare/v0.1.0...v0.1.1) - 2024-05-27

### Added
- create log command ([#24](https://github.com/jdrouet/git-metrics/pull/24))
- handle note conflicts ([#23](https://github.com/jdrouet/git-metrics/pull/23))
- make git2 work on github ([#16](https://github.com/jdrouet/git-metrics/pull/16))
- allow to pick backend implementation ([#12](https://github.com/jdrouet/git-metrics/pull/12))

### Other
- limit release when code changes
- limit code testing when code changes
- build git-metrics for windows ([#27](https://github.com/jdrouet/git-metrics/pull/27))
- build binary for apple-darwin ([#26](https://github.com/jdrouet/git-metrics/pull/26))
- build binaries using docker ([#25](https://github.com/jdrouet/git-metrics/pull/25))
- update readme with instructions
- update readme.md
- apply clippy suggestion
- parse tag as a struct
- use macro to handle errors
- push using command backend
- only release if event is workflow dispatch
- add some integration tests ([#21](https://github.com/jdrouet/git-metrics/pull/21))
- rename protocol option to backend ([#15](https://github.com/jdrouet/git-metrics/pull/15))
- remove extra command
- create configuration to release binaries ([#13](https://github.com/jdrouet/git-metrics/pull/13))
- release ([#10](https://github.com/jdrouet/git-metrics/pull/10))

## [0.1.0](https://github.com/jdrouet/git-metrics/releases/tag/v0.1.0) - 2024-05-19

### Added
- create command protocol ([#9](https://github.com/jdrouet/git-metrics/pull/9))
- create pull command ([#7](https://github.com/jdrouet/git-metrics/pull/7))
- add tracing logs ([#8](https://github.com/jdrouet/git-metrics/pull/8))
- create push command ([#5](https://github.com/jdrouet/git-metrics/pull/5))
- add command to remove metrics
- create command to add metric

### Fixed
- apply clippy suggestions

### Other
- create release-plz config
- add some integration testing ([#6](https://github.com/jdrouet/git-metrics/pull/6))
- check pushed binary size
- add some future commands to readme
- create config to monitor binary size ([#2](https://github.com/jdrouet/git-metrics/pull/2))
- create configuration files
- create readme
- rename context to tag, add tests and license
- simply show current metrics
- first commit
