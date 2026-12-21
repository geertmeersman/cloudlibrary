# Changelog

## [v1.1.3](https://github.com/geertmeersman/cloudlibrary/tree/v1.1.3) (2026-12-21)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v1.1.2...v1.1.3)

**Merged pull requests:**

- fix: add async\_remove\_entry to clean up store when config entry is deleted [\#178](https://github.com/geertmeersman/cloudlibrary/pull/178) ([geertmeersman](https://github.com/geertmeersman))
- fix: set minimum HA version 2026.12.0 in manifest, remove VERSION file [\#176](https://github.com/geertmeersman/cloudlibrary/pull/176) ([geertmeersman](https://github.com/geertmeersman))

## [v1.1.2](https://github.com/geertmeersman/cloudlibrary/tree/v1.1.2) (2026-12-08)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v1.1.1...v1.1.2)

**Merged pull requests:**

- fix: replace deprecated UNDEFINED with Undefined from homeassistant.helpers.typing [\#175](https://github.com/geertmeersman/cloudlibrary/pull/175) ([geertmeersman](https://github.com/geertmeersman))
- ci: combine PR workflows into single pr.yml [\#174](https://github.com/geertmeersman/cloudlibrary/pull/174) ([geertmeersman](https://github.com/geertmeersman))
- chore: remove redundant DISCORD\_WEBHOOK from step-level env [\#173](https://github.com/geertmeersman/cloudlibrary/pull/173) ([geertmeersman](https://github.com/geertmeersman))
- fix: use env var for Discord webhook conditional [\#172](https://github.com/geertmeersman/cloudlibrary/pull/172) ([geertmeersman](https://github.com/geertmeersman))
- chore: remove Discord references from README [\#171](https://github.com/geertmeersman/cloudlibrary/pull/171) ([geertmeersman](https://github.com/geertmeersman))
- chore: skip Discord notification if webhook secret is not set [\#170](https://github.com/geertmeersman/cloudlibrary/pull/170) ([geertmeersman](https://github.com/geertmeersman))
- fix: add maintainer badges and full changelog link to release template [\#169](https://github.com/geertmeersman/cloudlibrary/pull/169) ([geertmeersman](https://github.com/geertmeersman))
- fix: get version from draft release instead of semver-action [\#168](https://github.com/geertmeersman/cloudlibrary/pull/168) ([geertmeersman](https://github.com/geertmeersman))
- fix: let release-drafter determine version via semver-increment, remove semver-action [\#167](https://github.com/geertmeersman/cloudlibrary/pull/167) ([geertmeersman](https://github.com/geertmeersman))
- fix: add Release prefix to release name template [\#166](https://github.com/geertmeersman/cloudlibrary/pull/166) ([geertmeersman](https://github.com/geertmeersman))
- fix: migrate release-drafter to new format, remove deprecated version-resolver [\#165](https://github.com/geertmeersman/cloudlibrary/pull/165) ([geertmeersman](https://github.com/geertmeersman))
- fix: add semver-increment patch to Maintenance and Documentation categories [\#164](https://github.com/geertmeersman/cloudlibrary/pull/164) ([geertmeersman](https://github.com/geertmeersman))
- chore: only trigger release drafter on custom\_components changes [\#162](https://github.com/geertmeersman/cloudlibrary/pull/162) ([geertmeersman](https://github.com/geertmeersman))
- chore: update release drafter template, remove beta release and dev-current workflows [\#161](https://github.com/geertmeersman/cloudlibrary/pull/161) ([geertmeersman](https://github.com/geertmeersman))
- feat: add workflow to auto-label PRs without custom\_components changes as skip-changelog [\#160](https://github.com/geertmeersman/cloudlibrary/pull/160) ([geertmeersman](https://github.com/geertmeersman))
- docs: add downloads \(latest release\) badge to README [\#159](https://github.com/geertmeersman/cloudlibrary/pull/159) ([geertmeersman](https://github.com/geertmeersman))
- chore\(release\): implement fallback version calculation for empty semv… [\#158](https://github.com/geertmeersman/cloudlibrary/pull/158) ([geertmeersman](https://github.com/geertmeersman))

## [v1.1.1](https://github.com/geertmeersman/cloudlibrary/tree/v1.1.1) (2026-10-20)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v1.1.0...v1.1.1)

**Merged pull requests:**

- chore\(release\): handle fallback version for release tagging and notif… [\#157](https://github.com/geertmeersman/cloudlibrary/pull/157) ([geertmeersman](https://github.com/geertmeersman))
- Add local brand assets [\#156](https://github.com/geertmeersman/cloudlibrary/pull/156) ([frenck](https://github.com/frenck))
- chore\(deps\): bump EndBug/add-and-commit from 10 to 11 [\#155](https://github.com/geertmeersman/cloudlibrary/pull/155) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/stale from 10 to 11 [\#154](https://github.com/geertmeersman/cloudlibrary/pull/154) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 6 to 7 [\#153](https://github.com/geertmeersman/cloudlibrary/pull/153) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/dependency-review-action from 4 to 5 [\#152](https://github.com/geertmeersman/cloudlibrary/pull/152) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/github-script from 8 to 9 [\#151](https://github.com/geertmeersman/cloudlibrary/pull/151) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump hugo19941994/delete-draft-releases from 2.0.0 to 3.0.0 [\#150](https://github.com/geertmeersman/cloudlibrary/pull/150) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump EndBug/add-and-commit from 9 to 10 [\#149](https://github.com/geertmeersman/cloudlibrary/pull/149) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump release-drafter/release-drafter from 6 to 7 [\#148](https://github.com/geertmeersman/cloudlibrary/pull/148) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 6 to 7 [\#147](https://github.com/geertmeersman/cloudlibrary/pull/147) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.1.0](https://github.com/geertmeersman/cloudlibrary/tree/v1.1.0) (2025-12-15)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v1.0.1...v1.1.0)

**Merged pull requests:**

- feat: Added a new "Borrowable" sensor showing the count of items available to borrow [\#146](https://github.com/geertmeersman/cloudlibrary/pull/146) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump actions/upload-artifact from 5 to 6 [\#145](https://github.com/geertmeersman/cloudlibrary/pull/145) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.0.1](https://github.com/geertmeersman/cloudlibrary/tree/v1.0.1) (2025-12-14)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v1.0.0...v1.0.1)

**Closed issues:**

- Feature Request: Add Support for Custom Notification Preferences [\#132](https://github.com/geertmeersman/cloudlibrary/issues/132)

**Merged pull requests:**

- fix: optimized HTTP session handling for enhanced request efficiency and resource management [\#144](https://github.com/geertmeersman/cloudlibrary/pull/144) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump actions/checkout from 5 to 6 [\#143](https://github.com/geertmeersman/cloudlibrary/pull/143) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4 to 5 [\#142](https://github.com/geertmeersman/cloudlibrary/pull/142) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: archived ruff-actions replaced [\#141](https://github.com/geertmeersman/cloudlibrary/pull/141) ([geertmeersman](https://github.com/geertmeersman))
- chore\(release\): improved release workflow [\#140](https://github.com/geertmeersman/cloudlibrary/pull/140) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.14.0 to 0.14.1 [\#138](https://github.com/geertmeersman/cloudlibrary/pull/138) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump colorlog from 6.9.0 to 6.10.1 [\#137](https://github.com/geertmeersman/cloudlibrary/pull/137) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.0.0](https://github.com/geertmeersman/cloudlibrary/tree/v1.0.0) (2025-10-16)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v0.3.0...v1.0.0)

**Merged pull requests:**

- fix: Optimized with concurrent data retrieval for better performance and using HA http sessions [\#135](https://github.com/geertmeersman/cloudlibrary/pull/135) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.13.3 to 0.14.0 [\#134](https://github.com/geertmeersman/cloudlibrary/pull/134) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump github/codeql-action from 3 to 4 [\#133](https://github.com/geertmeersman/cloudlibrary/pull/133) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.13.2 to 0.13.3 [\#131](https://github.com/geertmeersman/cloudlibrary/pull/131) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.13.1 to 0.13.2 [\#130](https://github.com/geertmeersman/cloudlibrary/pull/130) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.13.0 to 0.13.1 [\#129](https://github.com/geertmeersman/cloudlibrary/pull/129) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.12 to 0.13.0 [\#128](https://github.com/geertmeersman/cloudlibrary/pull/128) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.11 to 0.12.12 [\#127](https://github.com/geertmeersman/cloudlibrary/pull/127) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/stale from 9 to 10 [\#126](https://github.com/geertmeersman/cloudlibrary/pull/126) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/setup-python from 5 to 6 [\#125](https://github.com/geertmeersman/cloudlibrary/pull/125) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/github-script from 7 to 8 [\#124](https://github.com/geertmeersman/cloudlibrary/pull/124) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.10 to 0.12.11 [\#123](https://github.com/geertmeersman/cloudlibrary/pull/123) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.9 to 0.12.10 [\#122](https://github.com/geertmeersman/cloudlibrary/pull/122) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4 to 5 [\#121](https://github.com/geertmeersman/cloudlibrary/pull/121) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.8 to 0.12.9 [\#120](https://github.com/geertmeersman/cloudlibrary/pull/120) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.7 to 0.12.8 [\#119](https://github.com/geertmeersman/cloudlibrary/pull/119) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: Pass config\_entry explicitly to DataUpdateCoordinator to avoid C… [\#118](https://github.com/geertmeersman/cloudlibrary/pull/118) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.12.5 to 0.12.7 [\#117](https://github.com/geertmeersman/cloudlibrary/pull/117) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): update pip requirement from \<25.2,\>=8.0.3 to \>=8.0.3,\<25.3 [\#116](https://github.com/geertmeersman/cloudlibrary/pull/116) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump hugo19941994/delete-draft-releases from 1.0.1 to 2.0.0 [\#115](https://github.com/geertmeersman/cloudlibrary/pull/115) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.4 to 0.12.5 [\#114](https://github.com/geertmeersman/cloudlibrary/pull/114) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.3 to 0.12.4 [\#113](https://github.com/geertmeersman/cloudlibrary/pull/113) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.2 to 0.12.3 [\#112](https://github.com/geertmeersman/cloudlibrary/pull/112) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.1 to 0.12.2 [\#111](https://github.com/geertmeersman/cloudlibrary/pull/111) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.0 to 0.12.1 [\#110](https://github.com/geertmeersman/cloudlibrary/pull/110) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.11.13 to 0.12.0 [\#109](https://github.com/geertmeersman/cloudlibrary/pull/109) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: reduce to 1 commit when releasing [\#108](https://github.com/geertmeersman/cloudlibrary/pull/108) ([geertmeersman](https://github.com/geertmeersman))
- fix: sync dev-current workflow trigger [\#107](https://github.com/geertmeersman/cloudlibrary/pull/107) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.11.12 to 0.11.13 [\#106](https://github.com/geertmeersman/cloudlibrary/pull/106) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.11.2 to 0.11.12 [\#105](https://github.com/geertmeersman/cloudlibrary/pull/105) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<25.1,\>=8.0.3 to \>=8.0.3,\<25.2 [\#100](https://github.com/geertmeersman/cloudlibrary/pull/100) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.3.0](https://github.com/geertmeersman/cloudlibrary/tree/v0.3.0) (2025-03-24)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v0.2.1...v0.3.0)

**Merged pull requests:**

- fix: deprecation - new options flow properties [\#95](https://github.com/geertmeersman/cloudlibrary/pull/95) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.9.9 to 0.11.2 [\#94](https://github.com/geertmeersman/cloudlibrary/pull/94) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.9.7 to 0.9.9 [\#91](https://github.com/geertmeersman/cloudlibrary/pull/91) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.6 to 0.9.7 [\#90](https://github.com/geertmeersman/cloudlibrary/pull/90) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.4,\>=8.0.3 to \>=8.0.3,\<25.1 [\#86](https://github.com/geertmeersman/cloudlibrary/pull/86) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: github sync dev-current workflow [\#82](https://github.com/geertmeersman/cloudlibrary/pull/82) ([geertmeersman](https://github.com/geertmeersman))
- chore: codespell [\#81](https://github.com/geertmeersman/cloudlibrary/pull/81) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.8.4 to 0.8.6 [\#80](https://github.com/geertmeersman/cloudlibrary/pull/80) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: pretty-format-json [\#79](https://github.com/geertmeersman/cloudlibrary/pull/79) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.8.3 to 0.8.4 [\#78](https://github.com/geertmeersman/cloudlibrary/pull/78) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.2 to 0.8.3 [\#77](https://github.com/geertmeersman/cloudlibrary/pull/77) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.0 to 0.8.2 [\#76](https://github.com/geertmeersman/cloudlibrary/pull/76) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: github workflow delete pre-releases on release [\#74](https://github.com/geertmeersman/cloudlibrary/pull/74) ([geertmeersman](https://github.com/geertmeersman))
- fix: beta release zip file [\#73](https://github.com/geertmeersman/cloudlibrary/pull/73) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.7.4 to 0.8.0 [\#72](https://github.com/geertmeersman/cloudlibrary/pull/72) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.3 to 0.7.4 [\#71](https://github.com/geertmeersman/cloudlibrary/pull/71) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.2 to 0.7.3 [\#70](https://github.com/geertmeersman/cloudlibrary/pull/70) ([dependabot[bot]](https://github.com/apps/dependabot))
- docs: release template [\#69](https://github.com/geertmeersman/cloudlibrary/pull/69) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.7.1 to 0.7.2 [\#68](https://github.com/geertmeersman/cloudlibrary/pull/68) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.8.2 to 6.9.0 [\#67](https://github.com/geertmeersman/cloudlibrary/pull/67) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.3,\>=8.0.3 to \>=8.0.3,\<24.4 [\#66](https://github.com/geertmeersman/cloudlibrary/pull/66) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.0 to 0.7.1 [\#65](https://github.com/geertmeersman/cloudlibrary/pull/65) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.9 to 0.7.0 [\#64](https://github.com/geertmeersman/cloudlibrary/pull/64) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.2.1](https://github.com/geertmeersman/cloudlibrary/tree/v0.2.1) (2024-10-08)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v0.2.0...v0.2.1)

**Merged pull requests:**

- fix: async for blocking file system operations [\#63](https://github.com/geertmeersman/cloudlibrary/pull/63) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.6.8 to 0.6.9 [\#62](https://github.com/geertmeersman/cloudlibrary/pull/62) ([dependabot[bot]](https://github.com/apps/dependabot))
- Create pt.json [\#61](https://github.com/geertmeersman/cloudlibrary/pull/61) ([ViPeR5000](https://github.com/ViPeR5000))
- build\(deps\): bump ruff from 0.6.7 to 0.6.8 [\#60](https://github.com/geertmeersman/cloudlibrary/pull/60) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.5 to 0.6.7 [\#59](https://github.com/geertmeersman/cloudlibrary/pull/59) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.4 to 0.6.5 [\#58](https://github.com/geertmeersman/cloudlibrary/pull/58) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.2 to 0.6.4 [\#57](https://github.com/geertmeersman/cloudlibrary/pull/57) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.2.0](https://github.com/geertmeersman/cloudlibrary/tree/v0.2.0) (2024-08-23)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v0.1.3...v0.2.0)

**Closed issues:**

- Request to https://ebook.yourcloudlibrary.com/?\_data=root failed with status code 204 [\#50](https://github.com/geertmeersman/cloudlibrary/issues/50)

**Merged pull requests:**

- build\(deps\): bump ruff from 0.6.1 to 0.6.2 [\#55](https://github.com/geertmeersman/cloudlibrary/pull/55) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: cookie fetching on login modified, fixes \#50 [\#54](https://github.com/geertmeersman/cloudlibrary/pull/54) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.5.1 to 0.6.1 [\#53](https://github.com/geertmeersman/cloudlibrary/pull/53) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.2,\>=8.0.3 to \>=8.0.3,\<24.3 [\#49](https://github.com/geertmeersman/cloudlibrary/pull/49) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.5.0 to 0.5.1 [\#45](https://github.com/geertmeersman/cloudlibrary/pull/45) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.10 to 0.5.0 [\#44](https://github.com/geertmeersman/cloudlibrary/pull/44) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.1,\>=8.0.3 to \>=8.0.3,\<24.2 [\#43](https://github.com/geertmeersman/cloudlibrary/pull/43) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.9 to 0.4.10 [\#42](https://github.com/geertmeersman/cloudlibrary/pull/42) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.8 to 0.4.9 [\#41](https://github.com/geertmeersman/cloudlibrary/pull/41) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.7 to 0.4.8 [\#40](https://github.com/geertmeersman/cloudlibrary/pull/40) ([dependabot[bot]](https://github.com/apps/dependabot))
- docs: lovelace example [\#39](https://github.com/geertmeersman/cloudlibrary/pull/39) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.4.5 to 0.4.7 [\#38](https://github.com/geertmeersman/cloudlibrary/pull/38) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.4 to 0.4.5 [\#37](https://github.com/geertmeersman/cloudlibrary/pull/37) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.3 to 0.4.4 [\#36](https://github.com/geertmeersman/cloudlibrary/pull/36) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.2 to 0.4.3 [\#35](https://github.com/geertmeersman/cloudlibrary/pull/35) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.1 to 0.4.2 [\#34](https://github.com/geertmeersman/cloudlibrary/pull/34) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.3.7 to 0.4.1 [\#33](https://github.com/geertmeersman/cloudlibrary/pull/33) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.3.4 to 0.3.7 [\#32](https://github.com/geertmeersman/cloudlibrary/pull/32) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.3.3 to 0.3.4 [\#30](https://github.com/geertmeersman/cloudlibrary/pull/30) ([dependabot[bot]](https://github.com/apps/dependabot))
- refactor: improve github workflows [\#29](https://github.com/geertmeersman/cloudlibrary/pull/29) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.2 to 0.3.3 [\#28](https://github.com/geertmeersman/cloudlibrary/pull/28) ([dependabot[bot]](https://github.com/apps/dependabot))
- docs: bug\_report markdown [\#27](https://github.com/geertmeersman/cloudlibrary/pull/27) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.0 to 0.3.2 [\#26](https://github.com/geertmeersman/cloudlibrary/pull/26) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.2.1 to 0.3.0 [\#25](https://github.com/geertmeersman/cloudlibrary/pull/25) ([dependabot[bot]](https://github.com/apps/dependabot))
- refactor: lint [\#23](https://github.com/geertmeersman/cloudlibrary/pull/23) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.2.0 to 0.2.1 [\#22](https://github.com/geertmeersman/cloudlibrary/pull/22) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.14 to 0.2.0 [\#21](https://github.com/geertmeersman/cloudlibrary/pull/21) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<23.4,\>=8.0.3 to \>=8.0.3,\<24.1 [\#20](https://github.com/geertmeersman/cloudlibrary/pull/20) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump release-drafter/release-drafter from 5 to 6 [\#19](https://github.com/geertmeersman/cloudlibrary/pull/19) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.8.0 to 6.8.2 [\#18](https://github.com/geertmeersman/cloudlibrary/pull/18) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.13 to 0.1.14 [\#17](https://github.com/geertmeersman/cloudlibrary/pull/17) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/dependency-review-action from 3 to 4 [\#16](https://github.com/geertmeersman/cloudlibrary/pull/16) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.11 to 0.1.13 [\#15](https://github.com/geertmeersman/cloudlibrary/pull/15) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.1.3](https://github.com/geertmeersman/cloudlibrary/tree/v0.1.3) (2024-01-08)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v0.1.2...v0.1.3)

**Merged pull requests:**

- fix: database performance ignore patron\_items [\#14](https://github.com/geertmeersman/cloudlibrary/pull/14) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.9 to 0.1.11 [\#13](https://github.com/geertmeersman/cloudlibrary/pull/13) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.8 to 0.1.9 [\#12](https://github.com/geertmeersman/cloudlibrary/pull/12) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: remove requirements [\#11](https://github.com/geertmeersman/cloudlibrary/pull/11) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.2](https://github.com/geertmeersman/cloudlibrary/tree/v0.1.2) (2023-12-18)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v0.1.1...v0.1.2)

**Merged pull requests:**

- fix: rename items attribute to patron\_items [\#10](https://github.com/geertmeersman/cloudlibrary/pull/10) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.1](https://github.com/geertmeersman/cloudlibrary/tree/v0.1.1) (2023-12-15)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/v0.1.0...v0.1.1)

**Merged pull requests:**

- refactor: rename 'Cloud Library' to cloudLibrary [\#9](https://github.com/geertmeersman/cloudlibrary/pull/9) ([geertmeersman](https://github.com/geertmeersman))

## [v0.1.0](https://github.com/geertmeersman/cloudlibrary/tree/v0.1.0) (2023-12-15)

[Full Changelog](https://github.com/geertmeersman/cloudlibrary/compare/190c10535af235c7090507887c60b028ce21e64a...v0.1.0)

**Merged pull requests:**

- docs: Add configuration doc [\#8](https://github.com/geertmeersman/cloudlibrary/pull/8) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.6 to 0.1.8 [\#7](https://github.com/geertmeersman/cloudlibrary/pull/7) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump heinrichreimer/github-changelog-generator-action from 2.3 to 2.4 [\#6](https://github.com/geertmeersman/cloudlibrary/pull/6) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/upload-artifact from 3 to 4 [\#5](https://github.com/geertmeersman/cloudlibrary/pull/5) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump github/codeql-action from 2 to 3 [\#4](https://github.com/geertmeersman/cloudlibrary/pull/4) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/setup-python from 4.7.1 to 5.0.0 [\#3](https://github.com/geertmeersman/cloudlibrary/pull/3) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/stale from 8 to 9 [\#2](https://github.com/geertmeersman/cloudlibrary/pull/2) ([dependabot[bot]](https://github.com/apps/dependabot))
- Initial version [\#1](https://github.com/geertmeersman/cloudlibrary/pull/1) ([geertmeersman](https://github.com/geertmeersman))



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
