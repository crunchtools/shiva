# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).
- Gatehouse triage now receives `review_result`, so a PR whose review job died before posting is held instead of passing.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed scheduled rebuild
  opens an issue instead of only warning. A `v*` promote now also refuses an
  image whose `version` label names a different release of this repo, so the
  release PR must move the Containerfile's `version` label before its merge is
  tagged; it reads 1.0.2, the current release, so nothing changes today.

### Fixed

- The image builds again: ssh is installed on Hummingbird's non-FIPS builder, signature checks still on, and copied into the FIPS image, working around the FIPS builder's failure to verify ML-DSA-87+Ed448 package signatures (a2314).
- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [1.0.2] - 2026-11-10

### Fixed
- Container installs dependencies from the committed, Dependabot-maintained
  `uv.lock` instead of a fresh resolve at build time. `pip install .` only
  read `pyproject.toml`'s floor-pins, so the image could ship versions no
  test ever ran against (RT#1564; same bug as mcp-gemini's google-genai 3.0
  outage). A lock stage exports `uv.lock` to a requirements file and both
  the dependency and project installs use `--no-deps` so pip cannot
  re-resolve.

## [1.0.1] - 2026-10-22

### Changed
- PyPI releases publish only from the `pypi` GitHub environment, which admits
  only `v*.*.*` tags. First release on PyPI as `shiva-crunchtools`.

## [1.0.0] - 2026-10-22

Python rewrite of the bash script. The last bash version is tag `v0.5-bash`.

### Added
- `-t/--timeout` and `command_timeout` fail a host whose command runs too long (#16).
- Katello host collections work as groups with `-g`, `-l` and `-L` (#17).
- Hosts from stdin, piped or with `-f -` (#18).
- `--fact KEY=VALUE` and `KEY!=VALUE` run only on hosts whose facter facts match;
  others are reported as skipped (#20).
- `--json`, `-q/--quiet`, `-j/--jobs`, `--email`, `--version`.
- Documented exit codes: 0 success, 1 a host failed, 2 usage error.
- Container image at `quay.io/crunchtools/shiva` and `ghcr.io/crunchtools/shiva`.

### Changed
- Commands go to `sh -s` over the ssh session's stdin. Shiva no longer copies files to
  the hosts or needs `scp` there (#19).
- `-A` uses `StrictHostKeyChecking=accept-new`: new keys are accepted, changed keys
  are still refused.
- The summary goes to stderr and host output to stdout.
- Mail is off unless `email_address` or `--email` is set.
- License changed from GPL-3.0 to AGPL-3.0-or-later.

### Removed
- Spacewalk (`spacecmd`) support.
- `install.sh`; install with `uv tool install shiva-crunchtools`.

### Fixed
- Commands with quotes, globs or `$` reach the host exactly as typed.
- Hosts are tracked in memory instead of racing on files in `/tmp`, and a run no
  longer sleeps three seconds per host.

### Security
- Host output is spooled to temporary files and capped at 1 MiB per stream, so a
  runaway command cannot exhaust memory.
- `KATELLO_URL` must be https, since every request carries credentials.
