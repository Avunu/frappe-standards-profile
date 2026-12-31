# Changelog

## [1.6.0](https://github.com/Avunu/frappe-standards-profile/compare/v1.5.0...v1.6.0) (2026-12-31)


### Features

* push the pre-commit hooks' fixes to pull requests (ci.autofix) ([#49](https://github.com/Avunu/frappe-standards-profile/issues/49)) ([9c0728a](https://github.com/Avunu/frappe-standards-profile/commit/9c0728ab998e607cc85181501ba0effb8ce938f4))

## [1.5.0](https://github.com/Avunu/frappe-standards-profile/compare/v1.4.0...v1.5.0) (2026-12-26)


### Features

* let the Avunu CI App alone move the release branches ([#47](https://github.com/Avunu/frappe-standards-profile/issues/47)) ([8a48391](https://github.com/Avunu/frappe-standards-profile/commit/8a48391804973ea77e34a051c77858be74c84ec4))

## [1.4.0](https://github.com/Avunu/frappe-standards-profile/compare/v1.3.1...v1.4.0) (2026-12-22)


### Features

* **release:** ship from a single release branch ([#42](https://github.com/Avunu/frappe-standards-profile/issues/42)) ([473e6a0](https://github.com/Avunu/frappe-standards-profile/commit/473e6a0b4ae4c4d50c1555d65ba747526afcfa17))

## [1.3.1](https://github.com/Avunu/frappe-standards-profile/compare/v1.3.0...v1.3.1) (2026-12-21)


### Bug Fixes

* **workflow-lint:** raise the requires-frappe-nix floor to 2.10 ([#40](https://github.com/Avunu/frappe-standards-profile/issues/40)) ([822f318](https://github.com/Avunu/frappe-standards-profile/commit/822f318b481f58bfeeec4fa110fdf6d61d433893))

## [1.3.0](https://github.com/Avunu/frappe-standards-profile/compare/v1.2.1...v1.3.0) (2026-12-18)


### Features

* leave packageManager to each app ([#34](https://github.com/Avunu/frappe-standards-profile/issues/34)) ([c95cf8d](https://github.com/Avunu/frappe-standards-profile/commit/c95cf8d4e571675a47648fbeffb2cc8fd1c9a123))
* requires-frappe-nix as a floor only, so frappe-nix 3 runs this profile ([#39](https://github.com/Avunu/frappe-standards-profile/issues/39)) ([b5eef79](https://github.com/Avunu/frappe-standards-profile/commit/b5eef7971f90eedc9254f2c36893f062b7ab11d7))
* **workflow-lint:** name the reusable workflows that may pin a release tag ([#29](https://github.com/Avunu/frappe-standards-profile/issues/29)) ([7c38232](https://github.com/Avunu/frappe-standards-profile/commit/7c38232cd0a1818473400b02bac731ade9df9f79))

## [1.2.1](https://github.com/Avunu/frappe-standards-profile/compare/v1.2.0...v1.2.1) (2026-11-17)


### Bug Fixes

* **fleet:** list every frappe-nix consumer and fix the renamed timeclock repo ([#23](https://github.com/Avunu/frappe-standards-profile/issues/23)) ([2377744](https://github.com/Avunu/frappe-standards-profile/commit/2377744db32e93865992f596b9ffd3aa84833429))

## [1.2.0](https://github.com/Avunu/frappe-standards-profile/compare/v1.1.0...v1.2.0) (2026-11-02)


### Features

* **profile:** auto-merge every bot PR and keep bot PRs up to date with develop ([#17](https://github.com/Avunu/frappe-standards-profile/issues/17)) ([7ce746e](https://github.com/Avunu/frappe-standards-profile/commit/7ce746ef525e57309570b531f49f1c299b6d99ff))
* **profile:** replace screenshots only when 20 % of their pixels differ ([#16](https://github.com/Avunu/frappe-standards-profile/issues/16)) ([41f2166](https://github.com/Avunu/frappe-standards-profile/commit/41f21660d2ea5f55d45a56497d513906dfa01611))

## [1.1.0](https://github.com/Avunu/frappe-standards-profile/compare/v1.0.0...v1.1.0) (2026-10-31)


### Features

* **profile:** accept frappe-nix 2.x and validate the newest allowed release ([#13](https://github.com/Avunu/frappe-standards-profile/issues/13)) ([9cfbfd7](https://github.com/Avunu/frappe-standards-profile/commit/9cfbfd7f9a5b80d16d2b4221b732e6db9de157c2))
* **profile:** give bot pushes and PRs the Avunu CI App's token through ci.github-app ([#15](https://github.com/Avunu/frappe-standards-profile/issues/15)) ([81502a7](https://github.com/Avunu/frappe-standards-profile/commit/81502a709190b23007a5431692e3d40f3f68922a))

## 1.0.0 (2026-10-29)


### Features

* add Avunu's app-standards profile ([51b7de1](https://github.com/Avunu/frappe-standards-profile/commit/51b7de15c096e6c2a01eedfca1cbe2cc6d668c38))
* add Avunu's app-standards profile, fleet list, validation and releases ([437745e](https://github.com/Avunu/frappe-standards-profile/commit/437745ebc7f6ce75824bdc259f2e5459ce933509))
* add the Avunu fleet list ([41fb8d9](https://github.com/Avunu/frappe-standards-profile/commit/41fb8d9628e0aca960f6d1fdb45d8c91dbd80515))
* **profile:** require frappe-nix 1.0 and validate against v1.0.0 ([#6](https://github.com/Avunu/frappe-standards-profile/issues/6)) ([3dde99e](https://github.com/Avunu/frappe-standards-profile/commit/3dde99ed84807bcbfb48bcd9f842aa1b7d094002))
* validate against frappe-nix 1.1 and run fleet CI on the self-hosted runner ([#8](https://github.com/Avunu/frappe-standards-profile/issues/8)) ([7a957ce](https://github.com/Avunu/frappe-standards-profile/commit/7a957ce2a5ce125b51dc9580a051a251e8369372))


### Bug Fixes

* **profile:** accept frappe-nix builds before v1.0.0 ([9776af8](https://github.com/Avunu/frappe-standards-profile/commit/9776af8d45ecbe09fed8b07008ee96afae0d0ae9))
* **profile:** accept frappe-nix builds before v1.0.0 ([5c280c0](https://github.com/Avunu/frappe-standards-profile/commit/5c280c09c650e4cdb12a5baf64ae997d7657b2de))
* **profile:** give the apps' test job 120 minutes on the self-hosted runner ([#9](https://github.com/Avunu/frappe-standards-profile/issues/9)) ([dd0af5a](https://github.com/Avunu/frappe-standards-profile/commit/dd0af5a2605f0e0145fbeabeec92f25f1d71893e))
* **profile:** point the docs addresses at docs.avunu.net, leave docs-site off ([0c81e58](https://github.com/Avunu/frappe-standards-profile/commit/0c81e58010f08f9dee67d49ae829ed4a08f5d33f))
* **profile:** point the docs addresses at docs.avunu.net, leave docs-site off ([c8c99be](https://github.com/Avunu/frappe-standards-profile/commit/c8c99be9b183c8d860f636bfdae3741cd3109c04))
