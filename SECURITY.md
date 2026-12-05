# Security Policy

## Supported Versions

Security fixes are applied to the `main` branch.

| Version | Supported |
| --- | --- |
| `main` (`0.1.0-dev`) | :white_check_mark: |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Instead, use GitHub's private security advisory reporting form:

- **Report privately:** https://github.com/Ethan-da-Tech-Wizard/ds3-together/security/advisories/new

Include as much detail as possible to help reproduce and assess the issue:
- Affected file(s), command(s), or build/smoke tooling
- Steps to reproduce or a minimal proof of concept
- Expected vs. actual behavior and potential impact

We will acknowledge receipt and follow up with next steps as promptly as possible.

## Security Design Notes

- `wyld_together` is a local party-state simulation using Python standard library modules (`sqlite3`, `hashlib`, `json`, `uuid`) with parameterized queries, strict identifier allowlisting, and atomic SQLite transactions.
- Upstream `ds3os` builds via `tools/build_upstream.py` verify the pinned commit and patch SHA-256 against `upstream.lock.json` and enforce `-DWYLD_LOOPBACK_ONLY=ON` (`127.0.0.1` listeners only).
- `tools/smoke_upstream.py` enforces loopback-only listeners, uses a restrictive `0o077` umask in an isolated temporary directory, and generates a random per-run admin password.
