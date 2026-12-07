# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository builds Docker images for MahoCommerce using FrankenPHP. All image variants are defined in `versions.json` on the `main` branch and built from a single parameterized `Dockerfile`.

## Common Development Commands

### Local Docker Build
```bash
# Build with default args (newest generation: current composer template,
# current Caddyfile, dev-main)
docker build -t maho-local .

# Build a specific variant
docker build --build-arg PHP_VERSION=8.4 --build-arg DEBIAN_VARIANT=bookworm --build-arg PGSQL=false --build-arg SQLITE=false \
  --build-arg COMPOSER_TEMPLATE=25.5 --build-arg CADDYFILE=none --build-arg MAHO_VERSION=25.5.0 -t maho-local .

# Build with specific platform
docker buildx build --platform linux/amd64 -t maho-local .

# Run the built image
docker run -p 80:80 maho-local
```

### Adding a New MahoCommerce Version
1. Add entries to `versions.json` (one per PHP version), including an `eol` date for each (see **Support Lifecycle** below). Add a row only for a PHP version that the release supports: read `require.php` in the `composer.json` of its tag. Maho 26.11 requires PHP 8.5.1 or later, so it has one row, and `latest-php8.4` and `latest-php8.3` stay on 26.9.3. Give each row a `nodejs` value: the current Node LTS major, which can be newer than the one of the previous Maho version (see **Node and Chromium** below)
2. If the new version needs a different `composer.json` structure, add a template in `config/composer/`
3. If the new version needs different web server rules, add a template in `config/caddyfile/` and point the new rows at it; otherwise reuse the newest existing one
4. Commit and push to `main`
5. Trigger the build workflow manually or wait for the schedule

### Testing Changes
```bash
# Build and run locally before pushing
docker build -t maho-test . && docker run --rm -it maho-test bash

# Inside container, verify PHP extensions
php -m

# Check composer dependencies
composer show
```

## Architecture & Key Components

### Docker Setup
- **Base Image**: `dunglas/frankenphp:php{version}-{debian}` — parameterized via build args
- **Build Args**: `PHP_VERSION`, `DEBIAN_VARIANT`, `MYSQL`, `PGSQL`, `SQLITE`, `COMPOSER_TEMPLATE`, `CADDYFILE`, `MAHO_VERSION`
- **User**: `maho` (UID/GID 1000) — non-root user for security
- **PHP Extensions**: Base set always installed, database extensions conditionally added
- **Caddyfile**: selected from `config/caddyfile/` per row, the same way `composer.json` is selected from `config/composer/` (see **Caddyfile Templates** below) It adds the `/api/*` routing, the hidden/private file rules, and the security headers, none of which the `dunglas/frankenphp` default has. It must stay in sync with Maho's own `public/.htaccess`, which is the reference implementation, and with the docs page at `mahocommerce.com/hosting/web-server`. Two traps: Caddy sorts directives by type, so the interdependent rewrites live inside a `route` block; and the base image runs `--config /etc/frankenphp/Caddyfile`, a hard link to `/etc/caddy/Caddyfile`, so the `COPY` is followed by `ln -f` to re-create the link. Without that `ln`, the copy is a silent no-op at runtime.
- **Composer**: Installed at build time, `composer.json` selected from `config/composer/` templates

### Build Matrix (`versions.json`)
Each entry defines a Docker image variant with:
- `tag`: Docker Hub tag (e.g., `26.3.0-php8.4`)
- `php`: PHP version
- `debian`: Debian variant (`bookworm` or `trixie`)
- `maho`: MahoCommerce version or `dev-main`
- `composer_json`: which template from `config/composer/` to use
- `mysql`, `pgsql`, `sqlite`: database support booleans
- `caddyfile`: which template from `config/caddyfile/` to use, or `null` to keep the Caddyfile of the base image
- `nodejs` (optional): the Node.js major as a string (`"24"`, `"26"`). It installs that Node and the Chromium shared libraries for the accessibility scanner of Maho 26.9+ (see **Node and Chromium** below). Set on every row for Maho 26.9 and later, and on `nightly`. Absent means no Node. The workflow refuses any other value, `true` included
- `eol`: last day (`YYYY-MM-DD`) this tag is rebuilt (see **Support Lifecycle** below). Omitted only by `nightly`, which never expires
- `aliases` (optional): list of tag names to retag onto this image after a successful build (e.g. `["latest", "latest-php8.5"]`). Retag uses `docker buildx imagetools create` — a registry-side manifest copy, no rebuild. An alias can also be passed to the `workflow_dispatch` `tag` input to retag without rebuilding the source.

Nothing is materialized at the repository root. `COPY` expands build args in its
source path, so the Dockerfile reads the files straight out of `config/`:

```dockerfile
COPY config/composer/${COMPOSER_TEMPLATE}.json /app/composer.json
COPY config/caddyfile/${CADDYFILE}.caddyfile /tmp/maho.Caddyfile
```

There is no lookup rule to simulate. A field names a file:

| field | file |
|---|---|
| `composer_json` | `config/composer/<value>.json` |
| `caddyfile` | `config/caddyfile/<value>.caddyfile` |

The build arg is `COMPOSER_TEMPLATE`, not `COMPOSER`, because Composer reads
`$COMPOSER` as the name of its manifest file and would open `26.11` instead of
`composer.json`.

The Caddyfile is the exception to that direct `COPY`. Its selection is optional,
`COPY` cannot be skipped, and there is no conditional form, so the Dockerfile
copies the whole `config/caddyfile/` directory and picks inside a `RUN`. A null
`caddyfile` arrives as an empty `CADDYFILE`, which installs nothing and leaves
the base image with its own Caddyfile.

Every generation of a template is a peer in one directory, so the history reads
top to bottom and the newest is the last one. Sort with `sort -V`, not plain
`ls`, or `25.11` comes before `25.5`.

The two kinds change at different Maho versions and are chosen independently,
which is why they are separate directories rather than one directory per
version. A version directory could never be complete: 26.7 changed the Caddyfile
but still uses the `composer.json` written for 25.11. To see what a tag uses:

```bash
jq -r '.[] | select(.tag=="26.7.3-php8.5") | {composer_json, caddyfile}' versions.json
```

### Support Lifecycle (`eol`)
A tag stops being rebuilt when its **runtime** goes EOL: its PHP version or its Debian variant. The Maho version is *not* a criterion: every historical Maho tag keeps getting rebuilt as long as the PHP and Debian underneath it are still supported.

Set `eol` when you add the row. Both upstreams publish their dates years ahead, so it is always knowable up front:

```
eol = min(PHP security-support end, Debian LTS end)
```

| PHP | security ends |     | Debian   | LTS ends   |
|-----|---------------|-----|----------|------------|
| 8.2 | 2026-12-31    |     | bookworm | 2028-06-30 |
| 8.3 | 2027-12-31    |     | trixie   | 2030-06-30 |
| 8.4 | 2028-12-31    |     |          |            |
| 8.5 | 2029-12-31    |     |          |            |

Behaviour:
- **`nightly` has no `eol` and never expires.** It tracks `dev-main` on the current PHP and Debian, so it is bumped in place rather than retired. Give it an `eol` and the daily build eventually stops silently.
- **Scheduled runs and "build all"** skip any tag past its `eol`. Skipped tags are reported as a run annotation and in the job summary.
- **Tags within 90 days of `eol`** raise a warning annotation, so a tag never drops out of rotation unannounced.
- **An explicit `workflow_dispatch` tag bypasses the filter**, so an EOL image can still be rebuilt on demand for a critical fix.
- **EOL tags are never deleted.** They stay pullable on Docker Hub forever; they just stop being refreshed.

Retiring a tag needs no code change; it ages out on its own. Verify these dates against upstream if a distro extends support; Debian LTS windows have shifted before.

**One exception: `26.11.0-php8.5` has `eol` 2026-12-06, which is not a runtime date.** Maho 26.11.0 requires `symfony/mcp-bundle ^0.14`, which needs `mcp/sdk ^0.8.1`. The only release in that range, 0.8.1, has the security advisory PKSA-s52d-n7sx-trsg, and Composer refuses it, so `composer install` fails. The tag cannot be built again without a vulnerable package. Ignoring the advisory was rejected: the image would ship it on purpose. Its build failed in every full run from 2026-11-29, and a failed merge skips every alias of the run, `latest` included. The tag keeps its last image on Docker Hub, from before the advisory. Users move to 26.11.1 or later. Use the same fix for another release that can no longer be built safely.

Note: there is no `composer.lock` in this repo, so every rebuild re-resolves the whole dependency tree rather than reproducing the previous image. Rebuilding an old tag refreshes its transitive dependencies. That is deliberate, but it means old tags are not byte-reproducible. It also only holds because the workflow builds without a layer cache; see **Build Cache** below.

### Composer Templates (`config/composer/`)
Different MahoCommerce versions need different `composer.json` structures:
- `25.5.json`: Legacy with tinymce deps, composer-patches, CVE audit ignore
- `25.7.json`: With composer-patches and enable-patching (used by 25.7, 25.9)
- `25.11.json`: Clean, minimal (used by 25.11 to 26.11.0)
- `26.11.json`: `25.11.json` plus `"minimum-stability": "beta"` and `"prefer-stable": true` (used by 26.11.1+, latest, nightly). From 26.11.1 and on `main`, Maho requires `symfony/ai-*` `^1.0`, and only `1.0.0-BETA1` exists. With the default `stable` minimum stability, `composer install` fails. The Maho 26.11.1 upgrade notes give the same two settings
  - **TODO**: remove `minimum-stability` and `prefer-stable` from `26.11.json` when all of these are true. Edit the template in place: the rows that use it then build with the default `stable`, and no new template is necessary.
    1. `symfony/ai-agent`, `symfony/ai-platform`, `symfony/mcp-bundle` and `symfony/ai-generic-platform` have a stable `1.x` release on Packagist.
    2. The `require` of every Maho release that uses this template, and of Maho `main`, accepts that stable release.
    3. A dry run passes without the two settings. Copy the template to an empty directory, set `VERSION` to the release, and run `composer update --dry-run --no-dev --ignore-platform-reqs --no-plugins`.

The Dockerfile copies the template and replaces the `VERSION` placeholder in `require` with the `MAHO_VERSION` build arg.

### Caddyfile Templates (`config/caddyfile/`)
The base `dunglas/frankenphp` Caddyfile serves a plain PHP application. It has no `/api/*` routing and no file access rules, so on a Maho store every API path lands on `index.php` and the legacy `Mage_Api` router fails there, while the storefront looks healthy. Hidden files such as `public/.htaccess` are also served.

`config/caddyfile/` holds one template per Maho routing generation, selected by the `caddyfile` field of each `versions.json` row:
- `26.7.caddyfile`: Maho 26.7 and 26.8, which introduced the API Platform entry point `public/rest.php`
- `26.9.caddyfile`: Maho 26.9, which stopped denying `.md` URLs. A page URL with a `.md` suffix is the markdown version of that page, generated by PHP (MahoCommerce/maho#1350)
- `26.11.caddyfile`: Maho 26.11+, which lets `/.well-known/ai-catalog.json` through `@private`. PHP generates that AI catalog (MahoCommerce/maho#1558). Used by `nightly` too. The 26.11 `.htaccess` also sends a missing resized image under `/media/*/cache/` to `index.php`. Caddy needs no rule for it, because `php_server` already sends every missing file to `index.php`
- `null` on a row: keep the base image's Caddyfile. This is what every pre-26.7 tag uses, because those versions have no `rest.php` to route to. Freezing a copy of the upstream file for them would only make it drift.

The workflow's **Set Caddyfile** step copies the template to `./Caddyfile`, or truncates that file to zero bytes for a `null` row. `COPY` cannot be skipped, so the Dockerfile installs the file only when it is non-empty. The `Caddyfile` committed at the repo root is the local-development default, exactly like the committed `composer.json`.

Every template runs PHP only for the entry points `index.php`, `api.php` and `rest.php` (`@php_not_entry`). Under Apache, the `.htaccess` files of `media/`, `skin/` and `js/` turn PHP off there. Caddy does not read them, so without the rule a `.php` file uploaded under `media/` runs. The rule was added to the three templates in place, because it is a security fix and every Maho version from 25.1 has only those three PHP files in `public/`. Both regular expressions start with `(?i)`: `php_server` finds `.php` without regard to case, so a file named `x.PHP` runs, and a case-sensitive rule lets it through. `tests/image.sh` checks an upper-case file for that reason.

From `26.11.caddyfile`, the rules of the `route` block are in the snippet `maho_rules`, and the `route` block of the site imports it. A site block for a second store view on a second domain imports the same snippet (README, **Web server configuration**), so it gets the same rules. The snippet is defined before `{$CADDY_EXTRA_CONFIG}`, because Caddy refuses an `import` of a snippet that it has not read yet. The name is an interface: users import it, and `MahoCommerce/mahocloud-docker-images` ships a copy of this template that the Maho Cloud control plane imports from. Do not rename it.

`php_server` is after the `route` block, not inside it, in every template. Caddy runs `route` before `respond`, `abort` and `reverse_proxy`. With `php_server` inside the route, it answered every request first, and those directives in `CADDY_SERVER_EXTRA_DIRECTIVES` never ran, without any error. Caddy runs `php_server` after them, so the rewrites of the route still happen before PHP.

Two traps in the template itself:
- Caddy sorts directives by type, not by source order, so the interdependent rewrites live inside a `route` block.
- The base image runs `--config /etc/frankenphp/Caddyfile`, a hard link to `/etc/caddy/Caddyfile`. `COPY`/`cp` breaks that link, so the install is followed by `ln -f`. Without it the copy is a silent no-op at runtime.

The template must stay in sync with Maho's own `public/.htaccess`, which is the reference implementation, and with the docs page at `mahocommerce.com/hosting/web-server`.

### Node and Chromium (`nodejs`)
Maho 26.9 added `Maho_AccessibilityScan`, which spawns `node` and `npm` from PHP, installs Playwright and axe-core under `var/accessibility-scan/` on first use, downloads Chromium there, and drives it headless. It requires Node 20 or newer. Without Node the admin reports "Node.js was not found"; without Chromium's shared libraries the browser does not start. A row with a `nodejs` value gets both, in the same layer as the apt upgrade:

- **Node** is copied out of the official `node:<NODE_MAJOR>-trixie-slim` image: the `node` binary, npm, and the `npm`/`npx` symlinks. That image is built from the same tarball as nodejs.org and is multi-arch. The stage is selected by the build arg (`FROM node-${NODEJS}`), so a row without Node never pulls it. Debian's own `nodejs` package is not used because trixie ships Node 20, end of life since April 2026.
- **The Node major is part of the row, not of the Dockerfile.** The workflow sends the row's `nodejs` value as `NODE_MAJOR`, so a released tag keeps the Node major it was released with, and a rebuild never moves it to a new major. A new major starts with a new Maho version: 26.9.x has `"24"`, 26.11 and `nightly` have `"26"`. Nothing bumps it automatically: Dependabot cannot read a tag that comes from a build arg. The Dockerfile default (`ARG NODE_MAJOR`) is the major of the newest rows, for a local `docker build` and for rows without Node, which get it but never pull it. The workflow cannot send an empty value: `FROM node:-trixie-slim` is not a valid reference, and the build fails even though that stage is not built
- **A row can outlive its Node major.** Node 24 ends on 2028-04-30, before the `eol` of the 26.9.x rows on PHP 8.4 and 8.5. Before that date, move those rows to a supported major, in a commit of its own, and test them. `eol` stays the PHP and Debian date: an old Node is fixed by a new major, not by ending the tag
- **The Chromium libraries**, `CHROMIUM_PKGS` in the Dockerfile: the `chromium` list of Playwright's `nativeDeps.ts` for `debian13`, identical on x64 and arm64, plus `fonts-liberation` and `fonts-noto-color-emoji`, installed without recommends. The list is spelled out because Playwright's Chromium is not an apt package but a bare binary downloaded at runtime, so apt has nothing to resolve for it. `playwright install-deps chromium` was tried and rejected: it names the whole simulated apt closure explicitly, so it reinstalls the real Mesa over the stub and marks `xvfb`'s tree manual, 200 MB more for the same libraries. **Drift is caught by the test, not by this list**: Playwright inspects the linked libraries of its Chromium at launch and names any missing one, and `tests/image.sh` runs that launch on every build of these rows, so a future Chromium that links a new library fails the build with the package to add.
- **An empty `mesa-libgallium` stub**, built with `dpkg-deb` at the exact version the candidate `libgbm1` depends on, installed before Playwright runs. Chromium links `libgbm`, but `libgbm` only dlopens Mesa when a program creates a GBM device, which headless Chromium never does: it renders with its bundled SwiftShader, as its own log shows. The real package drags in LLVM and Z3, about 180 MB. With the stub pre-installed apt sees the dependency satisfied and never fetches them. The stub is rebuilt from the candidate version on every build, so it follows upgrades. The cost lands on anyone who later installs something that renders with Mesa in a derived image: they must remove the stub first. The README says so.

Bun is not an option: the scanner runs the configured binary with `--version` and rejects anything below 20, Bun reports 1.x, and Playwright supports Node only.

The Tailwind toolchain in Maho's `package.json` is not installed. The compiled theme CSS ships in the package, and `dev:frontend:theme:build` is a development command that installs the toolchain itself through npm when asked.

The scanner runtime lands under `var/`, which the README compose file does not persist, so it is re-downloaded after a redeploy. Maho installs it from the CLI only, with `./maho accessibility:install` into `var/accessibility-scan/` on 26.9, and with `./maho sys:playwright:install` into `var/browser-runtime/` from 26.11 (MahoCommerce/maho#1432); a web-triggered scan fails until that has run once. The README says so.

Only trixie rows may set `nodejs`: the Node image and Playwright's package list are the Debian 13 ones.

### Image Test (`tests/`)
`tests/image.sh` runs against a built image and checks what a build cannot: that
PHP boots the application, that the wizard a PaaS user meets actually works, and
that the Caddyfile in `config/caddyfile/` is the one serving requests.

It installs Maho **through the web wizard, in a real browser**, against SQLite,
so it needs no database service. The wizard cannot be driven by form posts: its
Continue button ships `disabled` and only `installer.js` enables it, and the
database step disables the inputs of every engine form that is not selected. A
browser also enforces the `type="module"` MIME type on that script, which a
status code cannot show. `tests/web-install.js` drives the five steps with
Playwright, pinned to an exact version because this test gates every alias.

Maho tests its own application with Playwright too, but against its dev server,
so nobody else drives the wizard on this image with FrankenPHP and this
Caddyfile in front of it. README option 2 tells PaaS users that this is how they
install. That gap is the reason this test exists, and it found
MahoCommerce/maho#1310 on its first run.

After installing it checks the file access rules, then enables the `rest_v2` and
`soap` protocols with `config:set` and checks the `/api/*` routing. Every API
protocol is opt-in and answers 404 when off, so without enabling them a routing
rule cannot be told apart from a disabled protocol. On Maho 26.11 and later it
also enables the `mcp` protocol and checks `/.well-known/mcp.json` and
`/.well-known/ai-catalog.json`. Both answer 404 while MCP is off. Before 26.11,
`symfony/mcp-bundle` is not installed, so MCP cannot be on.

On rows with `nodejs` (defaulting to true for Maho 26.9 and later when the
variable is unset) it also checks the Node version (exactly the row's major in the workflow, 20 or newer when `NODE_MAJOR` is unset), runs the install command,
launches Playwright's Chromium once directly, and runs one
`accessibility:scan` against the store. The direct launch is the drift check
for `CHROMIUM_PKGS`: Playwright validates the linked libraries of its Chromium
before launching and names every missing one, so the failure message says
which package to add. The scan then proves the whole path, Mesa stub included.
The install command is `accessibility:install` with its runtime in
`var/accessibility-scan/playwright` on 26.9, and `sys:playwright:install`
with `var/browser-runtime` from 26.11 (MahoCommerce/maho#1432). The test reads
`./maho list` to choose, so the choice needs no version compare. The scanner
runs inside the container and the scan URL must match a store base URL host
and port, so the container listens on the host port too
(`SERVER_NAME=":80, :$PORT"`).

Two things to know when editing it:
- Assert against directives, not comments. An earlier check grepped the
  Caddyfile for a comment string and broke when the comment was reworded, on an
  image that was perfectly correct.
- Read `php -m` once into a variable. Piping it into `grep -q` fails at random
  under `set -o pipefail`: grep exits at the first match, `docker exec` dies of
  SIGPIPE, and the pipeline reports 141.

The workflow runs it in the `build` job, on the native runner, against the
digest just pushed, so both architectures are covered. A failure fails the job,
which fails `merge`, which skips `retag` — a broken image can never become
`latest`.

Which rows get tested is decided by `test`, computed in `load-matrix`:

```
test = caddyfile != null  and  maho >= 26.7.5
```

The web wizard is broken in every Maho before 26.7.5
(MahoCommerce/maho#1310, fixed on main by #1311), so those rows are still built
and published, but not tested. Testing them would fail their merge and skip
every alias. The threshold is a numeric version compare, not a list of tags, so
26.7.5 starts being tested the day its rows are added and nothing here needs
editing — the same idea as `eol` retiring a tag on its own. Today eighteen rows
are built and tested: the three tags each of `26.7.5`, `26.9.0`, `26.9.1`,
`26.9.2` and `26.9.3`, the one tag each of `26.11.1` and `26.11.3`, and
`nightly`. `26.11.0` qualifies for the test but is past its `eol` (see
**Support Lifecycle**).

Run it locally with `./tests/image.sh <image>`; it needs docker, curl, jq, node
and npm.

### CI/CD Pipeline (`build.yml`)
- **Schedule**: Runs at 03:30 UTC daily. Builds only `nightly` on most days, all tags on alternating (even-week) Sundays
- **Manual with tag**: Builds a single specified tag (the only path that bypasses the `eol` filter)
- **Manual without tag**: Builds all tags
- **EOL filter**: Scheduled and build-all runs skip tags past their `eol` date, and warn about tags within 90 days of it
- **Platform Support**: Multi-arch. Each tag builds once per platform on a native runner (`ubuntu-latest` / `ubuntu-24.04-arm`), then the per-platform digests are merged into one manifest list
- **Registry**: Images pushed to Docker Hub as `mahocommerce/maho:{tag}`
- **Push order**: Docker Hub lists tags by last-pushed, so the workflow pushes oldest-first to keep the newest tags at the top of the repository page (see below)
- **Build cache**: none, deliberately (see below)

### Build Cache
The `build` job passes `no-cache: true` and exports no cache. Every build runs `install-php-extensions`, `apt-get upgrade` and `composer install` from scratch.

This is not an oversight to be optimised away. A rebuild exists to refresh what is *outside* the repo, namely Debian security updates and the re-resolved Composer tree, and a layer cache freezes exactly those. With `type=gha` caching the daily `nightly` build was a complete cache hit whenever the `dunglas/frankenphp` base digest was unchanged: `apt-get upgrade` never ran, `composer install` never ran (the `dev-main` constraint is a literal string, so its layer key never changes), and the run re-pushed a byte-identical image while appearing to succeed.

Because the extension/apt step sits near the top of the layer chain, busting it invalidates everything below it. There is no useful middle ground: cache that step and the rebuild is a lie, skip it and nothing else is cacheable either.

The cost is about 70s per build job, roughly 90s cold versus 20s warm. The repo is public, so Actions minutes are free; the only real cost is ~6 minutes of extra wall-clock on the biweekly full matrix. In exchange the GitHub Actions cache quota, which the old scopes had driven to 6.3 GB of 10 GB across 589 entries, stays empty.

If you reintroduce caching for local iteration, keep it out of the workflow.

### Registry Login
All three jobs log into Docker Hub with an inline `docker login --password-stdin` loop, not `docker/login-action`. The action has no retry, and `registry-1.docker.io` occasionally times out the login handshake (`Client.Timeout exceeded while awaiting headers`).

That single flaky call is expensive out of proportion to itself: a failed login fails one platform build, its `merge` then refuses to publish a one-platform manifest, and `retag` is gated on `needs.merge.result != 'failure'` — so **every alias, `latest` included, is skipped for the entire run**. The loop retries three times with 10s and 20s backoff.

The tradeoff is losing the action's post-job `docker logout`. That only mattered on self-hosted runners; these are ephemeral GitHub-hosted VMs discarded after the job. Credentials still reach `docker` via stdin, never argv.

### Tag Push Order
Docker Hub's tag list is sorted by last-pushed and cannot be reordered from the repo settings, so the only lever is the order in which the workflow pushes.

The matrix is sorted in `load-matrix` by Maho version, then PHP version, both compared **numerically** per component, so `25.11.0` sorts after `25.9.0` where a plain string sort gets it wrong. `dev-main` (nightly) sorts after every release. The `merge` and `retag` jobs then run with `max-parallel: 1`, so tags are created in that order rather than racing; without it the parallel matrix would push in arbitrary order and the page would shuffle on every full rebuild.

Aliases are retagged after all real tags, and each row's aliases are reverse-sorted so the barest name is pushed last, putting `latest` above `latest-php8.5` at the very top of the page.

The ordering in `versions.json` itself is therefore cosmetic; the workflow sorts regardless. Keeping the file in ascending order is still nice for reading diffs.

Note the cost: serialising the merge job means ~25 sequential runners on a full rebuild instead of a parallel fan-out. Each is cheap (download digests, `imagetools create`, inspect, no build) and it only affects the biweekly full run, but it does add roughly 20 minutes of wall-clock to the tail of that run. The per-platform `build` jobs stay fully parallel; they push by digest, untagged, so their order does not matter.

### Key Files
- `versions.json`: Build matrix defining all image variants
- `Dockerfile`: Parameterized image build instructions
- `config/composer/`: Version-specific composer.json templates
- `config/php.ini`: Production-optimized PHP settings
- `config/caddyfile/`: Maho site block templates, one per routing generation
- `.github/workflows/build.yml`: Single build workflow
- `.github/workflows/dockerhub-readme.yml`: Mirrors `README.md` to the Docker Hub repository description on every push to `main` that touches it

## Important Notes

- Never commit secrets or credentials
- The `.idea/` directory is untracked (IDE settings)
- `.dockerignore` admits only `config/`; everything else (`versions.json`, `tests/`, docs) stays out of the build context
- All development happens on the `main` branch — no per-version branches needed
