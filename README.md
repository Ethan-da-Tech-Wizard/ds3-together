# Wyld Together

[![CI](https://github.com/Ethan-da-Tech-Wizard/ds3-together/actions/workflows/ci.yml/badge.svg)](https://github.com/Ethan-da-Tech-Wizard/ds3-together/actions/workflows/ci.yml)

A persistent co-op party-state simulation with reconnect handling and a pinned ds3os development build.

**Status:** Stage 1 development foundation  
**Built with:** Python 3 (standard library), SQLite (WAL mode), C/C++ upstream tools

[Project guide](docs/PROJECT_GUIDE.md) · [Every file explained](docs/FILE_GUIDE.md) · [Licenses and dependencies](docs/LICENSE_REVIEW.md) · [Security policy](SECURITY.md)

## Start here

- [wyld_together/session.py](wyld_together/session.py) — Durable party policy. This module does not inject into or control DS3. Defines `Rejected`, `identifier`, `SessionStore`.
- [tests/test_session.py](tests/test_session.py) — Automated checks for session durability, idempotency, concurrency, and host authority. Defines `SessionTests`.
- [upstream.lock.json](upstream.lock.json) — Structured upstream lockfile pinning `repository`, `commit`, `license`, `game_build`, `game_version`, and `patch_sha256`.

## Quickstart

No third-party Python packages are required to run the party-state simulation or its unit test suite (Python 3 standard library only).

```sh
# 1. Verify syntax across all Python files
find . -name '*.py' -not -path './.git/*' -print0 | xargs -0 python3 -m py_compile

# 2. Run the unit test suite
python3 -m unittest discover -s tests -v

# 3. Run the local event simulation (ephemeral :memory: SQLite database)
python3 -B -m wyld_together
```

### Verified test output

```text
test_concurrent_connections_do_not_lose_updates ... ok
test_conflicting_request_id_is_rejected ... ok
test_death_and_boss_defeat_keep_party ... ok
test_full_party_reserves_disconnected_players_slot ... ok
test_guest_cannot_commit_world_progress ... ok
test_host_loss_pauses_until_same_host_returns ... ok
test_intentional_leave_and_host_close ... ok
test_malformed_event_leaves_no_partial_mutation ... ok
test_network_loss_does_not_remove_member_or_revive_them ... ok
test_rest_revives_whole_party_at_shared_checkpoint ... ok
test_restart_preserves_progress_and_requires_reconnect ... ok
test_retried_event_does_not_apply_twice ... ok
test_stale_revision_rolls_back ... ok
test_unknown_member_cannot_reconnect_or_send_events ... ok
test_wrong_build_or_protocol_cannot_join ... ok

----------------------------------------------------------------------
Ran 15 tests in 0.015s

OK
```

[Detailed setup, usage, and development notes](PROJECT_NOTES.md) preserve the previous project documentation, including optional Linux native upstream build (`tools/build_upstream.py`) and loopback smoke verification (`tools/smoke_upstream.py`).

## Repository layout

| Path | Role |
| --- | --- |
| [.github/](.github/) | Least-privilege CI workflow and Dependabot configuration. |
| [docs/](docs/) | Project documentation, decisions, and reference material (5 tracked entries). |
| [licenses/](licenses/) | Third-party license texts and attribution (1 tracked entry). |
| [patches/](patches/) | Project-specific patches components (1 tracked entry). |
| [tests/](tests/) | Automated checks and test fixtures (1 tracked entry). |
| [tools/](tools/) | Developer utilities and supporting automation (2 tracked entries). |
| [wyld_together/](wyld_together/) | Project-specific wyld together components (3 tracked entries). |

## Scope and current limits

This currently simulates party policy; it does not connect to the game or implement a playable seamless co-op mod. Preserve the upstream ds3os MIT notice.

## Security

See [SECURITY.md](SECURITY.md) for vulnerability reporting instructions and security design notes.

## License

Original project code retains **MIT** terms in [LICENSE](LICENSE). Third-party libraries, media, data, models, and tools retain their own terms. See the [license review](docs/LICENSE_REVIEW.md) and [dependency inventory](docs/DEPENDENCIES.csv).
