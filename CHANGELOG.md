# Changelog

## v0.0.15 - 2026-12-02

Participants: Magnus Svensson (masv3971)

Pull requests: 1

- #40: chore: start work on changelog entries for local merges

Closed issues: 1

- #39: release-changelog.sh: include locally merged branches that have no PR

## v0.0.14 - 2026-12-02

Participants: Magnus Svensson (masv3971)

Pull requests: 2

- #38: Masv/36 gosec flags variable
- #37: chore: start work on shared test-coverage target

Closed issues: 2

- #35: Add shared test-coverage target for Go and Python
- #36: go-security: make gosec -color optional

## v0.0.13 - 2026-12-01

Participants: t, Magnus Svensson (masv3971)

Pull requests: 3

- #34: chore: start work on fetching tags before release
- #33: chore: start work on strict latest push guard
- #31: chore: start work on safe default goal

Closed issues: 3

- #29: Plain make runs central-sync-install as the default goal
- #30: FORCE=true cannot push VERSION=latest: reserved-tag guard runs first
- #32: `release`: fetch origin tags before selecting the latest version

## v0.0.12 - 2026-12-01

Participants: Magnus Svensson (masv3971)

Pull requests: 3

- #28: Masv/25 promote hint docker release
- #27: chore: start work on https-only curl in central-sync
- #26: Masv/23 reserved tag guard

Closed issues: 3

- #23: Add shared _check-reserved-tag guard for reserved Docker tags
- #24: central-sync.sh: enforce HTTPS on curl redirects and use [[ tests
- #25: common.mk: _promote hint should say make docker-release

## v0.0.11 - 2026-12-01

Participants: Magnus Svensson (masv3971)

Pull requests: 5

- #22: chore: start work on skills-only sync option
- #21: chore: start work on shared deadcode target
- #20: chore: start work on shared compose targets
- #19: chore: start work on shared docker targets
- #18: chore: start work on shared test target

Closed issues: 7

- #9: common.mk: add release-prod and release-demo promotion targets
- #10: common.mk: add generic Go hygiene targets (gosec, staticcheck, vulncheck, formatting, update)
- #13: Add shared test target to common.mk
- #14: Add shared docker-build, docker-push, docker-tag and docker-pull targets
- #15: Add shared start, stop and restart targets
- #16: Add shared deadcode target for Go
- #17: central-sync.sh: add a skills-only option

## v0.0.10 - 2026-11-30

Participants: Magnus Svensson (masv3971)

Pull requests: 1

- #11: feat: add promotion and Go/Python tooling targets and onboarding

Closed issues: 1

- #12: common.mk: add a template for prefixed-tag releases (tool binaries)

## v0.0.9 - 2026-11-30

Participants: Magnus Svensson (masv3971)

Pull requests: 1

- #8: feat: add .central shared make targets and rename repo to central

