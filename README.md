# Smart Tunnel Pro | Android VPN Client

<p align="center">
  <strong>Persian RTL Android VPN client built around Android VpnService and sing-box</strong><br/>
  <em>کلاینت اندرویدی تونل امن با رابط فارسی، مدیریت پروفایل و ابزارهای اتصال</em>
</p>

<p align="center">
  <a href="https://github.com/arashrajabifar1-tech/SmartTunnelpro/actions"><strong>CI builds & validation</strong></a>
  ·
  <a href="https://github.com/arashrajabifar1-tech/SmartTunnelpro/releases"><strong>Releases</strong></a>
  ·
  <a href="https://github.com/arashrajabifar1-tech/SmartTunnelpro/issues"><strong>Issues</strong></a>
</p>

<p align="center">
  <img alt="Android build workflow" src="https://github.com/arashrajabifar1-tech/SmartTunnelpro/actions/workflows/build-from-source-zip.yml/badge.svg?branch=main"/>
  <img alt="Android" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white"/>
  <img alt="Core" src="https://img.shields.io/badge/core-sing--box-247BFF"/>
  <img alt="Language" src="https://img.shields.io/badge/interface-Persian%20RTL-success"/>
</p>

## Project overview

Smart Tunnel Pro is an Android VPN client with a Persian right-to-left interface, a native Android `VpnService` bridge and sing-box `libbox` integration. It includes profile handling, connection controls, diagnostics and bounded tunnel-aware checks.

**Legacy standalone HTML snapshot:** `SmartTunnelPro-v0.25.0.html` (retained for reference; the Android source ZIP has its own WebView entry point under `app/src/main/assets/`).  
**Source version declared by that HTML:** `0.25.0`  
**Latest published APK verified in GitHub Releases:** `0.24.9` (ARM64, debug-signed; built by Actions run [#36](https://github.com/arashrajabifar1-tech/SmartTunnelpro/actions/runs/41344530365)).  
**Next staged source import:** `0.25.1` — not released until the new import workflow completes successfully.

## Latest available APK

The latest published release asset currently visible is [Smart Tunnel Pro v0.24.9 (ARM64)](https://github.com/arashrajabifar1-tech/SmartTunnelpro/releases/tag/v0.24.9). Its APK is debug-signed and requires a valid user-owned server profile for real tunnelling. The release includes a SHA-256 checksum file. This is a test build, not a Play Store production-signed package.

## Important release distinction

Source version, Android package version, APK artifact name and release tag must identify the same build. The older v0.22 archive workflow previously applied several compatibility transformations and emitted a v0.24.9-named artifact while using the v0.25.0 HTML. It is now marked **legacy and manual-only** to prevent accidental builds from that old archive.

The v0.25.1 workflow has been redesigned to:
1. extract the uploaded source ZIP into a temporary directory;
2. validate paths, ZIP integrity, source contracts and browser tests;
3. build and verify a debug APK from the staged source;
4. upload the verified artifact;
5. only then replace `main` with the tested source tree.

Until that workflow succeeds, do not claim v0.25.1 is built or released.

## Technical highlights

- Android `VpnService` integration through a native bridge.
- sing-box `libbox` integration with pinned dependencies.
- URI/profile parsing with explicit validation for supported formats.
- Native tunnel health checks; browser/mock modes must not invent real VPN or speed-test results.
- Bounded per-profile HTTPS throughput checks that require a connected native tunnel.
- WebView hardening and explicit handling of browser-only mode.
- Semantic version comparison for sing-box target versions.

## Build and test

For the currently documented v0.25.0 HTML, use the repository's recorded Actions history and verify the artifact version and source commit before installation.

For the staged v0.25.1 source ZIP, upload the exact file `SmartTunnelAndroid-0.25.1-source.zip` to the root of `main`. The updated import workflow will run source validation and browser tests before building a debug APK. It will not replace `main` until those checks and the APK build pass.

Debug builds are for testing and are not Play Store production-signed releases. A successful CI build also does not prove live tunnel connectivity. Real verification requires a valid user-owned server profile and a physical Android device.

## Security and privacy notes

- Public proxy profiles are untrusted input. Review the operator and configuration before enabling a profile.
- Never commit server credentials, private subscriptions, signing keys or personal connection profiles.
- Do not describe the application as audited, anonymous or untraceable without an independent security audit.
- Verify DNS/IPv6 behavior, disconnect handling, kill-switch expectations, battery use and network transitions on real devices.

## Repository layout

| Path | Purpose |
|---|---|
| `SmartTunnelPro-v0.25.0.html` | Current documented HTML entry point |
| `scripts/` | Native bridge, failover and semantic-version regression helpers |
| `.github/workflows/import-source.yml` | Staged v0.25.1 validation/build/import pipeline |
| `.github/workflows/build-from-source-zip.yml` | Legacy v0.22 compatibility builder (manual-only) |
| `SmartTunnelAndroid-0.22.0-source-4.zip` | Historical source archive used by the legacy workflow |

## Repository license status

The repository does not currently declare one license covering all original project files. Do not assume that public visibility grants permission to reuse or redistribute the complete application. Review every upstream dependency and preserve its license notices; sing-box/libbox carries GPL-3.0 obligations described below.

## License and dependencies

This repository does not grant one blanket license for the complete application. The project integrates sing-box/libbox and other upstream components; preserve their notices and comply with the applicable GPL-3.0 and other license obligations. The file-by-file boundaries and redistribution precautions are documented in [LICENSING.md](LICENSING.md). Do not assume that the public repository or a source snapshot is automatically cleared for redistribution.

## فارسی

Smart Tunnel Pro یک کلاینت VPN اندرویدی با رابط فارسی و راست‌به‌چپ است که از Android `VpnService` و هسته sing-box استفاده می‌کند.

نسخه HTML مرجع فعلی در مخزن **0.25.0** است، درحالی‌که آخرین APK منتشرشده و قابل مشاهده در بخش Releases **0.24.9** است. نسخه ۰٫۲۵٫۱ هنوز تا زمان اجرای موفق فرایند اعتبارسنجی، ساخت APK و ثبت نتیجه نباید نسخه منتشرشده تلقی شود.

فرایند جدید ابتدا سورس را در محیط موقت تست و Build می‌کند و تنها پس از موفقیت، آن را جایگزین شاخه اصلی می‌کند. تست واقعی اتصال VPN، نشت DNS/IPv6 و پایداری روی گوشی فیزیکی همچنان لازم است.
