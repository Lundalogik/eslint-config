## [5.0.6](https://github.com/Lundalogik/eslint-config/compare/v5.0.5...v5.0.6) (2026-12-03)

### Bug Fixes


* **eslint:** turn off unicorn rules that hurt readability or change behaviour ([73fe5de](https://github.com/Lundalogik/eslint-config/commit/73fe5def3decaf8d159c7ed80c7b2817ff8477b3))

## [5.0.5](https://github.com/Lundalogik/eslint-config/compare/v5.0.4...v5.0.5) (2026-12-03)

### Bug Fixes


* **eslint:** turn off unicorn/prefer-options-parameter ([dfd2b0b](https://github.com/Lundalogik/eslint-config/commit/dfd2b0b83da5c0b0e6f2b8fbdb445db63731df70))

## [5.0.4](https://github.com/Lundalogik/eslint-config/compare/v5.0.3...v5.0.4) (2026-12-03)

### Bug Fixes


* **eslint:** turn off sonarjs/parameterized-tests ([f8b8891](https://github.com/Lundalogik/eslint-config/commit/f8b8891fe201db3bd2c142886014693d6e8dc9bc))

## [5.0.3](https://github.com/Lundalogik/eslint-config/compare/v5.0.2...v5.0.3) (2026-10-15)

### Bug Fixes


* declare the Node versions the bundled plugins support ([22569f2](https://github.com/Lundalogik/eslint-config/commit/22569f218df6ce02badbadc7e75a89bef179642d))
* **eslint:** require a typescript-eslint version that supports ESLint 10 ([daea5d6](https://github.com/Lundalogik/eslint-config/commit/daea5d61601e19c5b962da6524560f1b46d6424c))

## [5.0.2](https://github.com/Lundalogik/eslint-config/compare/v5.0.1...v5.0.2) (2026-10-15)

### Bug Fixes


* **eslint:** turn off unicorn rules that consumers all override ([f68ba5b](https://github.com/Lundalogik/eslint-config/commit/f68ba5b9b1ed66dd62af14cdc71b8cdb30a35fdc))

## [5.0.1](https://github.com/Lundalogik/eslint-config/compare/v5.0.0...v5.0.1) (2026-10-03)

### Bug Fixes


* **eslint:** turn off unicorn rules that can't be fixed mechanically ([333b9d4](https://github.com/Lundalogik/eslint-config/commit/333b9d4d413174914db858ae549ea67725cb1641))

## [5.0.0](https://github.com/Lundalogik/eslint-config/compare/v4.1.0...v5.0.0) (2026-10-03)

### ⚠ BREAKING CHANGES

* **eslint:** Requires ESLint 10.4 or later. Other newly recommended
unicorn rules are enabled and will report new errors in consuming
projects.
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

### Features


* **eslint:** update to ESLint 10, eslint-plugin-unicorn 77 and eslint-plugin-jsdoc 65 ([dd2baf1](https://github.com/Lundalogik/eslint-config/commit/dd2baf177333f164b16a8aa9644b26af4be213ab))

## [4.1.0](https://github.com/Lundalogik/eslint-config/compare/v4.0.1...v4.1.0) (2026-08-19)


### Features


* declare `typescript` as an optional peer dependency ([5983198](https://github.com/Lundalogik/eslint-config/commit/598319800e48900e95c7914e7b01c09af0ed5779)), closes [Lundalogik/limepkg-ai-agents#97](https://github.com/Lundalogik/limepkg-ai-agents/issues/97)

## [4.0.1](https://github.com/Lundalogik/eslint-config/compare/v4.0.0...v4.0.1) (2026-04-14)


### Bug Fixes


* **deps:** upgrade `eslint-plugin-sonarjs` from v3 to v4 ([640fc34](https://github.com/Lundalogik/eslint-config/commit/640fc34b06ed1bdb3700aef62a287580fa907ff0))

## [4.0.0](https://github.com/Lundalogik/eslint-config/compare/v3.0.2...v4.0.0) (2025-08-25)


### ⚠ BREAKING CHANGES

* Require Node.js 20.10

### Features


* update eslint-plugin-unicorn from v59.0.1 to v60.0.0 ([cd39675](https://github.com/Lundalogik/eslint-config/commit/cd39675a629061e447aeb92f81b5a6918360432b))

## [3.0.2](https://github.com/Lundalogik/eslint-config/compare/v3.0.1...v3.0.2) (2025-07-08)


### Bug Fixes


* **eslint.config.js:** allow comments in json files ([8883d5d](https://github.com/Lundalogik/eslint-config/commit/8883d5d3595136ba27daf8c32ac81e6d9918bd0b))

## [3.0.1](https://github.com/Lundalogik/eslint-config/compare/v3.0.0...v3.0.1) (2025-07-08)


### Bug Fixes


* **eslint.config.js:** ensure files are checked in with unix style line endings ([03e073a](https://github.com/Lundalogik/eslint-config/commit/03e073a8b55eeaa160b5a7c5051de12dd3e9402a))

## [3.0.0](https://github.com/Lundalogik/eslint-config/compare/v2.0.2...v3.0.0) (2025-07-08)


### ⚠ BREAKING CHANGES

* **eslint:** Many rules might have changed, resulting in breaking builds

### Features


* **eslint:** update to ESLint 9 ([a126928](https://github.com/Lundalogik/eslint-config/commit/a12692869a5ccb97ac2abaead0e63a0c82235060))

### Bug Fixes


* remove __dirname leftover ([014c778](https://github.com/Lundalogik/eslint-config/commit/014c778f6bc3d0dfc3d038a4da3bb47013716ea8))

## [2.0.2](https://github.com/Lundalogik/eslint-config/compare/v2.0.1...v2.0.2) (2023-11-15)


### Bug Fixes


* **.eslintrc.js:** remove some test-related rules that was copied from lime-elements ([6315b4a](https://github.com/Lundalogik/eslint-config/commit/6315b4a3f47c2f2fb8fefe80152409860f6667d6))

## [2.0.1](https://github.com/Lundalogik/eslint-config/compare/v2.0.0...v2.0.1) (2023-10-31)


### Bug Fixes


* add postinstall script for copying `.prettierrc` to consumer project ([6481d5f](https://github.com/Lundalogik/eslint-config/commit/6481d5f59c917914ebd06c078dc90ff17bde4501))

# [2.0.0](https://github.com/Lundalogik/eslint-config/compare/v1.0.1...v2.0.0) (2023-10-29)


### Bug Fixes


* **dependencies:** make most dependencies devDependencies ([821a822](https://github.com/Lundalogik/eslint-config/commit/821a8228b2cd3afde6b7e37b975a1665ec6d4b34))

### Features


* **dependecies:** put tighter restrictions on peerDependencies ([0b3a8ea](https://github.com/Lundalogik/eslint-config/commit/0b3a8ea11fc2f6dcd4bc6699315126c716771d62))

### BREAKING CHANGES

* **dependecies:** This commits restricts the peerDependencies from `>=` to `^`, in
order to enable better control of styles within packages depending
on this shared configuration. This package is currently in a
somewhat experimental phase, and restrictions may be opened up or
restricted further as we find what fits best for internal use at
Lime.

## [1.0.1](https://github.com/Lundalogik/eslint-config/compare/v1.0.0...v1.0.1) (2023-10-28)


### Bug Fixes


* **package:** add required peer dependencies ([8294559](https://github.com/Lundalogik/eslint-config/commit/8294559b3b180c1327625663c204df1f33fcd78e))
* rename repo to make it work as shared config ([1d70b64](https://github.com/Lundalogik/eslint-config/commit/1d70b64c10e49f3a10c852a2a6affb382b3b4e95))

# 1.0.0 (2023-10-28)


### Features


* add dependencies on, and rules for, eslint, prettier, and various plugins ([185a4b6](https://github.com/Lundalogik/lime-frontend-lint/commit/185a4b60365476a87c943a3fa951aba64cb708bb))
