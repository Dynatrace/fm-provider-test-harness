# Changelog

## [2.0.1](https://github.com/Dynatrace/fm-provider-test-harness/compare/v2.0.0...v2.0.1) (2026-12-03)


### 🧹 Chore

* **deps-dev:** bump prettier ([#27](https://github.com/Dynatrace/fm-provider-test-harness/issues/27)) ([62f9d14](https://github.com/Dynatrace/fm-provider-test-harness/commit/62f9d146fab5d05f849b2ea0214a850788689725))

## [2.0.0](https://github.com/Dynatrace/fm-provider-test-harness/compare/v1.4.0...v2.0.0) (2026-11-23)


### ⚠ BREAKING CHANGES

* unify background steps ([#31](https://github.com/Dynatrace/fm-provider-test-harness/issues/31))

### 🐛 Bug Fixes

* unify background steps ([#31](https://github.com/Dynatrace/fm-provider-test-harness/issues/31)) ([77ea451](https://github.com/Dynatrace/fm-provider-test-harness/commit/77ea4515c5eaffacc7c80fd1d95036c35ce6a699))


### 🧹 Chore

* fix ci dead-end if no releases ([#29](https://github.com/Dynatrace/fm-provider-test-harness/issues/29)) ([dfba28c](https://github.com/Dynatrace/fm-provider-test-harness/commit/dfba28c71a904be45c5f30d0720bcf25e2cbf637))

## [1.4.0](https://github.com/Dynatrace/fm-provider-test-harness/compare/v1.3.1...v1.4.0) (2026-10-27)


### ✨ New Features

* use fast-poll mode if fetch fails while SSE connected ([#21](https://github.com/Dynatrace/fm-provider-test-harness/issues/21)) ([8427d0a](https://github.com/Dynatrace/fm-provider-test-harness/commit/8427d0a448e4efd7df5933e41b9dba974f1b1caf))

## [1.3.1](https://github.com/Dynatrace/fm-provider-test-harness/compare/v1.3.0...v1.3.1) (2026-10-22)


### 🐛 Bug Fixes

* quote ETag values per RFC 9110 ([#19](https://github.com/Dynatrace/fm-provider-test-harness/issues/19)) ([43ea81e](https://github.com/Dynatrace/fm-provider-test-harness/commit/43ea81e4b08be929f4e206aeb23ffc1c3fa25e84))

## [1.3.0](https://github.com/Dynatrace/fm-provider-test-harness/compare/v1.2.0...v1.3.0) (2026-10-20)


### ✨ New Features

* SSE state no longer drives provider staleness ([#17](https://github.com/Dynatrace/fm-provider-test-harness/issues/17)) ([db04021](https://github.com/Dynatrace/fm-provider-test-harness/commit/db04021864fb9d15a7e5fc800d97b4ae73dccd80))

## [1.2.0](https://github.com/Dynatrace/fm-provider-test-harness/compare/v1.1.0...v1.2.0) (2026-10-08)


### ✨ New Features

* **gherkin:** sse test case spec (AI-724) ([#6](https://github.com/Dynatrace/fm-provider-test-harness/issues/6)) ([4b9c98f](https://github.com/Dynatrace/fm-provider-test-harness/commit/4b9c98f42e040e9e2d23d17e15d3639797000bdb))

## [1.1.0](https://github.com/Dynatrace/fm-provider-test-harness/compare/v1.0.1...v1.1.0) (2026-09-24)


### ✨ New Features

* add response delay and request timestamps for polling scenarios (ICP-10027) ([#14](https://github.com/Dynatrace/fm-provider-test-harness/issues/14)) ([b062d2a](https://github.com/Dynatrace/fm-provider-test-harness/commit/b062d2a53626588a01e4b2fe7a9c801ce03a4272))


### 🧹 Chore

* upgrade GitHub Actions to node24, ref: ASDY-27739 ([#12](https://github.com/Dynatrace/fm-provider-test-harness/issues/12)) ([bdb676d](https://github.com/Dynatrace/fm-provider-test-harness/commit/bdb676dafa8d12965ef5d779a7ee8c7d98a517c8))

## [1.0.1](https://github.com/Dynatrace/fm-provider-test-harness/compare/v1.0.0...v1.0.1) (2026-09-09)


### 🐛 Bug Fixes

* remove unnecessary step, put fixed key ([#11](https://github.com/Dynatrace/fm-provider-test-harness/issues/11)) ([1b69daa](https://github.com/Dynatrace/fm-provider-test-harness/commit/1b69daaa3b035fc7513f60e690775ba3441fdc0a))


### 🧹 Chore

* prep for public release ([#9](https://github.com/Dynatrace/fm-provider-test-harness/issues/9)) ([9c892b2](https://github.com/Dynatrace/fm-provider-test-harness/commit/9c892b208612af81dce8492c8e06917fdcba19af))

## 1.0.0 (2026-08-12)


### ✨ New Features

* **ci:** set up prettier for gherkin (ICP-5904) ([#3](https://github.com/Dynatrace/fm-provider-test-harness/issues/3)) ([178c2c5](https://github.com/Dynatrace/fm-provider-test-harness/commit/178c2c51b34f4f268b5d472fffef9d3228d6f031))
* **ci:** set up release-please ([#5](https://github.com/Dynatrace/fm-provider-test-harness/issues/5)) ([e2db380](https://github.com/Dynatrace/fm-provider-test-harness/commit/e2db380a95d6d42d621d008e01a2bc5a2dad1e55))
* **gherkin:** adjust phrasing of cdn.feature steps ([#8](https://github.com/Dynatrace/fm-provider-test-harness/issues/8)) ([cda566b](https://github.com/Dynatrace/fm-provider-test-harness/commit/cda566b1b50118cb85382766c75a6b5843ec1b61))
* **gherkin:** startup and config fetching test case spec (ICP-7730) ([#1](https://github.com/Dynatrace/fm-provider-test-harness/issues/1)) ([cae5938](https://github.com/Dynatrace/fm-provider-test-harness/commit/cae59387645058e02832f66c2af5753ec41eef70))
* **mockserver:** initial implementation (ICP-7729) ([#2](https://github.com/Dynatrace/fm-provider-test-harness/issues/2)) ([38f32d5](https://github.com/Dynatrace/fm-provider-test-harness/commit/38f32d56049a4a8bb2017927a42fae41331eee7f))


### 🐛 Bug Fixes

* **gherkin:** remove unsuitable test cases & minor fixes (ICP-7730) ([#4](https://github.com/Dynatrace/fm-provider-test-harness/issues/4)) ([211f064](https://github.com/Dynatrace/fm-provider-test-harness/commit/211f0641273308ff6b0e19a8dff0d7904d38297d))
