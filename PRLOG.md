# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- chore-baseline audit and bump toolkit to 8.1.1(pr [#266])
- chore-add verify-signatures policy(pr [#267])
- chore-turn on the verify-signatures hard stop(pr [#268])
- chore-adopt CLAUDE.md and agent signing hook(pr [#270])
- docs-replace CLAUDE.md with the thin version(pr [#271])

### Fixed

- deps: update rust crate tame-index to 0.27.1(pr [#255])
- deps: update rust crate webpki-roots to 1.0.11(pr [#256])
- deps: lock file maintenance(pr [#257])
- deps: lock file maintenance(pr [#258])
- deps: lock file maintenance(pr [#259])
- deps: update rust crate clap to 4.6.10(pr [#260])
- deps: update rust crate env_logger to 0.11.12(pr [#261])
- deps: update rust crate log to 0.4.35(pr [#262])
- deps: update rust crate tame-index to 0.28.0(pr [#263])
- deps: update rust crate rstest to 0.29.1(pr [#265])
- deps: lock file maintenance(pr [#269])
- deps: lock file maintenance(pr [#272])
- deps: lock file maintenance(pr [#273])
- deps: update dependency toolkit to v8.1.3(pr [#274])
- deps: update rust crate env_logger to 0.11.13(pr [#275])
- deps: update rust crate rustls to 0.23.49(pr [#276])
- deps: update rust crate tame-index to 0.28.1(pr [#277])
- deps: update rust crate thiserror to 2.0.24(pr [#278])
- deps: lock file maintenance(pr [#279])
- deps: lock file maintenance(pr [#283])
- deps: update rust crate reqwest to 0.13.6(pr [#280])
- deps: update rust crate thiserror to 2.0.32(pr [#281])
- deps: update dependency toolkit to v9(pr [#282])

## [0.1.34] - 2026-10-22

### Fixed

- deps: lock file maintenance(pr [#250])
- deps: lock file maintenance(pr [#254])
- deps: update rust crate tame-index to 0.27.0(pr [#249])
- deps: update rust crate smol_str to 0.3.7(pr [#251])
- deps: update rust crate webpki-roots to 1.0.10(pr [#252])
- deps: update rust crate rstest to 0.28.0(pr [#253])

## [0.1.33] - 2026-10-16

### Changed

- chore-remove redundant toolkit/label job(pr [#223])
- chore-add ci-skip marker to release commit(pr [#231])

### Fixed

- deps: update dependency toolkit to v7(pr [#229])
- deps: lock file maintenance(pr [#224])
- deps: update rust crate clap to 4.6.6(pr [#225])
- deps: update rust crate log to 0.4.34(pr [#226])
- deps: update rust crate rustls to 0.23.43(pr [#227])
- deps: update rust crate thiserror to 2.0.20(pr [#228])
- deps: lock file maintenance(pr [#230])
- deps: update rust crate rustls to v0.23.45 [security](pr [#232])
- deps: lock file maintenance(pr [#233])
- deps: update dependency toolkit to v8(pr [#241])
- deps: lock file maintenance(pr [#234])
- deps: update rust crate clap to 4.6.7(pr [#235])
- deps: update rust crate reqwest to 0.13.5(pr [#236])
- deps: update rust crate rustls to 0.23.45(pr [#237])
- deps: update rust crate thiserror to 2.0.21(pr [#238])
- deps: update rust crate rstest to 0.27.0(pr [#240])
- deps: lock file maintenance(pr [#242])
- deps: lock file maintenance(pr [#243])
- deps: update rust crate rustls to v0.23.46 [security](pr [#244])
- deps: update rust crate rustls to 0.23.46(pr [#246])
- deps: update dependency toolkit to v8.0.3(pr [#245])
- add binstall signing scaffold to kdeets(pr [#247])

## [0.1.32] - 2026-07-24

### Fixed

- deps: bump crossbeam-epoch to 0.9.20 (RUSTSEC-2026-0204)(pr [#215])
- deps: update dependency toolkit to v6.6.2(pr [#222])
- deps: lock file maintenance(pr [#216])
- deps: update rust crate clap to 4.6.4(pr [#217])
- deps: update rust crate rustls to 0.23.42(pr [#218])
- deps: update rust crate thiserror to 2.0.19(pr [#219])
- deps: update rust crate trycmd to 1.2.1(pr [#220])
- deps: update rust crate webpki-roots to 1.0.9(pr [#221])

## [0.1.31] - 2026-06-29

### Changed

- refactor-use toolkit/code_coverage (nextest)(pr [#208])

### Fixed

- docs: correct crates badge URLs in README(pr [#195])
- deps: update dependency toolkit to v6.2.0(pr [#202])
- deps: update rust crate clap to 4.6.1(pr [#196])
- exclude test-reg from workspace(pr [#203])
- deps: update rust crate holochain_serialized_bytes_derive to 0.0.57(pr [#197])
- deps: update rust crate rustls to 0.23.39(pr [#198])
- deps: update rust crate semver to 1.0.28(pr [#199])
- deps: update rust crate tame-index to 0.26.2(pr [#200])
- deps: update rust crate webpki-roots to 1.0.7(pr [#201])
- deps: update rust crate reqwest to 0.13.4(pr [#204])
- deps: update rust crate rustls to 0.23.40(pr [#205])
- deps: update rust crate tame-index to 0.26.3(pr [#206])
- deps: update rust crate forestry to 1.11.0(pr [#207])
- deps: update rust crate log to 0.4.32(pr [#209])
- deps: update dependency toolkit to v6.5.0(pr [#213])
- deps: update rust crate log to 0.4.33(pr [#210])
- deps: update rust crate rustls to 0.23.41(pr [#211])
- deps: update rust crate webpki-roots to 1.0.8(pr [#212])
- deps: update rust crate env_logger to 0.11.11(pr [#214])

## [0.1.30] - 2026-03-28

### Added

- expose version_exists and list_versions as public library API(pr [#184])

### Changed

- chore-migrate CI to circleci-toolkit 6.0.0(pr [#193])

### Fixed

- add package param and quote shell check in code_coverage(pr [#185])
- deps: update rust crate env_logger to 0.11.10(pr [#187])
- deps: update rust crate tame-index to 0.26.1(pr [#188])
- deps: update rust crate clap to 4.6.0(pr [#189])
- deps: update rust crate tempfile to 3.27.0(pr [#190])
- deps: update rust crate trycmd to 1.2.0(pr [#191])
- remove jq from tools verification(pr [#194])

### Security

- Dependencies: bump rustls-webpki from 0.103.9 to 0.103.10 in the cargo group across 1 directory(pr [#186])

## [0.1.29] - 2026-03-04

### Changed

- chore-modernise CI to 3-file pipeline model(pr [#177])
- chore-update toolkit to 4.7.1(pr [#180])
- docs-split PRLOG unreleased into v0.1.28 and unreleased(pr [#183])

### Fixed

- deps: update rust crate clap to 4.5.60(pr [#171])
- deps: update rust crate env_logger to 0.11.9(pr [#172])
- align CI with nextsv reference pattern(pr [#178])
- deps: update rust crate simple_logger to 5.2.0(pr [#174])
- deps: update rust crate tempfile to 3.26.0(pr [#175])
- deps: update rust crate trycmd to v1(pr [#176])
- deps: update rust crate rustls to 0.23.37(pr [#179])
- deps: update rust crate trycmd to 1.0.1(pr [#181])
- deps: update rust crate smol_str to 0.3.6(pr [#182])

## [0.1.28] - 2026-02-13

### Added

- add security improvements to CI(pr [#168])

### Changed

- chore-add standard config files(pr [#159])
- refactor-convert to workspace structure(pr [#160])
- Add-bare-version-output-option(pr [#169])

### Fixed

- deps: update dependency toolkit to v3(pr [#156])
- deps: update rust crate log to 0.4.29(pr [#152])
- deps: update rust crate forestry to 1.10.1(pr [#154])
- deps: update rust crate tempfile to 3.24.0(pr [#155])
- deps: update dependency toolkit to v4(pr [#158])
- deps: update rust crate clap to 4.5.54(pr [#161])
- deps: update rust crate smol_str to 0.3.5(pr [#162])
- deps: update rust crate thiserror to 2.0.18(pr [#163])
- deps: update dependency toolkit to v4.2.1(pr [#164])
- deps: update rust crate tame-index to 0.26.0(pr [#165])

### Security

- Dependencies: bump bytes from 1.11.0 to 1.11.1 in the cargo group across 1 directory(pr [#166])
- Dependencies: bump time from 0.3.44 to 0.3.47 in the cargo group across 1 directory(pr [#167])

## [0.1.27] - 2025-11-28

### Fixed

- deps: update rust crate clap to 4.5.53(pr [#148])
- deps: update rust crate trycmd to 0.15.11(pr [#149])
- deps: update dependency toolkit to v2.16.0(pr [#150])
- deps: update rust crate tame-index to 0.25.0(pr [#151])

## [0.1.26] - 2025-10-28

### Fixed

- deps: update dependency toolkit to v2.13.5(pr [#142])
- deps: update rust crate clap to 4.5.50(pr [#143])
- deps: update rust crate smol_str to 0.3.4(pr [#144])
- deps: update rust crate thiserror to 2.0.17(pr [#145])
- deps: update rust crate simple_logger to 5.1.0(pr [#146])
- deps: update rust crate tame-index to 0.24.1(pr [#147])

## [0.1.25] - 2025-09-28

### Added

- add release-hook.sh script for automated changelog generation(pr [#137])

### Changed

- chore-update release.toml to reference PRLOG.md instead of CHANGELOG.md(pr [#136])

### Fixed

- deps: update rust crate clap to 4.5.48(pr [#138])
- deps: update rust crate log to 0.4.28(pr [#139])
- deps: update rust crate semver to 1.0.27(pr [#140])
- deps: update rust crate tempfile to 3.23.0(pr [#141])

## [0.1.24] - 2025-08-28

### Fixed

- deps: update rust crate clap to 4.5.45(pr [#128])
- deps: update rust crate clap-verbosity-flag to 3.0.4(pr [#129])
- deps: update rust crate thiserror to 2.0.16(pr [#130])
- deps: update rust crate trycmd to 0.15.10(pr [#131])
- deps: update dependency toolkit to v2.12.1(pr [#132])
- deps: update rust crate rstest to 0.26.1(pr [#133])
- deps: update rust crate tempfile to 3.21.0(pr [#135])
- deps: update rust crate tame-index to 0.23.0(pr [#134])

## [0.1.23] - 2025-07-28

### Changed

- 🔧 chore(vscode)-update settings for SonarLint(pr [#126])
- 🔧 chore(config)-simplify renovate configuration(pr [#127])

## [0.1.22] - 2025-06-28

### Security

- Dependencies: update rust crate clap to 4.5.40(pr [#120])
- Dependencies: update rust crate clap-verbosity-flag to 3.0.3(pr [#121])
- Dependencies: update rust crate holochain_serialized_bytes_derive to 0.0.56(pr [#122])
- Dependencies: update dependency toolkit to v2.11.0(pr [#123])
- Dependencies: update rust crate tame-index to 0.22.0(pr [#124])
- Dependencies: update rust crate tempfile to 3.20.0(pr [#125])

## [0.1.21] - 2025-05-28

### Changed

- 🔧 chore(config)-update renovate schedule configuration(pr [#119])

## [0.1.20] - 2025-05-03

### Security

- Dependencies: update dependency toolkit to v2.10.7(pr [#118])

## [0.1.19] - 2025-04-26

### Security

- Dependencies: update rust crate clap to 4.5.37(pr [#117])

## [0.1.18] - 2025-04-22

### Changed

- 👷 ci(circleci)-update circleci-toolkit orb version(pr [#116])

### Security

- Dependencies: update dependency toolkit to v2.8.1(pr [#115])

## [0.1.17] - 2025-04-12

### Security

- Dependencies: update rust crate clap to 4.5.36(pr [#111])

## [0.1.16] - 2025-04-05

### Security

- Dependencies: update rust crate env_logger to 0.11.8(pr [#112])

## [0.1.15] - 2025-03-29

### Security

- Dependencies: update rust crate clap to 4.5.34(pr [#109])
- Dependencies: update rust crate log to 0.4.27(pr [#110])

## [0.1.14] - 2025-03-22

### Security

- Dependencies: update dependency toolkit to v2.5.1(pr [#108])
- Dependencies: update rust crate tempfile to 3.19.1(pr [#107])

## [0.1.13] - 2025-03-15

### Security

- Dependencies: update rust crate env_logger to 0.11.7(pr [#105])
- Dependencies: update rust crate clap to 4.5.32(pr [#104])
- Dependencies: update rust crate tempfile to 3.19.0(pr [#106])

## [0.1.12] - 2025-03-08

### Security

- Dependencies: update rust crate semver to 1.0.26(pr [#99])
- Dependencies: update rust crate thiserror to 2.0.12(pr [#100])
- Dependencies: update dependency toolkit to v2.1.0(pr [#101])
- Dependencies: update rust crate rstest to 0.25.0(pr [#102])
- Dependencies: update rust crate tempfile to 3.18.0(pr [#103])

## [0.1.11] - 2025-03-01

### Security

- Dependencies: update dependency toolkit to v2.0.13(pr [#96])
- Dependencies: update rust crate clap to 4.5.31(pr [#97])
- Dependencies: update rust crate tame-index to 0.18.1(pr [#98])

## [0.1.10] - 2025-02-22

### Security

- Dependencies: update rust crate clap to 4.5.30(pr [#92])
- Dependencies: update rust crate tame-index to 0.18.0(pr [#93])
- Dependencies: update rust crate log to 0.4.26(pr [#94])
- Dependencies: update rust crate tempfile to 3.17.1(pr [#95])

## [0.1.9] - 2025-02-15

### Security

- Dependencies: update rust crate trycmd to 0.15.9(pr [#91])
- Dependencies: update rust crate clap to 4.5.29(pr [#90])

## [0.1.8] - 2025-02-08

### Security

- Dependencies: update rust crate clap to 4.5.28(pr [#89])

## [0.1.7] - 2025-02-01

### Security

- Dependencies: update rust crate tempfile to 3.16.0(pr [#88])

## [0.1.6] - 2025-01-25

### Changed

- chore(config)-migrate renovate config(pr [#86])

### Security

- Dependencies: update rust crate clap to 4.5.27(pr [#84])
- Dependencies: update rust crate semver to 1.0.25(pr [#85])
- Dependencies: update rust crate tame-index to 0.17.0(pr [#87])

## [0.1.5] - 2025-01-20

### Changed

- 🔧 chore(circleci): modify CircleCI configuration(pr [#75])
- 👷 ci(circleci): update circleci toolkit orb version(pr [#76])
- 👷 ci(circleci): update release workflow dependencies(pr [#77])
- ci(circleci)-update circleci-toolkit orb version(pr [#78])
- ci(circleci)-update release workflow with workspace and versioning(pr [#79])
- ci(circleci)-update CircleCI toolkit orb version(pr [#81])
- ci(circleci)-persist semver in bash environment(pr [#82])
- 🔧 chore(ci): update circleci toolkit orb version(pr [#83])

### Fixed

- ci: reformat indentation in CircleCI config(pr [#80])

### Security

- Dependencies: update rust crate clap to 4.5.26(pr [#69])
- Dependencies: update rust crate thiserror to 2.0.10(pr [#70])
- Dependencies: update rust crate forestry to 1.9.3(pr [#71])
- Dependencies: update dependency toolkit to v2(pr [#72])
- Dependencies: update rust crate log to 0.4.25(pr [#73])
- Dependencies: update rust crate thiserror to 2.0.11(pr [#74])

## [0.1.4] - 2025-01-04

### Security

- Dependencies: update rust crate forestry to 1.7.0(pr [#66])
- Dependencies: update rust crate rstest to 0.24.0(pr [#67])
- Dependencies: update rust crate tempfile to 3.15.0(pr [#68])

## [0.1.3] - 2024-12-28

### Changed

- chore-add release configuration file with pre-release settings(pr [#65])

## [0.1.2] - 2024-12-28

### Security

- Dependencies: update rust crate thiserror to 2.0.8(pr [#61])
- Dependencies: update rust crate thiserror to 2.0.9(pr [#63])
- Dependencies: update rust crate env_logger to 0.11.6(pr [#62])
- Dependencies: update dependency toolkit to v1.23.0(pr [#64])

## [0.1.1] - 2024-12-22

### Added

- add host rules for CircleCI in renovate configuration(pr [#4])
- add command-line interface with logging and verbosity options(pr [#5])
- add subcommand support for querying crate information(pr [#7])
- add colorful crate for enhanced console output(pr [#8])
- add key flag for listing key values and colorize output(pr [#9])
- add error handling with thiserror and create new library module(pr [#16])
- add RustVersions command to query maximum Rust version for a crate(pr [#30])
- add Setup struct with command-line parsing and crate setup functionality(pr [#33])
- add location option for local registry path and re-enable tests(pr [#41])
- add no_colour option to disable colored output(pr [#44])

### Changed

- Prepare for first release(pr [#11])
- refactor(cli)-rename Krate to Crate_ for consistency with command name(pr [#13])
- docs-update README to remove outdated --krate flag reference(pr [#14])
- refactor-extract crate version handling logic into separate module(pr [#15])
- refactor(crate_versions)-change run function to return formatted string instead of printing directly(pr [#17])
- Output-string-from-crate-versions-run(pr [#19])
- ci(circleci)-add sonarcloud integration and security audit job(pr [#21])
- chore(circleci)-update toolkit orb to version 1.17.0 and add code coverage step(pr [#25])
- chore-update CircleCI toolkit orb to version 1.18.0(pr [#26])
- test(cli)-add CLI tests using trycmd for command cases(pr [#28])
- ci-add release-flag parameter to CircleCI config(pr [#35])
- ci-update CircleCI config to include pcu_push parameter(pr [#36])
- ci(circleci)-add make_release job with configurable parameters for release automation(pr [#37])
- ci(circleci)-add pcu_update_changelog flag to workflows configuration(pr [#38])
- ci-remove deprecated parameters from CircleCI config(pr [#39])
- test(setup)-add test for default directory creation in setup run(pr [#42])
- docs-update README with Rust versions for dependencies and usage instructions(pr [#43])
- Nextest-test(pr [#48])

### Security

- Dependencies: update dependency toolkit to v1.15.0(pr [#6])
- Dependencies: update rust crate thiserror to 1.0.67(pr [#18])
- Dependencies: update rust crate thiserror to 1.0.68(pr [#20])
- Dependencies: update rust crate thiserror to v2(pr [#22])
- Dependencies: update dependency toolkit to v1.16.0(pr [#23])
- Dependencies: update dependency toolkit to v1.19.0(pr [#29])
- Dependencies: update rust crate thiserror to 2.0.3(pr [#31])
- Dependencies: update rust crate clap to 4.5.21(pr [#40])
- Dependencies: update rust crate clap-verbosity-flag to 2.2.3(pr [#45])
- Dependencies: update rust crate clap-verbosity-flag to v3(pr [#46])
- Dependencies: bump rustls from 0.23.16 to 0.23.18 in the cargo group across 1 directory(pr [#47])
- Dependencies: update rust crate forestry to 1.6.0(pr [#51])
- Dependencies: update rust crate clap-verbosity-flag to 3.0.1(pr [#50])
- Dependencies: update rust crate tame-index to 0.16.0(pr [#52])
- Dependencies: update rust crate forestry to 1.6.1(pr [#54])
- Dependencies: update rust crate clap to 4.5.23(pr [#53])
- Dependencies: update rust crate thiserror to 2.0.4(pr [#55])
- Dependencies: update rust crate semver to 1.0.24(pr [#57])
- Dependencies: update rust crate forestry to 1.6.2(pr [#56])
- Dependencies: update rust crate thiserror to 2.0.6(pr [#58])
- Dependencies: update dependency toolkit to v1.20.2(pr [#59])
- Dependencies: update rust crate clap-verbosity-flag to 3.0.2(pr [#60])

## [0.1.0] - 2024-10-27

### Changed

- Configure Renovate(pr [#1])
- chore-add sonar-project properties file for SonarQube integration(pr [#2])

[#2]: https://github.com/jerus-org/kdeets/pull/2
[#1]: https://github.com/jerus-org/kdeets/pull/1
[#4]: https://github.com/jerus-org/kdeets/pull/4
[#5]: https://github.com/jerus-org/kdeets/pull/5
[#6]: https://github.com/jerus-org/kdeets/pull/6
[#7]: https://github.com/jerus-org/kdeets/pull/7
[#8]: https://github.com/jerus-org/kdeets/pull/8
[#9]: https://github.com/jerus-org/kdeets/pull/9
[#11]: https://github.com/jerus-org/kdeets/pull/11
[#13]: https://github.com/jerus-org/kdeets/pull/13
[#14]: https://github.com/jerus-org/kdeets/pull/14
[#15]: https://github.com/jerus-org/kdeets/pull/15
[#16]: https://github.com/jerus-org/kdeets/pull/16
[#17]: https://github.com/jerus-org/kdeets/pull/17
[#19]: https://github.com/jerus-org/kdeets/pull/19
[#18]: https://github.com/jerus-org/kdeets/pull/18
[#20]: https://github.com/jerus-org/kdeets/pull/20
[#21]: https://github.com/jerus-org/kdeets/pull/21
[#22]: https://github.com/jerus-org/kdeets/pull/22
[#23]: https://github.com/jerus-org/kdeets/pull/23
[#25]: https://github.com/jerus-org/kdeets/pull/25
[#26]: https://github.com/jerus-org/kdeets/pull/26
[#28]: https://github.com/jerus-org/kdeets/pull/28
[#29]: https://github.com/jerus-org/kdeets/pull/29
[#30]: https://github.com/jerus-org/kdeets/pull/30
[#31]: https://github.com/jerus-org/kdeets/pull/31
[#33]: https://github.com/jerus-org/kdeets/pull/33
[#40]: https://github.com/jerus-org/kdeets/pull/40
[#41]: https://github.com/jerus-org/kdeets/pull/41
[#42]: https://github.com/jerus-org/kdeets/pull/42
[#43]: https://github.com/jerus-org/kdeets/pull/43
[#44]: https://github.com/jerus-org/kdeets/pull/44
[#45]: https://github.com/jerus-org/kdeets/pull/45
[#46]: https://github.com/jerus-org/kdeets/pull/46
[#47]: https://github.com/jerus-org/kdeets/pull/47
[#48]: https://github.com/jerus-org/kdeets/pull/48
[#51]: https://github.com/jerus-org/kdeets/pull/51
[#50]: https://github.com/jerus-org/kdeets/pull/50
[#52]: https://github.com/jerus-org/kdeets/pull/52
[#54]: https://github.com/jerus-org/kdeets/pull/54
[#53]: https://github.com/jerus-org/kdeets/pull/53
[#55]: https://github.com/jerus-org/kdeets/pull/55
[#57]: https://github.com/jerus-org/kdeets/pull/57
[#56]: https://github.com/jerus-org/kdeets/pull/56
[#58]: https://github.com/jerus-org/kdeets/pull/58
[#59]: https://github.com/jerus-org/kdeets/pull/59
[#61]: https://github.com/jerus-org/kdeets/pull/61
[#60]: https://github.com/jerus-org/kdeets/pull/60
[#63]: https://github.com/jerus-org/kdeets/pull/63
[#62]: https://github.com/jerus-org/kdeets/pull/62
[#64]: https://github.com/jerus-org/kdeets/pull/64
[#65]: https://github.com/jerus-org/kdeets/pull/65
[#66]: https://github.com/jerus-org/kdeets/pull/66
[#67]: https://github.com/jerus-org/kdeets/pull/67
[#68]: https://github.com/jerus-org/kdeets/pull/68
[#69]: https://github.com/jerus-org/kdeets/pull/69
[#70]: https://github.com/jerus-org/kdeets/pull/70
[#71]: https://github.com/jerus-org/kdeets/pull/71
[#72]: https://github.com/jerus-org/kdeets/pull/72
[#73]: https://github.com/jerus-org/kdeets/pull/73
[#74]: https://github.com/jerus-org/kdeets/pull/74
[#75]: https://github.com/jerus-org/kdeets/pull/75
[#76]: https://github.com/jerus-org/kdeets/pull/76
[#77]: https://github.com/jerus-org/kdeets/pull/77
[#78]: https://github.com/jerus-org/kdeets/pull/78
[#79]: https://github.com/jerus-org/kdeets/pull/79
[#80]: https://github.com/jerus-org/kdeets/pull/80
[#81]: https://github.com/jerus-org/kdeets/pull/81
[#82]: https://github.com/jerus-org/kdeets/pull/82
[#83]: https://github.com/jerus-org/kdeets/pull/83
[#86]: https://github.com/jerus-org/kdeets/pull/86
[#84]: https://github.com/jerus-org/kdeets/pull/84
[#85]: https://github.com/jerus-org/kdeets/pull/85
[#87]: https://github.com/jerus-org/kdeets/pull/87
[#88]: https://github.com/jerus-org/kdeets/pull/88
[#89]: https://github.com/jerus-org/kdeets/pull/89
[#91]: https://github.com/jerus-org/kdeets/pull/91
[#90]: https://github.com/jerus-org/kdeets/pull/90
[#92]: https://github.com/jerus-org/kdeets/pull/92
[#93]: https://github.com/jerus-org/kdeets/pull/93
[#94]: https://github.com/jerus-org/kdeets/pull/94
[#95]: https://github.com/jerus-org/kdeets/pull/95
[#96]: https://github.com/jerus-org/kdeets/pull/96
[#97]: https://github.com/jerus-org/kdeets/pull/97
[#98]: https://github.com/jerus-org/kdeets/pull/98
[#99]: https://github.com/jerus-org/kdeets/pull/99
[#100]: https://github.com/jerus-org/kdeets/pull/100
[#101]: https://github.com/jerus-org/kdeets/pull/101
[#102]: https://github.com/jerus-org/kdeets/pull/102
[#103]: https://github.com/jerus-org/kdeets/pull/103
[#105]: https://github.com/jerus-org/kdeets/pull/105
[#104]: https://github.com/jerus-org/kdeets/pull/104
[#106]: https://github.com/jerus-org/kdeets/pull/106
[#108]: https://github.com/jerus-org/kdeets/pull/108
[#107]: https://github.com/jerus-org/kdeets/pull/107
[#109]: https://github.com/jerus-org/kdeets/pull/109
[#110]: https://github.com/jerus-org/kdeets/pull/110
[#112]: https://github.com/jerus-org/kdeets/pull/112
[#111]: https://github.com/jerus-org/kdeets/pull/111
[#115]: https://github.com/jerus-org/kdeets/pull/115
[#116]: https://github.com/jerus-org/kdeets/pull/116
[#117]: https://github.com/jerus-org/kdeets/pull/117
[#118]: https://github.com/jerus-org/kdeets/pull/118
[#119]: https://github.com/jerus-org/kdeets/pull/119
[#120]: https://github.com/jerus-org/kdeets/pull/120
[#121]: https://github.com/jerus-org/kdeets/pull/121
[#122]: https://github.com/jerus-org/kdeets/pull/122
[#123]: https://github.com/jerus-org/kdeets/pull/123
[#124]: https://github.com/jerus-org/kdeets/pull/124
[#125]: https://github.com/jerus-org/kdeets/pull/125
[#126]: https://github.com/jerus-org/kdeets/pull/126
[#127]: https://github.com/jerus-org/kdeets/pull/127
[#128]: https://github.com/jerus-org/kdeets/pull/128
[#129]: https://github.com/jerus-org/kdeets/pull/129
[#130]: https://github.com/jerus-org/kdeets/pull/130
[#131]: https://github.com/jerus-org/kdeets/pull/131
[#132]: https://github.com/jerus-org/kdeets/pull/132
[#133]: https://github.com/jerus-org/kdeets/pull/133
[#135]: https://github.com/jerus-org/kdeets/pull/135
[#134]: https://github.com/jerus-org/kdeets/pull/134
[#136]: https://github.com/jerus-org/kdeets/pull/136
[#137]: https://github.com/jerus-org/kdeets/pull/137
[#138]: https://github.com/jerus-org/kdeets/pull/138
[#139]: https://github.com/jerus-org/kdeets/pull/139
[#140]: https://github.com/jerus-org/kdeets/pull/140
[#141]: https://github.com/jerus-org/kdeets/pull/141
[#142]: https://github.com/jerus-org/kdeets/pull/142
[#143]: https://github.com/jerus-org/kdeets/pull/143
[#144]: https://github.com/jerus-org/kdeets/pull/144
[#145]: https://github.com/jerus-org/kdeets/pull/145
[#146]: https://github.com/jerus-org/kdeets/pull/146
[#147]: https://github.com/jerus-org/kdeets/pull/147
[#148]: https://github.com/jerus-org/kdeets/pull/148
[#149]: https://github.com/jerus-org/kdeets/pull/149
[#150]: https://github.com/jerus-org/kdeets/pull/150
[#151]: https://github.com/jerus-org/kdeets/pull/151
[#156]: https://github.com/jerus-org/kdeets/pull/156
[#152]: https://github.com/jerus-org/kdeets/pull/152
[#154]: https://github.com/jerus-org/kdeets/pull/154
[#155]: https://github.com/jerus-org/kdeets/pull/155
[#158]: https://github.com/jerus-org/kdeets/pull/158
[#159]: https://github.com/jerus-org/kdeets/pull/159
[#160]: https://github.com/jerus-org/kdeets/pull/160
[#161]: https://github.com/jerus-org/kdeets/pull/161
[#162]: https://github.com/jerus-org/kdeets/pull/162
[#163]: https://github.com/jerus-org/kdeets/pull/163
[#164]: https://github.com/jerus-org/kdeets/pull/164
[#166]: https://github.com/jerus-org/kdeets/pull/166
[#167]: https://github.com/jerus-org/kdeets/pull/167
[#168]: https://github.com/jerus-org/kdeets/pull/168
[#165]: https://github.com/jerus-org/kdeets/pull/165
[#169]: https://github.com/jerus-org/kdeets/pull/169
[#171]: https://github.com/jerus-org/kdeets/pull/171
[#172]: https://github.com/jerus-org/kdeets/pull/172
[#177]: https://github.com/jerus-org/kdeets/pull/177
[#178]: https://github.com/jerus-org/kdeets/pull/178
[#174]: https://github.com/jerus-org/kdeets/pull/174
[#180]: https://github.com/jerus-org/kdeets/pull/180
[#175]: https://github.com/jerus-org/kdeets/pull/175
[#176]: https://github.com/jerus-org/kdeets/pull/176
[#179]: https://github.com/jerus-org/kdeets/pull/179
[#181]: https://github.com/jerus-org/kdeets/pull/181
[#182]: https://github.com/jerus-org/kdeets/pull/182
[#183]: https://github.com/jerus-org/kdeets/pull/183
[#185]: https://github.com/jerus-org/kdeets/pull/185
[#184]: https://github.com/jerus-org/kdeets/pull/184
[#186]: https://github.com/jerus-org/kdeets/pull/186
[#193]: https://github.com/jerus-org/kdeets/pull/193
[#187]: https://github.com/jerus-org/kdeets/pull/187
[#188]: https://github.com/jerus-org/kdeets/pull/188
[#189]: https://github.com/jerus-org/kdeets/pull/189
[#190]: https://github.com/jerus-org/kdeets/pull/190
[#191]: https://github.com/jerus-org/kdeets/pull/191
[#194]: https://github.com/jerus-org/kdeets/pull/194
[#195]: https://github.com/jerus-org/kdeets/pull/195
[#202]: https://github.com/jerus-org/kdeets/pull/202
[#196]: https://github.com/jerus-org/kdeets/pull/196
[#203]: https://github.com/jerus-org/kdeets/pull/203
[#197]: https://github.com/jerus-org/kdeets/pull/197
[#198]: https://github.com/jerus-org/kdeets/pull/198
[#199]: https://github.com/jerus-org/kdeets/pull/199
[#200]: https://github.com/jerus-org/kdeets/pull/200
[#201]: https://github.com/jerus-org/kdeets/pull/201
[#204]: https://github.com/jerus-org/kdeets/pull/204
[#205]: https://github.com/jerus-org/kdeets/pull/205
[#206]: https://github.com/jerus-org/kdeets/pull/206
[#207]: https://github.com/jerus-org/kdeets/pull/207
[#208]: https://github.com/jerus-org/kdeets/pull/208
[#209]: https://github.com/jerus-org/kdeets/pull/209
[#213]: https://github.com/jerus-org/kdeets/pull/213
[#210]: https://github.com/jerus-org/kdeets/pull/210
[#211]: https://github.com/jerus-org/kdeets/pull/211
[#212]: https://github.com/jerus-org/kdeets/pull/212
[#214]: https://github.com/jerus-org/kdeets/pull/214
[#215]: https://github.com/jerus-org/kdeets/pull/215
[#222]: https://github.com/jerus-org/kdeets/pull/222
[#216]: https://github.com/jerus-org/kdeets/pull/216
[#217]: https://github.com/jerus-org/kdeets/pull/217
[#218]: https://github.com/jerus-org/kdeets/pull/218
[#219]: https://github.com/jerus-org/kdeets/pull/219
[#220]: https://github.com/jerus-org/kdeets/pull/220
[#221]: https://github.com/jerus-org/kdeets/pull/221
[#223]: https://github.com/jerus-org/kdeets/pull/223
[#229]: https://github.com/jerus-org/kdeets/pull/229
[#224]: https://github.com/jerus-org/kdeets/pull/224
[#225]: https://github.com/jerus-org/kdeets/pull/225
[#226]: https://github.com/jerus-org/kdeets/pull/226
[#227]: https://github.com/jerus-org/kdeets/pull/227
[#228]: https://github.com/jerus-org/kdeets/pull/228
[#230]: https://github.com/jerus-org/kdeets/pull/230
[#231]: https://github.com/jerus-org/kdeets/pull/231
[#232]: https://github.com/jerus-org/kdeets/pull/232
[#233]: https://github.com/jerus-org/kdeets/pull/233
[#241]: https://github.com/jerus-org/kdeets/pull/241
[#234]: https://github.com/jerus-org/kdeets/pull/234
[#235]: https://github.com/jerus-org/kdeets/pull/235
[#236]: https://github.com/jerus-org/kdeets/pull/236
[#237]: https://github.com/jerus-org/kdeets/pull/237
[#238]: https://github.com/jerus-org/kdeets/pull/238
[#240]: https://github.com/jerus-org/kdeets/pull/240
[#242]: https://github.com/jerus-org/kdeets/pull/242
[#243]: https://github.com/jerus-org/kdeets/pull/243
[#244]: https://github.com/jerus-org/kdeets/pull/244
[#246]: https://github.com/jerus-org/kdeets/pull/246
[#245]: https://github.com/jerus-org/kdeets/pull/245
[#247]: https://github.com/jerus-org/kdeets/pull/247
[#250]: https://github.com/jerus-org/kdeets/pull/250
[#254]: https://github.com/jerus-org/kdeets/pull/254
[#249]: https://github.com/jerus-org/kdeets/pull/249
[#251]: https://github.com/jerus-org/kdeets/pull/251
[#252]: https://github.com/jerus-org/kdeets/pull/252
[#253]: https://github.com/jerus-org/kdeets/pull/253
[#255]: https://github.com/jerus-org/kdeets/pull/255
[#256]: https://github.com/jerus-org/kdeets/pull/256
[#257]: https://github.com/jerus-org/kdeets/pull/257
[#258]: https://github.com/jerus-org/kdeets/pull/258
[#259]: https://github.com/jerus-org/kdeets/pull/259
[#266]: https://github.com/jerus-org/kdeets/pull/266
[#267]: https://github.com/jerus-org/kdeets/pull/267
[#260]: https://github.com/jerus-org/kdeets/pull/260
[#261]: https://github.com/jerus-org/kdeets/pull/261
[#268]: https://github.com/jerus-org/kdeets/pull/268
[#262]: https://github.com/jerus-org/kdeets/pull/262
[#270]: https://github.com/jerus-org/kdeets/pull/270
[#263]: https://github.com/jerus-org/kdeets/pull/263
[#265]: https://github.com/jerus-org/kdeets/pull/265
[#269]: https://github.com/jerus-org/kdeets/pull/269
[#271]: https://github.com/jerus-org/kdeets/pull/271
[#272]: https://github.com/jerus-org/kdeets/pull/272
[#273]: https://github.com/jerus-org/kdeets/pull/273
[#274]: https://github.com/jerus-org/kdeets/pull/274
[#275]: https://github.com/jerus-org/kdeets/pull/275
[#276]: https://github.com/jerus-org/kdeets/pull/276
[#277]: https://github.com/jerus-org/kdeets/pull/277
[#278]: https://github.com/jerus-org/kdeets/pull/278
[#279]: https://github.com/jerus-org/kdeets/pull/279
[#283]: https://github.com/jerus-org/kdeets/pull/283
[#280]: https://github.com/jerus-org/kdeets/pull/280
[#281]: https://github.com/jerus-org/kdeets/pull/281
[#282]: https://github.com/jerus-org/kdeets/pull/282
[Unreleased]: https://github.com/jerus-org/kdeets/compare/v0.1.34...HEAD
[0.1.34]: https://github.com/jerus-org/kdeets/compare/v0.1.33...v0.1.34
[0.1.33]: https://github.com/jerus-org/kdeets/compare/v0.1.32...v0.1.33
[0.1.32]: https://github.com/jerus-org/kdeets/compare/v0.1.31...v0.1.32
[0.1.31]: https://github.com/jerus-org/kdeets/compare/v0.1.30...v0.1.31
[0.1.30]: https://github.com/jerus-org/kdeets/compare/v0.1.29...v0.1.30
[0.1.29]: https://github.com/jerus-org/kdeets/compare/v0.1.28...v0.1.29
[0.1.28]: https://github.com/jerus-org/kdeets/compare/v0.1.27...v0.1.28
[0.1.27]: https://github.com/jerus-org/kdeets/compare/v0.1.26...v0.1.27
[0.1.26]: https://github.com/jerus-org/kdeets/compare/v0.1.25...v0.1.26
[0.1.25]: https://github.com/jerus-org/kdeets/compare/v0.1.24...v0.1.25
[0.1.24]: https://github.com/jerus-org/kdeets/compare/v0.1.23...v0.1.24
[0.1.23]: https://github.com/jerus-org/kdeets/compare/v0.1.22...v0.1.23
[0.1.22]: https://github.com/jerus-org/kdeets/compare/v0.1.21...v0.1.22
[0.1.21]: https://github.com/jerus-org/kdeets/compare/v0.1.20...v0.1.21
[0.1.20]: https://github.com/jerus-org/kdeets/compare/v0.1.19...v0.1.20
[0.1.19]: https://github.com/jerus-org/kdeets/compare/v0.1.18...v0.1.19
[0.1.18]: https://github.com/jerus-org/kdeets/compare/v0.1.17...v0.1.18
[0.1.17]: https://github.com/jerus-org/kdeets/compare/v0.1.16...v0.1.17
[0.1.16]: https://github.com/jerus-org/kdeets/compare/v0.1.15...v0.1.16
[0.1.15]: https://github.com/jerus-org/kdeets/compare/v0.1.14...v0.1.15
[0.1.14]: https://github.com/jerus-org/kdeets/compare/v0.1.13...v0.1.14
[0.1.13]: https://github.com/jerus-org/kdeets/compare/v0.1.12...v0.1.13
[0.1.12]: https://github.com/jerus-org/kdeets/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/jerus-org/kdeets/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/jerus-org/kdeets/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/jerus-org/kdeets/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/jerus-org/kdeets/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/jerus-org/kdeets/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/jerus-org/kdeets/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/jerus-org/kdeets/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/jerus-org/kdeets/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/jerus-org/kdeets/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/jerus-org/kdeets/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/jerus-org/kdeets/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jerus-org/kdeets/releases/tag/v0.1.0
