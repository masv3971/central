# central

Central repository for SUNET agent skills. Skills live in [.github/skills](.github/skills) and are distributed to other repos as versioned release bundles.

## Install into a repo

The script is attached to every release. Install it once into `/usr/local/bin`, then run it from any repo:

```bash
gh release download --repo masv3971/central --pattern central-sync.sh --dir /tmp
sudo install -m 755 /tmp/central-sync.sh /usr/local/bin/central-sync.sh

central-sync.sh                                         # latest release, all skills
central-sync.sh -v v1.2.0 sunet-prreview                # pinned version, selected skills
central-sync.sh -S                                      # skills only: no .central/, Makefile untouched
```

Skills are copied to `.github/skills/` (override with `-d`). The installed version is recorded in `.github/skills/.skills-version`. Synced skills are overwritten on every run, so change them here, not in the consuming repo.

Each run also copies [.central](.central) into the repo's `.central/` and appends `-include .central/common.mk` to the repo's `Makefile` if it is missing. Edit the shared files here, not in the consuming repo. Skills stay in `.github/skills/` so agents find them. The include sits at the end of the `Makefile`, so redefining a shared target locally makes the shared recipe win with an "overriding recipe" warning. Use different target names.

Pass `-S` to install skills only. It skips `.central/` and never touches a `Makefile`, so a repo whose targets clash with `common.mk` can still receive skill updates. It works with named skills (`central-sync.sh -S sunet-prreview`). An existing `.central/` is left as is.

Requires `gh` or `curl`. Set `SKILLS_REPO=owner/repo` to use a fork.

## Getting started

You have a repo and want the shared skills and `make release` in it.

**Before you start**
- The repo is a git repo with a GitHub `origin`, and you are on `main`.
- `gh` is installed and logged in (`gh auth login`), or you have `curl`.

**1. Install the sync script** once per machine.

```bash
gh release download --repo masv3971/central --pattern central-sync.sh --dir /tmp
sudo install -m 755 /tmp/central-sync.sh /usr/local/bin/central-sync.sh
```

**2. Run it** from the root of your repo.

```bash
central-sync.sh
```

**3. Look at what it added.**
- `.github/skills/`: the skills your agent reads.
- `.central/`: shared make targets and the changelog script.
- `Makefile`: one new last line (a new file if you had none). It loads the shared targets:

```make
-include .central/common.mk
```

Don't edit `.central/` or `.github/skills/` in your repo. The next sync overwrites them.

Plain `make` runs `central-help`, which lists the available shared targets and changes nothing. A target defined above the include line, or `.DEFAULT_GOAL = <target>` above it, replaces that default.

**4. Commit and push it.**

```bash
git add .github/skills .central Makefile
git commit -m "chore: add central skills and make targets"
git push
```

**5. Make your first release.** You must be on `main` with a clean tree.

```bash
make -n release     # only prints what would run
make release        # v0.0.1 in a repo with no tags yet
```

This writes a section to `CHANGELOG.md`, commits it, tags `v0.0.1` and pushes both. The next run gives `v0.0.2`. Use `make release BUMP=minor` or `BUMP=major` for bigger steps.

**6. Does the repo build a Docker image?** Then use `make docker-release` instead. It does the same and also builds and pushes your image. Set `IMAGE` in your `Makefile`, above the include line, to the full image name without a tag:

```make
IMAGE = registry.example.com/team/app

include .central/common.mk
```

```bash
make -n docker-release     # check first
make docker-release
```

The image gets the new version tag and `:dev`. Use `DOCKER_EXTRA_TAG=` to skip `:dev`.

Setting `IMAGE` turns on the shared `docker-build`, `docker-push`, `docker-tag` and `docker-pull` targets. If your `Makefile` already defines any of them, delete them: a shared target replaces a project target of the same name, with an overriding-recipe warning. A repo with several images or a custom build leaves `IMAGE` unset and writes its own four targets, with no warning.

**7. Does the repo run its services with Docker Compose?** Set `COMPOSE_FILES` in your `Makefile`, above the include line, and delete your own `start`, `stop` and `restart`. See [Compose targets](#compose-targets).

**Later: update.** Refresh the installed script, then sync again to pick up new skills and fixes.

```bash
make central-sync-install && central-sync.sh
git add .github/skills .central && git commit -m "chore: update central"
```

## Add or change a skill

1. Create `.github/skills/<name>/SKILL.md`. The frontmatter `name` must match the directory name.
2. Open a PR. CI validates all skills.

## Release

```bash
make release                # patch bump of the latest vX.Y.Z tag
make release BUMP=minor     # or major
```

This tags the next version and pushes it (needs a clean tree on `main`; `FORCE=true` overrides). The pipeline builds `central-<version>.tar.gz` and its `.sha256` and publishes them as a GitHub release. Use semver; renaming or removing a skill is a major bump.

Both release targets first prepend a section to `CHANGELOG.md` and commit it.

### Projects that ship Docker images

```bash
make docker-release                  # release, plus build and push images
make docker-release BUMP=minor DOCKER_EXTRA_TAG=   # no extra tag
```

`docker-release` does the same as `release`, and also calls `docker-build`, `docker-push` and `docker-tag`. These are the shared targets when `IMAGE` is set, otherwise the project's own; each is called with `VERSION=<tag>` and `_RELEASE_MODE=1`, and `docker-tag` also gets `NEWTAG=`. Images are built before the git tag is created and pushed after it. The new tag is then also pushed as `:dev` (`DOCKER_EXTRA_TAG`, empty to skip). If the image push fails after the tag is out, the error names the command to finish it.

### Promote an image

```bash
make release-prod                  # newest vX.Y.Z -> :latest
make release-demo TAG=v1.2.3       # a specific version -> :demo
make release-prod PROD_TAG=stable  # different target tag (also DEMO_TAG)
```

Nothing is rebuilt. It uses `docker-pull`, `docker-tag` and `docker-push`: the shared targets when `IMAGE` is set, otherwise the project's own. `docker-tag` and `docker-push` are the same ones `docker-release` uses. They run as `docker-pull VERSION=<tag>`, `docker-tag VERSION=<tag> NEWTAG=<target>` and `docker-push VERSION=<target>`, each with `_RELEASE_MODE=1`. `TAG` must match `vX.Y.Z`; `refs/tags/` is stripped. A missing target stops it before anything runs.

### Docker variables

Set these above the include line, or pass them to `make`. The shared docker targets exist only when `IMAGE` is set.

| Variable | Default | Meaning |
|---|---|---|
| `IMAGE` | empty | Full image name without a tag, for example `docker.sunet.se/iam_vc/mellon`. Setting it turns on the four targets. |
| `VERSION` | `local` when `IMAGE` is set, otherwise unset | Tag to build, push, tag or pull. `docker-release` and the promote targets override it. A `VERSION ?=` set above the include line wins over the default. |
| `DOCKERFILE` | `Dockerfile` | Passed to `docker build --file`. |
| `DOCKER_CONTEXT` | `.` | Build context. |
| `DOCKER_BUILD_ARGS` | empty | Extra arguments for `docker build`, for example `--build-arg X=y`. |
| `RESERVED_TAGS` | `latest testing demo dev` | Space-separated tags only the release targets may use, besides `vX.Y.Z`. Set it empty to turn the guard off. |

`docker-tag` needs `NEWTAG=`. `docker-push` refuses `VERSION=latest`, and `FORCE=true` does not change that. Only `release-prod` pushes it. The guard below blocks `latest` first while `RESERVED_TAGS` is set; `docker-push` keeps its own check for repos that set `RESERVED_TAGS =`. To build and push a test image by hand, use a tag that is not reserved, such as `my-test` or `local`:

```bash
make docker-build VERSION=my-test
make docker-push VERSION=my-test
```

#### Reserved tags

`_check-reserved-tag` fails when `VERSION` or `NEWTAG` is in `RESERVED_TAGS` or looks like `vX.Y.Z`, unless `_RELEASE_MODE=1`. The release and promote targets set it, so only they can write these tags. When `IMAGE` is set, `docker-build`, `docker-push`, `docker-tag` and `docker-pull` depend on it. A repo with its own docker targets adds `_check-reserved-tag` as a prerequisite:

```make
docker-push: _check-reserved-tag
```

The target exists in every repo, whether or not `IMAGE` is set. With `RESERVED_TAGS =` above the include line it stays declared and does nothing, so a prerequisite like the one above keeps working. A repo that defines its own `_check-reserved-tag` recipe sets `RESERVED_TAGS =` and keeps it, or deletes its copy to use the shared one.

### Compose targets

```make
COMPOSE_FILES = docker-compose.yaml docker-compose.postgres.yaml
-include .central/common.mk
```

| Variable | Default | Meaning |
|---|---|---|
| `COMPOSE_FILES` | empty | Space-separated compose files. Each becomes a `-f` argument. Setting it turns on `start`, `stop` and `restart`. |

- `start`: `docker compose -f <files> up -d --remove-orphans`. It does not rebuild images.
- `stop`: `docker compose -f <files> rm -s -f`. It stops and removes the containers and keeps the volumes.
- `restart`: runs `stop`, then `start`, in that order even with `make -j`.

Each target fails with a hint when `docker` is missing, and with an error when a file in `COMPOSE_FILES` does not exist. A shared target replaces a project target of the same name, with an overriding-recipe warning, so delete your own three. A repo that leaves `COMPOSE_FILES` unset keeps its own, with no warning. A prerequisite-only line such as `start: pki` in your `Makefile` still works, as long as you give `start` no recipe.

### Go and Python tooling

```bash
make tools-install   # install the linters and scanners for your environments
make formatting      # gofumpt / ruff format
make lint            # staticcheck / ruff check
make security        # gosec / bandit
make vulncheck       # govulncheck / pip-audit
make deadcode        # deadcode (Go only, not part of make lint)
make test            # go test ./... / pytest
make test-coverage   # go test -coverprofile / pytest --cov
make update          # go get -u + go mod tidy / uv lock --upgrade or pip-compile, then pinact
```

Each target runs for every environment in `ENVS`, which is detected from the repo: `go.mod` gives `go`, and `pyproject.toml`, `requirements*.txt` or `*.in`, `setup.py` or `Pipfile` give `python`. A repo with both gets both. To choose yourself, set the list in your `Makefile` above the include line, or pass it on the command line:

```make
ENVS = python
include .central/common.mk
```

```bash
make lint ENVS=go
```

Only `go` and `python` are supported. Any other entry is an error, and so is running a target when nothing is detected. You can also run one environment directly, for example `make python-lint` or `make go-security`. `gosec` and `staticcheck` still work and map to `go-security` and `go-lint`. `deadcode` maps to `go-deadcode` the same way. It is not part of `make lint`. To include it, write `lint: deadcode` in your `Makefile` above the include line.

| Variable | Default | Meaning |
|---|---|---|
| `GOSEC_EXCLUDE_DIRS` | empty | directories `gosec` skips, space-separated |
| `GOSEC_FLAGS` | `-color -tests` | flags for `gosec`. `-color` writes ANSI codes into logs and pipes, so set `GOSEC_FLAGS = -tests` there. Keep `-tests` to scan test files |
| `GO_TEST_FLAGS` | empty | extra flags for `go test`, for example `-v -cover` |
| `DEADCODE_FLAGS` | `-test` | flags for `deadcode`. `-test` makes test functions entry points |
| `CENTRAL_SKIP` | empty | shared targets you do not want, space-separated. Only `test` and `test-coverage` are honored |
| `PYTHON_DIRS` | `.` | directories `ruff`, `bandit` and `pytest` check, and `--cov` measures. Include your test directories, or `pytest` finds no tests |
| `PYTHON_TOOLS` | `ruff bandit pip-audit pytest pytest-cov` | what `python-tools-install` installs with `pipx`. `pytest-cov` is injected into the `pytest` environment |
| `PYTHON_VENV` | empty | virtualenv `pip-audit` checks when there is no `uv.lock` or `requirements*.txt`, for example `.venv` |
| `GOSEC_VERSION`, `GOVULNCHECK_VERSION`, `STATICCHECK_VERSION`, `DEADCODE_VERSION`, `GOFUMPT_VERSION`, `PINACT_VERSION` | `latest` | pin a Go tool |

A missing tool fails with the command that installs it. `update` also runs `pinact run --update` when `.github/workflows` exists, and it checks that `pinact` is installed first, so a missing tool changes nothing. Go repos run `go mod vendor` only when `vendor/` exists. Python repos use `uv lock --upgrade` when there is a `uv.lock`, otherwise `pip-compile --upgrade` on each `requirements*.in`, and stop with a message if they have neither. `pip-audit` runs in its own pipx environment, so it audits an explicit source: an export of `uv.lock`, else each `requirements*.txt`, else the virtualenv in `PYTHON_VENV`. With none of these it fails instead of reporting a clean audit. Defining one of these targets in your own `Makefile` overrides the shared one with a warning. To keep your own `test` or `test-coverage` without the warning, set `CENTRAL_SKIP = test test-coverage`; `go-test`, `go-test-coverage`, `python-test` and `python-test-coverage` stay available. `test-coverage` writes `coverage.out` and `coverage.html` for Go and `coverage.xml` for Python; add them to your `.gitignore`. Coverage also counts your tests; to leave them out, set `omit = ["tests/*"]` under `[tool.coverage.run]` in `pyproject.toml` and keep `PYTHON_DIRS` covering the tests. Variables go above the include line, and the include stays last. `pytest` is installed by `pipx`, so it runs in its own environment and may not see your project's dependencies.

Build locally with `scripts/build-bundle.sh <version>` (output in `dist/`).
