# Changelog

All notable changes to this project will be documented in this file.

## [0.1.0](https://github.com/spanishkangaroo/pitest-history2/compare/0.0.1...0.1.0) (2026-12-30)

### ⚠ BREAKING CHANGES

* Maven coordinates moved from `org.pitest:pitest-history-plugin` to `es.cuadril:pitest-history-plugin` ([#15](https://github.com/spanishkangaroo/pitest-history2/pull/15)). The old `org.pitest:pitest-history-plugin:0.0.1` artifact remains available unchanged.

### Features

* **history:** log restored and written history counts ([#8](https://github.com/spanishkangaroo/pitest-history2/pull/8)).
* Add a Pitest compatibility matrix verifying 1.16.2, 1.23.0, 1.25.9 and 1.30.2 ([#5](https://github.com/spanishkangaroo/pitest-history2/pull/5)).
* Add semantic-release style release automation with Release Please and tag-triggered Maven Central publishing ([#16](https://github.com/spanishkangaroo/pitest-history2/pull/16)).

### Bug Fixes

* **history:** restrict object deserialization to known classes and bound object graph depth, references and array length ([#6](https://github.com/spanishkangaroo/pitest-history2/pull/6)).
* **history:** prevent int overflow in reduced mutation count ([#14](https://github.com/spanishkangaroo/pitest-history2/pull/14)).
* **history:** cache factory-owned history writer ([#12](https://github.com/spanishkangaroo/pitest-history2/pull/12)).
* **history:** tolerate empty or truncated history files ([#1](https://github.com/spanishkangaroo/pitest-history2/pull/1), originally authored by [@luisgomez29](https://github.com/luisgomez29)).
* **ci:** repair the release workflow and make release tag checks remote-aware ([#2](https://github.com/spanishkangaroo/pitest-history2/pull/2), [#9](https://github.com/spanishkangaroo/pitest-history2/pull/9)).

### Build and CI

* Upgrade Pitest to 1.30.2, test on JDK 11/17/21/25 plus Windows and macOS, and update Maven plugins and dependencies ([#1](https://github.com/spanishkangaroo/pitest-history2/pull/1)).
* Add actionlint, Dependabot, security hardening and conventional PR title validation ([#3](https://github.com/spanishkangaroo/pitest-history2/pull/3), [#4](https://github.com/spanishkangaroo/pitest-history2/pull/4), [#10](https://github.com/spanishkangaroo/pitest-history2/pull/10), [#13](https://github.com/spanishkangaroo/pitest-history2/pull/13), [#16](https://github.com/spanishkangaroo/pitest-history2/pull/16)).

### Documentation

* Document verified Pitest versions, minimum requirements and release process ([#7](https://github.com/spanishkangaroo/pitest-history2/pull/7), [#16](https://github.com/spanishkangaroo/pitest-history2/pull/16)).

## [0.0.1] - 2026-02-04

- Initial release.
