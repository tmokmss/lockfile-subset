## [2.0.1](https://github.com/tmokmss/lockfile-subset/compare/v2.0.0...v2.0.1) (2026-12-09)

# [2.0.0](https://github.com/tmokmss/lockfile-subset/compare/v1.5.1...v2.0.0) (2026-11-29)


### Features

* declare the supported Node.js versions in engines ([#18](https://github.com/tmokmss/lockfile-subset/issues/18)) ([e4c210f](https://github.com/tmokmss/lockfile-subset/commit/e4c210f09347dfb25174de0aab2b94b233562689))


### BREAKING CHANGES

* lockfile-subset requires Node.js ^22.22.2 || ^24.15.0 || >=26.0.0. Node.js 20 is no longer supported.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_019Yn7HcdcVnRt74MZVrBLyz

## [1.5.1](https://github.com/tmokmss/lockfile-subset/compare/v1.5.0...v1.5.1) (2026-11-29)


### Bug Fixes

* **deps:** upgrade @npmcli/arborist to v10 ([#15](https://github.com/tmokmss/lockfile-subset/issues/15)) ([9706460](https://github.com/tmokmss/lockfile-subset/commit/97064602de477163dd6165ae560d532422e92350))


### BREAKING CHANGES

* **deps:** @npmcli/arborist 10 requires Node.js ^22.22.2 || ^24.15.0 || >=26.0.0, so Node.js 20 is no longer supported.

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_019Yn7HcdcVnRt74MZVrBLyz

# [1.5.0](https://github.com/tmokmss/lockfile-subset/compare/v1.4.1...v1.5.0) (2026-08-14)


### Features

* self-contained pnpm output (workspace yaml, catalogs, patches) ([#14](https://github.com/tmokmss/lockfile-subset/issues/14)) ([9b96590](https://github.com/tmokmss/lockfile-subset/commit/9b9659081382451ceeeed40b6ff4667e2fa449f4))

## [1.4.1](https://github.com/tmokmss/lockfile-subset/compare/v1.4.0...v1.4.1) (2026-08-12)


### Bug Fixes

* carry npm overrides and yarn resolutions into the subset ([#13](https://github.com/tmokmss/lockfile-subset/issues/13)) ([41fc4de](https://github.com/tmokmss/lockfile-subset/commit/41fc4dec6fc10475975d1b1596bdf3370f72e293))

# [1.4.0](https://github.com/tmokmss/lockfile-subset/compare/v1.3.1...v1.4.0) (2026-05-13)


### Features

* support esbuild-style wildcards in package names ([#12](https://github.com/tmokmss/lockfile-subset/issues/12)) ([288f4ab](https://github.com/tmokmss/lockfile-subset/commit/288f4ab3084ed1ae0ebc9f12e2109111502fdf66))

## [1.3.1](https://github.com/tmokmss/lockfile-subset/compare/v1.3.0...v1.3.1) (2026-05-13)


### Bug Fixes

* **yarn:** emit root workspace entry for Berry lockfile ([#11](https://github.com/tmokmss/lockfile-subset/issues/11)) ([6e36830](https://github.com/tmokmss/lockfile-subset/commit/6e36830130bfcab3ef4589dac01d6eb4167e6cc4))

# [1.3.0](https://github.com/tmokmss/lockfile-subset/compare/v1.2.1...v1.3.0) (2026-05-12)


### Features

* add monorepo (workspace) support for npm, pnpm, and yarn ([#9](https://github.com/tmokmss/lockfile-subset/issues/9)) ([c7e90d5](https://github.com/tmokmss/lockfile-subset/commit/c7e90d5850bdb8b07d023c3a57e97fa931998790))

## [1.2.1](https://github.com/tmokmss/lockfile-subset/compare/v1.2.0...v1.2.1) (2026-03-22)

# [1.2.0](https://github.com/tmokmss/lockfile-subset/compare/v1.1.0...v1.2.0) (2026-03-22)


### Features

* add yarn lockfile support ([#6](https://github.com/tmokmss/lockfile-subset/issues/6)) ([b2dc28b](https://github.com/tmokmss/lockfile-subset/commit/b2dc28bd5cf675345ce8a62f06f1d6b6e170f549))

# [1.1.0](https://github.com/tmokmss/lockfile-subset/compare/v1.0.2...v1.1.0) (2026-03-22)


### Features

* add pnpm lockfile support ([#5](https://github.com/tmokmss/lockfile-subset/issues/5)) ([6a21d77](https://github.com/tmokmss/lockfile-subset/commit/6a21d77f95551c16918a7a7ac6cdba72c89b3834))

## [1.0.2](https://github.com/tmokmss/lockfile-subset/compare/v1.0.1...v1.0.2) (2026-03-22)

## [1.0.1](https://github.com/tmokmss/lockfile-subset/compare/v1.0.0...v1.0.1) (2026-03-22)

# 1.0.0 (2026-03-22)


### Bug Fixes

* remove registry-url from setup-node to fix npm auth ([e6a97ff](https://github.com/tmokmss/lockfile-subset/commit/e6a97ff84e40b6975c893b2dd110b227358b5e9f))


### Features

* initial implementation of lockfile-subset CLI ([40871f8](https://github.com/tmokmss/lockfile-subset/commit/40871f8afdfd0a5e0bf2ca02055338a36d4926cd))
