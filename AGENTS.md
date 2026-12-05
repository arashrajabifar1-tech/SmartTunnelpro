# Agent guide — Smart Tunnel Pro

## Project facts
- Android VPN client using Android `VpnService` and sing-box/libbox.
- The staged v0.25.1 import workflow is designed to validate and build before replacing `main`.
- The legacy compatibility workflow must remain manual-only unless its purpose is explicitly reviewed.
- Debug APKs are test builds, not Play Store production-signed releases.

## Security-critical safeguards
- Treat imported profiles and subscription URLs as untrusted secrets. Never log, commit or echo their contents.
- Never claim anonymity, leak-proof behavior or independent security audit without evidence.
- Preserve VPN consent, foreground-service lifecycle, disconnect cleanup, DNS/IPv6 behavior and network-transition handling.
- Keep sing-box dependency versions pinned and preserve upstream license notices/GPL obligations.
- Do not change firewall, routing, DNS or kill-switch semantics without targeted tests.

## Release gate
1. Validate source archive paths and integrity.
2. Run source contract and browser tests.
3. Build APK from the staged source; verify package/version/ABI/signature.
4. Confirm the workflow updates `main` only after all gates pass.
5. Test real connection, disconnect, DNS/IPv6 and network switching on a physical device using a user-owned profile.
6. Publish checksums and tie every artifact to its source commit.

Do not print secrets or present mock speed/health results as real network measurements.
