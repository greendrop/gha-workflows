# Changelog

## [0.5.0](https://github.com/greendrop/gha-workflows/compare/v0.4.0...v0.5.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* **github-actions-lint:** inputs の actionlint と zizmor を削除し、arbitre（既定値 true）を追加した。 呼び出し側は arbitre をインストールするか、arbitre を false にする必要がある。

### Features

* **github-actions-lint:** actionlint と zizmor を arbitre に置き換える ([#16](https://github.com/greendrop/gha-workflows/issues/16)) ([46d5c3e](https://github.com/greendrop/gha-workflows/commit/46d5c3ee662adc53f493444c5c878e2e83fa9d12))

## [0.4.0](https://github.com/greendrop/gha-workflows/compare/v0.3.0...v0.4.0) (2026-10-15)


### Features

* **deps-ai-review:** 自動マージする PR を Approve できるようにする ([#11](https://github.com/greendrop/gha-workflows/issues/11)) ([3e450e6](https://github.com/greendrop/gha-workflows/commit/3e450e6639e5cd5b63d6b5b7ee6f3497ae8f2669))

## [0.3.0](https://github.com/greendrop/gha-workflows/compare/v0.2.0...v0.3.0) (2026-10-12)


### Features

* **deps-ai-review:** deps-ai-review を composite action（prepare / review / finalize）として追加する ([#9](https://github.com/greendrop/gha-workflows/issues/9)) ([864879d](https://github.com/greendrop/gha-workflows/commit/864879d5e8c94cd1cccb76c58085b846bca6133d))

## [0.2.0](https://github.com/greendrop/gha-workflows/compare/v0.1.0...v0.2.0) (2026-10-12)


### ⚠ BREAKING CHANGES

* secret-scan を composite action にし、github-actions-lint を追加する ([#7](https://github.com/greendrop/gha-workflows/issues/7))

### Features

* secret-scan を composite action にし、github-actions-lint を追加する ([#7](https://github.com/greendrop/gha-workflows/issues/7)) ([04d3767](https://github.com/greendrop/gha-workflows/commit/04d376714631e49ef70157a05d24f9abaad2ce7e))

## 0.1.0 (2026-10-12)


### Features

* reusable workflow を管理する初期構成を追加する ([#2](https://github.com/greendrop/gha-workflows/issues/2)) ([4d96d46](https://github.com/greendrop/gha-workflows/commit/4d96d4667a978f19248a00f4874a4a1b555f67b1))
