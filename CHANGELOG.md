## [1.8.0](https://github.com/dargmuesli/renovate-config/compare/1.7.0...1.8.0) (2026-12-15)

### Features

* **dockerfile:** update alpine package pins ([#81](https://github.com/dargmuesli/renovate-config/issues/81)) ([e4b241d](https://github.com/dargmuesli/renovate-config/commit/e4b241d0da5d23908621c7afda25f5af4acc47ee))

## [1.7.0](https://github.com/dargmuesli/renovate-config/compare/1.6.3...1.7.0) (2026-12-08)

### Features

* **release:** release only vulnerability fixes ([#79](https://github.com/dargmuesli/renovate-config/issues/79)) ([dcf5579](https://github.com/dargmuesli/renovate-config/commit/dcf557915a1d997740a41c5089d637d3a41248d6))

## [1.6.3](https://github.com/dargmuesli/renovate-config/compare/1.6.2...1.6.3) (2026-12-07)

### Bug Fixes

* **schedule:** run on all of monday ([#78](https://github.com/dargmuesli/renovate-config/issues/78)) ([d7b3337](https://github.com/dargmuesli/renovate-config/commit/d7b33378ea4527a9a9be5bb6baac2904a64f226d))

## [1.6.2](https://github.com/dargmuesli/renovate-config/compare/1.6.1...1.6.2) (2026-11-30)

### Bug Fixes

* **deb:** look up all suites of a release at once ([#72](https://github.com/dargmuesli/renovate-config/issues/72)) ([1a35bbe](https://github.com/dargmuesli/renovate-config/commit/1a35bbe6139cad113ced77d75864ee639e7304de))

## [1.6.1](https://github.com/dargmuesli/renovate-config/compare/1.6.0...1.6.1) (2026-11-30)

### Bug Fixes

* **pnpm:** skip 12.23.0 ([#76](https://github.com/dargmuesli/renovate-config/issues/76)) ([38c718b](https://github.com/dargmuesli/renovate-config/commit/38c718bb7bfeb0af8b5adc6ce3a7ee13f40c22aa))

## [1.6.0](https://github.com/dargmuesli/renovate-config/compare/1.5.0...1.6.0) (2026-11-24)

### Features

* **portainer:** hold 3.x updates until the 3.3 lts ([#74](https://github.com/dargmuesli/renovate-config/issues/74)) ([fb9283c](https://github.com/dargmuesli/renovate-config/commit/fb9283c2f1b1a081bae0c02c35f42b9af9b87b48))

## [1.5.0](https://github.com/dargmuesli/renovate-config/compare/1.4.1...1.5.0) (2026-11-20)

### Features

* **group:** group digest updates with non-major dependencies ([#71](https://github.com/dargmuesli/renovate-config/issues/71)) ([4ee507a](https://github.com/dargmuesli/renovate-config/commit/4ee507a184a8eaccb05e253c7553e105f06a5616))

## [1.4.1](https://github.com/dargmuesli/renovate-config/compare/1.4.0...1.4.1) (2026-11-18)

### Bug Fixes

* **versioning:** compare docker tags of geoip-api, postgis, and zammad ([#70](https://github.com/dargmuesli/renovate-config/issues/70)) ([33dbc91](https://github.com/dargmuesli/renovate-config/commit/33dbc917de9f0f4e7fde9acaeeeaf24ade6acbc1))

## [1.4.0](https://github.com/dargmuesli/renovate-config/compare/1.3.1...1.4.0) (2026-11-17)

### Features

* **release:** release dependency updates that ship ([#69](https://github.com/dargmuesli/renovate-config/issues/69)) ([480c274](https://github.com/dargmuesli/renovate-config/commit/480c274719a11f2b3e21ca80bfe892efb4183aa1))

## [1.3.1](https://github.com/dargmuesli/renovate-config/compare/1.3.0...1.3.1) (2026-11-16)

### Bug Fixes

* **preset:** keep patches of 0.x versions on the branch of their own group ([#68](https://github.com/dargmuesli/renovate-config/issues/68)) ([fb68d0f](https://github.com/dargmuesli/renovate-config/commit/fb68d0fa6f3a1d515bbd4b849a9d12e4f3663a64))

## [1.3.0](https://github.com/dargmuesli/renovate-config/compare/1.2.0...1.3.0) (2026-11-16)

### Features

* **preset:** keep patches of 0.x versions flowing beside their minors ([#67](https://github.com/dargmuesli/renovate-config/issues/67)) ([41e64c7](https://github.com/dargmuesli/renovate-config/commit/41e64c76cc6a6f0837eea1cc9c47f29d7f913205))

## [1.2.0](https://github.com/dargmuesli/renovate-config/compare/1.1.1...1.2.0) (2026-11-16)

### Features

* **preset:** raise minors of 0.x versions as separate pull requests ([#66](https://github.com/dargmuesli/renovate-config/issues/66)) ([aaf857e](https://github.com/dargmuesli/renovate-config/commit/aaf857e6d190db89a8e356f2137c9ab56807a73f))

## [1.1.1](https://github.com/dargmuesli/renovate-config/compare/1.1.0...1.1.1) (2026-11-15)

### Bug Fixes

* **playwright:** track image through npm package ([#65](https://github.com/dargmuesli/renovate-config/issues/65)) ([85e2930](https://github.com/dargmuesli/renovate-config/commit/85e2930706f9e19e2963b67a272f7add93c1c685))

## [1.1.0](https://github.com/dargmuesli/renovate-config/compare/1.0.0...1.1.0) (2026-09-17)

### Features

* **renovate:** track annotated docker images in workflows ([#63](https://github.com/dargmuesli/renovate-config/issues/63)) ([913e579](https://github.com/dargmuesli/renovate-config/commit/913e5790f92fd3dcabbd430baac6877b09e303e9))

## 1.0.0 (2026-08-19)

### Features

* **actions:** pin digests ([d9d987d](https://github.com/dargmuesli/renovate-config/commit/d9d987dec147916463044cf1ad80da686b3e0ed4))
* add @dargmuesli/nuxt-vio group ([2a63dae](https://github.com/dargmuesli/renovate-config/commit/2a63daeeca4e9abcbbea55c0dc4c8007079b059a))
* **custom-managers:** support distros ([539f576](https://github.com/dargmuesli/renovate-config/commit/539f576be66ca1c377884e512578510f71e6289c))
* **custom-managers:** support pinned apt install for actions and Docker ([22facdc](https://github.com/dargmuesli/renovate-config/commit/22facdc0eba345d932d14081881c4604df93248a))
* disable dependency dashboard ([70e6e39](https://github.com/dargmuesli/renovate-config/commit/70e6e391809d067cb0e913054ba1e111915cc0d0))
* distinguish updates by dependency type ([bdb90b5](https://github.com/dargmuesli/renovate-config/commit/bdb90b574158f1dfbea08e40393c0795b17f735f))
* do not ignore test directories ([960ec59](https://github.com/dargmuesli/renovate-config/commit/960ec598d36f4428ebdf39a773d1546ee0e6b23e))
* **docker:** do not pin digests ([8918c80](https://github.com/dargmuesli/renovate-config/commit/8918c8006b7fac616a369ad573627453518e5784))
* enable configuration migration ([179ee49](https://github.com/dargmuesli/renovate-config/commit/179ee493d0b6557ab48d5949c68603a335a628b1))
* extend best practices preset ([201c366](https://github.com/dargmuesli/renovate-config/commit/201c3663ca92895b659d1272124b24e6c9ff5bdd))
* extend playwright monorepo ([a6d9f13](https://github.com/dargmuesli/renovate-config/commit/a6d9f13c055c04e41308421d1514550d6da0c93c))
* group all non-major ([35f93a6](https://github.com/dargmuesli/renovate-config/commit/35f93a632e7c853f515f715d5b773a477368cc7b))
* group and schedule ([f6b041f](https://github.com/dargmuesli/renovate-config/commit/f6b041f77dbfd61a4526e2039e54647022a5b9b0))
* **package-rules:** set ghcr.io/observabilitystack/geoip-api versioning ([cd57026](https://github.com/dargmuesli/renovate-config/commit/cd57026656229bf2abe9ee0b166811ed44ec30d2))
* remove grouping and schedule ([ec74a21](https://github.com/dargmuesli/renovate-config/commit/ec74a21a3b4be32ac6e6439079152cc3a4797c72))
* **renovate:** add default configuration ([1036122](https://github.com/dargmuesli/renovate-config/commit/103612213c8b1e6eb197c770856bb0d18b697213))
* schedule daily ([2e7a2a4](https://github.com/dargmuesli/renovate-config/commit/2e7a2a4c1dddf9a2042d823de7fd6a9f1fb0d2c6))

### Bug Fixes

* **ci:** create releases via semantic-release ([870f3ee](https://github.com/dargmuesli/renovate-config/commit/870f3eeba1dc287d7c0c88750ef72e45b202711d))
* **custom-managers:** correct debian components ([12dd7bb](https://github.com/dargmuesli/renovate-config/commit/12dd7bb98aedeb70e56fa10fda36b00230de643f))
* **docker-compose:** simplify file match regular expression ([506ccd7](https://github.com/dargmuesli/renovate-config/commit/506ccd7d241881418a34272c0bca9ec1903764bc))
* **docker:** do not pin digests ([db8eec6](https://github.com/dargmuesli/renovate-config/commit/db8eec6ca30af0c9918a77369b64a4f383e7b16e))
* **package-rule:** do not extend ([fd2429c](https://github.com/dargmuesli/renovate-config/commit/fd2429c8e2d954856f246e9db334b0bf2cb04917))
* **package-rules:** update lockfile for dependencies ([a680295](https://github.com/dargmuesli/renovate-config/commit/a68029584c74e4f7f53f22dc341567f8e970979f))
* **playwright:** define monorepo by package names only ([a90ae0c](https://github.com/dargmuesli/renovate-config/commit/a90ae0c5b1a6ac8b31606e5e8e1ea8b724b9c213))
* revert "chore(base-branches): add alpha and beta" ([fe82f87](https://github.com/dargmuesli/renovate-config/commit/fe82f87c6148c0e8f4ea029b63eb695e1843e204))
* revert "feat(docker): do not pin digests" ([f849290](https://github.com/dargmuesli/renovate-config/commit/f849290d7100379982442f8edc9dcf286fdd227d))
* revert "fix(package-rules): update lockfile for dependencies" ([c33335a](https://github.com/dargmuesli/renovate-config/commit/c33335a411006639b1ec2696da3601d2c39dbe64))
* update node docker images to LTS only ([0324c9b](https://github.com/dargmuesli/renovate-config/commit/0324c9be8adfdf60e6ee3784a51058902a213b8e))
