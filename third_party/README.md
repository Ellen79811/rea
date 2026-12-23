# Upstream analysis engines

REA integrates existing tools through provider adapters. Upstream source remains
unmodified and retains its own license; it is not copied into REA's domain or
application code.

## Sherlock standalone tool

- Source: <https://github.com/sherlock-project/sherlock>
- Submodule: `third_party/sherlock`
- Package version: `0.16.2`
- Pinned commit: `97c7350a360388f30a75506467831a562e27309c`
- License: MIT, copyright 2019 Sherlock Project; see the submodule's `LICENSE`.
- Setup and usage: [中文安装与使用说明](../docs/sherlock.zh-CN.md).

Sherlock is an optional standalone Python CLI for finding public profiles by
username. This checkout preserves its upstream source and license. Install it
in a separate virtual environment; it is not part of REA's CLI/MCP providers or
npm package. Normal REA installation and builds do not install or run Sherlock.

Fetch the pinned source with:

```sh
git submodule update --init third_party/sherlock
```

## jadx-headless-mcp

- Source: <https://github.com/1013503897/jadx-headless-mcp>
- Submodule: `third_party/jadx-headless-mcp`
- Release: `v0.8.0`
- Commit: `2b2a560e8035169f75e3c4f1695e773f9c0eebd0`
- License: Apache-2.0; see the submodule's `LICENSE`.
- Release identity: `src/android/JadxRelease.ts`.
- REA integration: `src/android/`; no upstream patches in this version.

Fetch source for inspection with:

```sh
git submodule update --init third_party/jadx-headless-mcp
```

Normal REA builds and installed npm packages do not require this submodule or a
Gradle build. Supply a separately obtained JAR with `REA_JADX_MCP_JAR`; REA never
downloads engines during an analysis operation. Use the release JAR pinned in
[`JadxRelease.ts`](../src/android/JadxRelease.ts). An unrelated npm package uses
the same name. A caller-supplied build that reports the supported protocol
version retains its actual digest. REA records the release revision only when
the bytes match the audited JAR.

When updating: review upstream protocol and license changes, update the gitlink
and release identity together, exercise the adapter's producer regressions, and
run the real APK CLI/MCP lane. Never attribute modified engine bytes to the
audited source revision.

## Public APK fixture

`npm run fixtures:android` (`scripts/fixtures/android/fetch.mjs`) downloads the audited engine and
Appium ApiDemos v6.0.18 into ignored `_reference/apk-integration/`. Both downloads
are checked against fixed SHA-256 values. Fixture provenance is recorded in
`scripts/fixtures/android/apidemos.json`; the source uses Apache-2.0. This is a
static analysis fixture: no emulator, device, SDK installation or app execution
is needed. APKs and JARs are neither tracked nor included in npm packages.

## Firmware engines

| Engine | Source | Release | Pinned commit | License |
| --- | --- | --- | --- | --- |
| Binwalk | <https://github.com/ReFirmLabs/binwalk> | v3.1.0 | `4fdab3d464d97b68e0af9088df3f9e2e1545b21c` | MIT, upstream `LICENSE` |
| Unblob | <https://github.com/onekey-sec/unblob> | 26.6.4 | `1fcc7a0a584a70a96c31f5a276c20944d199a089` | MIT, upstream `LICENSE` |

Source remains unmodified in `third_party/binwalk` and `third_party/unblob`.
Release records live in `src/firmware/FirmwareRelease.ts`; REA adapters own the
CLI/report interpretation and lifecycle in `src/firmware/`. Caller-supplied
executables retain their actual launcher digest and unknown source revision;
version output alone does not establish source identity. REA does not bundle
extractors or download/install firmware engines during analysis.

On updates: inspect actual pinned CLI and report producers, preserve licenses,
update gitlinks/release records, run report regressions and the real firmware
lane. See [firmware setup and coverage](../docs/guides/firmware/firmware-analysis.md).
