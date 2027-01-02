# [4.0.0](https://github.com/audunru/tailwind-storybook/compare/v3.0.0...v4.0.0) (2027-01-02)

### Build System

* **deps-dev:** bump the major group across 1 directory with 7 updates ([#148](https://github.com/audunru/tailwind-storybook/issues/148)) ([999fce4](https://github.com/audunru/tailwind-storybook/commit/999fce4eb577785887e8f387a8f928aba31dcb9b))

### BREAKING CHANGES

* **deps-dev:** Storybook v11

  * build(deps-dev): bump the major group across 1 directory with 7 updates

  Bumps the major group with 7 updates in the / directory:

  | Package | From | To |
  | --- | --- | --- |
  | [@semantic-release/changelog](https://github.com/semantic-release/changelog) | `7.0.0` | `8.0.0` |
  | [@semantic-release/git](https://github.com/semantic-release/git) | `11.0.1` | `12.0.0` |
  | [@storybook/addon-docs](https://github.com/storybookjs/storybook/tree/HEAD/code/addons/docs) | `10.6.9` | `11.1.0` |
  | [@storybook/addon-links](https://github.com/storybookjs/storybook/tree/HEAD/code/addons/links) | `10.6.9` | `11.1.0` |
  | [@storybook/addon-onboarding](https://github.com/storybookjs/storybook/tree/HEAD/code/addons/onboarding) | `10.6.9` | `11.1.0` |
  | [@storybook/react-vite](https://github.com/storybookjs/storybook/tree/HEAD/code/frameworks/react-vite) | `10.6.9` | `11.1.0` |
  | [storybook](https://github.com/storybookjs/storybook/tree/HEAD/code/core) | `10.6.9` | `11.1.0` |



  Updates `@semantic-release/changelog` from 7.0.0 to 8.0.0
  - [Release notes](https://github.com/semantic-release/changelog/releases)
  - [Commits](https://github.com/semantic-release/changelog/compare/v7.0.0...v8.0.0)

  Updates `@semantic-release/git` from 11.0.1 to 12.0.0
  - [Release notes](https://github.com/semantic-release/git/releases)
  - [Commits](https://github.com/semantic-release/git/compare/v11.0.1...v12.0.0)

  Updates `@storybook/addon-docs` from 10.6.9 to 11.1.0
  - [Release notes](https://github.com/storybookjs/storybook/releases)
  - [Changelog](https://github.com/storybookjs/storybook/blob/next/CHANGELOG.md)
  - [Commits](https://github.com/storybookjs/storybook/commits/v11.1.0/code/addons/docs)

  Updates `@storybook/addon-links` from 10.6.9 to 11.1.0
  - [Release notes](https://github.com/storybookjs/storybook/releases)
  - [Changelog](https://github.com/storybookjs/storybook/blob/next/CHANGELOG.md)
  - [Commits](https://github.com/storybookjs/storybook/commits/v11.1.0/code/addons/links)

  Updates `@storybook/addon-onboarding` from 10.6.9 to 11.1.0
  - [Release notes](https://github.com/storybookjs/storybook/releases)
  - [Changelog](https://github.com/storybookjs/storybook/blob/next/CHANGELOG.md)
  - [Commits](https://github.com/storybookjs/storybook/commits/v11.1.0/code/addons/onboarding)

  Updates `@storybook/react-vite` from 10.6.9 to 11.1.0
  - [Release notes](https://github.com/storybookjs/storybook/releases)
  - [Changelog](https://github.com/storybookjs/storybook/blob/next/CHANGELOG.md)
  - [Commits](https://github.com/storybookjs/storybook/commits/v11.1.0/code/frameworks/react-vite)

  Updates `storybook` from 10.6.9 to 11.1.0
  - [Release notes](https://github.com/storybookjs/storybook/releases)
  - [Changelog](https://github.com/storybookjs/storybook/blob/next/CHANGELOG.md)
  - [Commits](https://github.com/storybookjs/storybook/commits/v11.1.0/code/core)

  ---
  updated-dependencies:
  - dependency-name: "@semantic-release/changelog"
    dependency-version: 8.0.0
    dependency-type: direct:development
    update-type: version-update:semver-major
    dependency-group: major
  - dependency-name: "@semantic-release/git"
    dependency-version: 12.0.0
    dependency-type: direct:development
    update-type: version-update:semver-major
    dependency-group: major
  - dependency-name: "@storybook/addon-docs"
    dependency-version: 11.1.0
    dependency-type: direct:development
    update-type: version-update:semver-major
    dependency-group: major
  - dependency-name: "@storybook/addon-links"
    dependency-version: 11.1.0
    dependency-type: direct:development
    update-type: version-update:semver-major
    dependency-group: major
  - dependency-name: "@storybook/addon-onboarding"
    dependency-version: 11.1.0
    dependency-type: direct:development
    update-type: version-update:semver-major
    dependency-group: major
  - dependency-name: "@storybook/react-vite"
    dependency-version: 11.1.0
    dependency-type: direct:development
    update-type: version-update:semver-major
    dependency-group: major
  - dependency-name: storybook
    dependency-version: 11.1.0
    dependency-type: direct:development
    update-type: version-update:semver-major
    dependency-group: major
  ...

# [3.0.0](https://github.com/audunru/tailwind-storybook/compare/v2.0.0...v3.0.0) (2026-05-16)


* feat!: release v3.0.0 — Storybook 10, React Compiler, modern toolchain ([#101](https://github.com/audunru/tailwind-storybook/issues/101)) ([3a32d4f](https://github.com/audunru/tailwind-storybook/commit/3a32d4fb56664af713713551b42c8e0230695c26))


### BREAKING CHANGES

* Multiple major dependency upgrades since v2.0.0:
- Storybook 8 → 10 (skipped v9; addons API changed)
- React 18 → 19
- TypeScript 5 → 6
- Vite 6 → 8
- Vitest 3 → 4, jsdom 26 → 29
- ESLint removed; replaced by Biome for linting/formatting
- React Compiler enabled — automatic memoization via babel-plugin-react-compiler

* docs: remove version numbers from README

# Changelog

## [2.0.0](https://github.com/audunru/tailwind-storybook/compare/v1.0.0...v2.0.0) (2025-09-13)


### ⚠ BREAKING CHANGES

* storybook 9 ([#45](https://github.com/audunru/tailwind-storybook/issues/45))

### Build System

* storybook 9 ([#45](https://github.com/audunru/tailwind-storybook/issues/45)) ([fa055fc](https://github.com/audunru/tailwind-storybook/commit/fa055fc7c6eed3dc6a3db5ded13d5b608a53c96a))

## [1.0.0](https://github.com/audunru/tailwind-storybook/compare/v0.3.0...v1.0.0) (2024-04-07)


### Miscellaneous Chores

* release 1.0.0 ([84b4be5](https://github.com/audunru/tailwind-storybook/commit/84b4be50f6f02a94b01ba35e284a6dadd8bc5810))
