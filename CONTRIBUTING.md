# Contributing to Smart Tunnel Pro

Contributions should improve correctness, privacy, reliability or usability without weakening tunnel safety.

## Before submitting
- Describe Android version, device ABI, app version and reproduction steps.
- Remove server addresses, subscription URLs, UUIDs, passwords and other profile secrets from logs.
- Keep changes scoped and include regression tests for parsing, routing, bridge calls or connection state changes.

## Local validation
Use the project's source validator, Native Bridge contract tests and browser smoke suite when working from a complete Android source tree. The staged v0.25.1 import workflow performs these checks before replacing the main branch.

## VPN safety expectations
- Never fabricate connection, speed-test or health results in browser/mock mode.
- Do not auto-enable untrusted community profiles.
- Do not silently interrupt an active VPN session during diagnostics.
- Clearly document tests that require a physical device and a valid user-owned server profile.

## Dependencies and licensing
Preserve upstream license notices and pinned dependency versions. Review sing-box/libbox license obligations before redistributing binaries.
