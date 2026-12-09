# Changelog

All notable changes to this project will be documented in this file.
Each new release typically also includes the latest modulesync defaults.
These should not affect the functionality of the module.

## [v1.9.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.9.0) (2026-12-09)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.8.0...v1.9.0)

**Implemented enhancements:**

- Allow latest to upgrade openvox-agent [\#76](https://github.com/voxpupuli/puppet-openvox_bootstrap/issues/76)
- Bump the gha bolt action to install openbolt 9 [\#83](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/83) ([jpartlow](https://github.com/jpartlow))

**Merged pull requests:**

- Bump 'latest' version used by install\_windows [\#84](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/84) ([davids-uta-edu](https://github.com/davids-uta-edu))
- Upgrade openvox-agent when version=latest [\#82](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/82) ([jpartlow](https://github.com/jpartlow))

## [v1.8.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.8.0) (2026-11-05)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.7.0...v1.8.0)

**Implemented enhancements:**

- Allow the install task to skip the release package [\#78](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/78) ([silug](https://github.com/silug))

## [v1.7.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.7.0) (2026-10-29)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.6.0...v1.7.0)

**Merged pull requests:**

- Add local\_package\_file to install\_build\_artifact [\#74](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/74) ([nmburgan](https://github.com/nmburgan))

## [v1.6.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.6.0) (2026-10-19)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.5.0...v1.6.0)

**Implemented enhancements:**

- Optionally skip redundant release package install [\#68](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/68) ([jpartlow](https://github.com/jpartlow))
- Update requirements to allow OpenVox 9 [\#66](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/66) ([sebastianrakel](https://github.com/sebastianrakel))

**Merged pull requests:**

- Bump collection defaults to openvox9 [\#69](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/69) ([jpartlow](https://github.com/jpartlow))

## [v1.5.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.5.0) (2026-09-30)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.4.0...v1.5.0)

**Implemented enhancements:**

- Install the redhatfips packages on hosts in FIPS mode [\#63](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/63) ([nmburgan](https://github.com/nmburgan))
- Trivially add support for Springdale Linux RHEL-a-like [\#60](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/60) ([davids-uta-edu](https://github.com/davids-uta-edu))

**Closed issues:**

- Add a class that installs and upgrades openvox-agent from a Puppet run [\#62](https://github.com/voxpupuli/puppet-openvox_bootstrap/issues/62)

**Merged pull requests:**

- Drop eol debian 11 from gha test matrices [\#61](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/61) ([jpartlow](https://github.com/jpartlow))
- \(ci\) Add arm64 vms to the test matrices [\#59](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/59) ([jpartlow](https://github.com/jpartlow))
- Add Ubuntu 26.04 to gha nested\_vms workflow [\#58](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/58) ([jpartlow](https://github.com/jpartlow))

## [v1.4.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.4.0) (2026-04-13)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.3.0...v1.4.0)

**Implemented enhancements:**

- Add GitHub action for windows testing [\#54](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/54) ([jpartlow](https://github.com/jpartlow))
- Allow downgrades using apt when version specified  [\#51](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/51) ([jpartlow](https://github.com/jpartlow))
- Install packages with dnf/apt, not rpm/dpkg [\#50](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/50) ([bastelfreak](https://github.com/bastelfreak))

**Fixed bugs:**

- Windows updates [\#55](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/55) ([jpartlow](https://github.com/jpartlow))

## [v1.3.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.3.0) (2026-01-01)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.2.0...v1.3.0)

**Implemented enhancements:**

- Modify package name generation for SNAPSHOT versions [\#48](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/48) ([nmburgan](https://github.com/nmburgan))

## [v1.2.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.2.0) (2025-11-19)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.1.0...v1.2.0)

**Implemented enhancements:**

- Add Windows support for install and check tasks [\#44](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/44) ([austb](https://github.com/austb))

## [v1.1.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.1.0) (2025-10-26)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v1.0.0...v1.1.0)

**Implemented enhancements:**

- Configure openbox\_bootstrap as a puppet\_library bolt\_plugin [\#33](https://github.com/voxpupuli/puppet-openvox_bootstrap/issues/33)
- Exit install early if nothing to do [\#42](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/42) ([austb](https://github.com/austb))

**Closed issues:**

- Add Feature to manage entries in csr\_attributes.yml [\#26](https://github.com/voxpupuli/puppet-openvox_bootstrap/issues/26)

**Merged pull requests:**

- \(gh-35\) Add a stop\_service parameter to install task [\#36](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/36) ([jpartlow](https://github.com/jpartlow))
- \(gh-33\) Configure openbox\_boostrap as a puppet\_library bolt plugin [\#34](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/34) ([jpartlow](https://github.com/jpartlow))

## [v1.0.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v1.0.0) (2025-08-04)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v0.4.0...v1.0.0)

**Breaking changes:**

- Drop puppet, update openvox minimum version to 8.19 [\#31](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/31) ([TheMeier](https://github.com/TheMeier))

**Merged pull requests:**

- \(maint\) Drop debian-10 from testing matrix [\#28](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/28) ([jpartlow](https://github.com/jpartlow))
- Configure openvox [\#27](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/27) ([jpartlow](https://github.com/jpartlow))

## [v0.4.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v0.4.0) (2025-07-04)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v0.3.3...v0.4.0)

**Merged pull requests:**

- Handle noarch artifacts [\#24](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/24) ([jpartlow](https://github.com/jpartlow))

## [v0.3.3](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v0.3.3) (2025-06-03)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v0.3.2...v0.3.3)

**Fixed bugs:**

- Calling curl --fail-with-body fails on almalinux 8 vm, presumably with a curl pre-dating that parameter [\#20](https://github.com/voxpupuli/puppet-openvox_bootstrap/issues/20)

**Merged pull requests:**

- \(gh-20\) Download with curl --fail instead of --fail-with-body [\#21](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/21) ([jpartlow](https://github.com/jpartlow))

## [v0.3.2](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v0.3.2) (2025-05-29)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v0.3.1...v0.3.2)

**Merged pull requests:**

- CI: Cleanup redundant jobs [\#18](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/18) ([bastelfreak](https://github.com/bastelfreak))
- modulesync 9.7.0 [\#17](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/17) ([bastelfreak](https://github.com/bastelfreak))

## [v0.3.1](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v0.3.1) (2025-05-29)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/0.3.0...v0.3.1)

**Fixed bugs:**

- fix curl error handling [\#13](https://github.com/voxpupuli/puppet-openvox_bootstrap/issues/13)

**Merged pull requests:**

- \(gh-13\) Fail for curl 404 and add specs for common.sh lib [\#14](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/14) ([jpartlow](https://github.com/jpartlow))
- modulesync 9.5.0 [\#12](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/12) ([bastelfreak](https://github.com/bastelfreak))

## [0.3.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/0.3.0) (2025-05-14)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/v0...0.3.0)

## [v0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/v0) (2025-05-14)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/0.2.1...v0)

**Merged pull requests:**

- \(doc\) Add and test for current REFERENCE.md using puppet-strings [\#11](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/11) ([jpartlow](https://github.com/jpartlow))
- \(maint\) Update source urls to voxpupuli.org [\#10](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/10) ([jpartlow](https://github.com/jpartlow))

## [0.2.1](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/0.2.1) (2025-05-08)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/0.2.0...0.2.1)

**Merged pull requests:**

- Fix retry function [\#9](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/9) ([jpartlow](https://github.com/jpartlow))

## [0.2.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/0.2.0) (2025-05-07)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/0.1.0...0.2.0)

**Merged pull requests:**

- \(tasks\) Provide retry logic for  install\_package\_file [\#8](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/8) ([jpartlow](https://github.com/jpartlow))

## [0.1.0](https://github.com/voxpupuli/puppet-openvox_bootstrap/tree/0.1.0) (2025-05-01)

[Full Changelog](https://github.com/voxpupuli/puppet-openvox_bootstrap/compare/dc87b8352087799507e9cf6d91ba5bebd0143bc2...0.1.0)

**Merged pull requests:**

- Handle debian pre release builds [\#7](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/7) ([jpartlow](https://github.com/jpartlow))
- \(tasks,gha\) Fix a case issue that was blocking almalinux installs [\#6](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/6) ([jpartlow](https://github.com/jpartlow))
- \(tasks,gha\) Implement version parameter for install task [\#5](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/5) ([jpartlow](https://github.com/jpartlow))
- Install from build artifacts [\#4](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/4) ([jpartlow](https://github.com/jpartlow))
- \(tasks\) Set defaults for collection and repos in install\_linux.sh [\#3](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/3) ([jpartlow](https://github.com/jpartlow))
- \(gha\) Test install in gha on other os's using containers [\#2](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/2) ([jpartlow](https://github.com/jpartlow))
- GHA  Fix up basic pr test workflow [\#1](https://github.com/voxpupuli/puppet-openvox_bootstrap/pull/1) ([jpartlow](https://github.com/jpartlow))



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
