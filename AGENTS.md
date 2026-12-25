# ROMarr

Use the existing Python and browser stack. Keep optional tools optional.
Use ROMarr in prose and lowercase technical identifiers. Keep the README
opening intact and external source trees out of Git.

## Contracts

- Reach modules from [app.py](romarr/app.py). Keep the standalone list at
  four or fewer. Register every route with a unique OpenAPI operation ID.
- Keep navigation, renderers and titles aligned. Use `.pgrid` for plugin
  and catalogue cards. Guard async writes against stale pages and timers.
  Keep queue and history markers used by [the harness](tests/test_queue_actions.py).
- Keep [security claims](SECURITY.md) aligned with the open paths,
  parameter-free link page, scrypt parameters, cookie flags and minimal
  unauthenticated health response. Exclude the API key from environment
  passthrough. Never expose credentials, configuration or keyed download URLs.
- Ship one Compose file. Preserve required variable checks, runtime fallbacks
  and LF endings. See [installer tests](tests/test_docker_install.py).

## Data and reliability

Match release fields at word boundaries and parse file extensions. Guard
against compilations and multi-disc releases outranking the requested title.
Test exact rankings offline against frozen examples.

Bound concurrent network calls and total deadlines. Use [GitHub metadata](romarr/github_metadata.py)
for REST reads and revalidate before updates or applying a PR. Label cached
results and keep writes and downloads separate. Lock multi-step mutations.
Preserve unreadable state for recovery. Reject archive traversal and verify
resolved paths stay inside the destination.

Run affected [tests](tests) and `git diff --check`. The offline suite is
`python -m pytest tests/ -q`. Use Linux for POSIX coverage and test other
platforms on target. Network tests require an explicit request. Use
Conventional Commits. Check review findings against the current code.

Keep GitHub Actions disabled, including self-hosted runners. Do not create,
run, repair, require or depend on workflows. Use local checks on authorized
hosts and report commands and exit results. Only the owner may change this.
