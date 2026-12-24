# BonsaiPress

[![BonsaiPress — The CMS your AI assistant actually understands](https://www.agundur.de/_resources/pictures/BonsaiPress_LLM.png)](https://www.agundur.de/projects/bonsaipress.html)

**The CMS your AI assistant actually understands.**

No database. No admin UI. Just files, Git, and a shell — exactly how AI works best.

If BonsaiPress helps you build or maintain a website, [support continued development through GitHub Sponsors](https://github.com/sponsors/Agundur-KDE).

## Why AI loves BonsaiPress

Most CMS systems hide their state behind admin panels, databases, and plugin systems. AI assistants can't see any of that. BonsaiPress is different:

- **Shell-native** — every operation runs via `bonsai` CLI. No clicking through menus.
- **Flat files** — content is XML + HTML. Your AI reads, writes, and understands it directly.
- **No hidden state** — no database, no plugin magic. What you see is what gets deployed.
- **Static output** — pure HTML, maximum AI crawler visibility (GEO-optimized by design)
- **Claude Code Skill** — structured instructions that make Claude instantly proficient with BonsaiPress ([get it here](https://www.agundur.de/claude-skills.html))

> Built for the shell. Built for AI.

## What it is

BonsaiPress is a PHP CMS that runs entirely without a database. Content lives in
files, structure lives in `site_structure.xml`, and deployment uploads only what
changed.

- **No database** — no MySQL, no migrations, no runtime dependencies
- **Static export** — generates pure HTML, blazing fast at runtime
- **Multi-client** — one CMS engine, unlimited client projects, switch in seconds
- **Hash-diff deploy** — only changed files are uploaded via FTPS
- **Server auto-init** — `bonsai deploy` creates `web/` and `include/` on Hetzner Managed automatically

## Requirements

- [Docker](https://www.docker.com/products/docker-desktop)
- Git

That's it.

## Quick start

```bash
git clone --recursive --shallow-submodules https://github.com/Agundur-KDE/BonsaiPress2.git
cd BonsaiPress2
./bonsai install    # makes 'bonsai' available system-wide (once)
eval "$(./bonsai shell-init)"  # activate in this terminal (Bash/Zsh)
bonsai start        # pulls images, starts Docker — demo on :8080
```

The recursive clone is needed only for local development. Release archives
(`.tgz`/source archives) use the prebuilt standalone Docker images and do not
need the Git submodule.

Open [http://localhost:8080](http://localhost:8080).

## Install

> Everything runs inside Docker — PHP, Apache, Composer dependencies, the Sass watcher. You don't need PHP, Composer, or Apache installed on your machine, only **Docker** and **Git**.

### Step by step

1. **Install Docker** — [Docker Desktop](https://www.docker.com/products/docker-desktop) (Mac/Windows) or Docker Engine + Compose plugin (Linux). Make sure it's actually running (`docker info` should not error).
2. **Install Git** if you don't have it already.
3. **Clone the repo:**
   ```bash
   git clone --recursive --shallow-submodules https://github.com/Agundur-KDE/BonsaiPress2.git
   cd BonsaiPress2
   ```
4. **Register the `bonsai` CLI on your PATH:**
   ```bash
   ./bonsai install
   ```
   This creates the default `~/.config/bonsai/config` with the public HTTPS
   starter template and symlinks `bonsai` into `~/.local/bin` or `~/bin` —
   whichever is already on your `PATH`. Existing legacy SSH configuration for
   the official template is migrated automatically. If neither directory is on
   your `PATH`, the command tells you and prints the manual symlink command to
   run instead.
   The installer also adds the project-switch integration to your Bash/Zsh
   startup file. Activate it in the current terminal:
   ```bash
   eval "$(./bonsai shell-init)"
   ```
   New terminals load it automatically. This is needed because a CLI subprocess
   cannot change the working directory of its parent shell.
5. **(Optional) Sanity-check your environment** before starting — catches Docker permission/proxy/port issues upfront:
   ```bash
   ./setup_test.sh
   ```
6. **Start the stack:**
   ```bash
   bonsai start
   ```
   First run pulls the `bonsaipress` and `bonsaipress-watcher` images from `ghcr.io/agundur-kde` (a few hundred MB) and boots three containers: CMS (`:8080`), Preview (`:8081`), Watcher (`:8001`).
7. **Open [http://localhost:8080](http://localhost:8080)** — you should see the demo project.
8. **Create your own project** (optional, once you're past the demo):
   ```bash
   bonsai new myclient
   ```
   If the template does not provide them, Bonsai adds the Bootstrap Sass starter
   and `config/bootstrap-version.txt`, so a fresh client is ready for
   `bonsai static` and Bootstrap version switching.
   Fill in `current/config/bonsai_config.php` with FTP credentials before deploying.

### Troubleshooting

Run the setup check first — it catches the most common blockers (Docker unreachable, missing `docker compose` plugin, malformed proxy env vars, ports already in use) before you go hunting manually:

```bash
./setup_test.sh
```

**`docker: command not found`**
Docker isn't installed, or your shell doesn't see it yet. Install Docker Desktop / Engine, then open a new terminal.

**`Docker is not running. Please start Docker Desktop.`**
Docker is installed but the daemon isn't reachable. Two different causes give the exact same message:

1. **Daemon actually not running.** Start it: Docker Desktop (Mac/Windows), or on Linux `sudo systemctl start docker`. Verify with `sudo systemctl status docker`.
2. **Daemon runs fine, but your user isn't in the `docker` group.** `bonsai` calls `docker info` *without* `sudo` — if that fails with a permission error on `/var/run/docker.sock` while `sudo docker info` works, this is it. Check with:
   ```bash
   docker info     # fails?
   groups          # is "docker" missing from the list?
   ```
   Fix:
   ```bash
   sudo usermod -aG docker $USER
   ```
   Then **log out and back in completely** — a new terminal alone is not enough, group membership is only picked up in a fresh login session. Quick test without re-login: `newgrp docker` in the current shell, then `docker info` again.

**`unknown shorthand flag: 'f' in -f`**
Docker's `compose` plugin isn't installed — `docker compose -f ...` fails to parse because `docker` doesn't recognize `compose` as a subcommand, and falls back to interpreting `-f` as an unknown global flag. Check with:
```bash
docker compose version
```
If that errors instead of printing a version, install the plugin (Debian/Ubuntu-based distros):
```bash
sudo apt update
sudo apt install docker-compose-plugin
```
If your distro's package is missing or too old, install Docker from [Docker's official apt repo](https://docs.docker.com/engine/install/) instead — distro-packaged Docker often ships without the Compose plugin.

If you only have the legacy standalone `docker-compose` (v1, with a hyphen — check with `docker-compose --version`) and no `docker-compose-plugin` package is available at all (e.g. no matching apt repo/PPA for your distro), install the v2 plugin manually — no PPA needed:
```bash
mkdir -p ~/.docker/cli-plugins/
curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 \
  -o ~/.docker/cli-plugins/docker-compose
chmod +x ~/.docker/cli-plugins/docker-compose
docker compose version
```

**`bonsai: command not found` after `./bonsai install`**
Your `PATH` doesn't include `~/.local/bin` or `~/bin`, so the installer couldn't place the symlink and printed a manual `ln -s` command instead — scroll up and run it, or add `~/.local/bin` to your `PATH` and re-run `./bonsai install`. Until then, keep invoking it as `./bonsai <command>` from the repo root.

**Port 8080 / 8081 / 8001 already in use**
Something else on your machine is bound to one of those ports. Stop it, or edit the port mappings in `compose.yml` (e.g. `"8080:80"` → `"9090:80"`).

**Permission denied on files under `clients/` or `current/`**
`bonsai` writes your host UID/GID into `.env` on every run so the container matches your user. If you ever ran the containers with plain `docker compose` (bypassing the `bonsai` wrapper), files may have been created as `root`. Fix with:
```bash
sudo chown -R $(id -u):$(id -g) clients/ current/
```
then always drive the stack via `bonsai ...`, not raw `docker compose`.

**Image pull fails / `unauthorized` from `ghcr.io`**
The images are public — a failed pull is usually a network issue or Docker Hub/GHCR rate limiting. Retry with `bonsai start`; if it persists, check `docker login ghcr.io` isn't caching bad credentials (`docker logout ghcr.io` and retry).

**Changes to content don't show up**
Static pages need an explicit rebuild — the CMS container doesn't auto-render:
```bash
bonsai static     # regenerate static HTML
```
Then check the **preview** on `:8081`, not `:8080` (`:8080` serves the live CMS, `:8081` serves the static build).

**Bootstrap version changes after starting Docker**
In source checkouts, `bonsai start` restores the version from
`current/config/bootstrap-version.txt` after initializing Git submodules.
`bonsai static` and `bonsai switch` also select that version. Missing tags are
fetched from the Bootstrap remote; an unavailable version or local Bootstrap
edits abort the command instead of silently compiling with different sources.
Standalone archives continue to use the Bootstrap sources baked into the image.

**PHP security update (24 December 2026, v2.0.14)**
The Dockerfile uses [PHP 8.4.29](https://www.php.net/releases/8_4_29.php),
released on 17 December 2026 with security fixes, including corrections to the
PHP Apache module. Both images also refresh Debian security packages, including
Apache 2.4.72, OpenSSL 3.5.10 and glibc 2.41-12+deb13u6 where installed.
CMS and Preview share this PHP image; the Python watcher contains no PHP.
Updating the host's PHP CLI does not update the containers.
Existing containers must be recreated with an updated image;
restarting an old container keeps its old PHP version. For a source checkout:
```bash
docker compose -f compose.dev.yml build --pull --no-cache cms watcher
docker compose -f compose.dev.yml up -d --no-deps cms preview watcher
docker compose -f compose.dev.yml exec -T cms php -v
docker compose -f compose.dev.yml exec -T preview php -v
```
Both version checks must report PHP 8.4.29 or newer within the 8.4 series.
For published installations, the updated CMS image must first be published to
GHCR; then run `bonsai update` and, if the stack was stopped, `bonsai start`.
This updates the local environment. PHP on the production host is managed separately.

**Container security update (15 November 2026, v2.0.11)**

Both images upgrade inherited Debian packages during builds, including Apache,
zlib, APT and Brotli security fixes where installed. The watcher uses Python
3.12.16, pip 26.2 and websockets 17.4 (GHSA-6m5v-9gmr-5665). Dart Sass remains
at 1.77.8; no SCSS migration is required. Publication always pulls base images.

For published installations, run `bonsai update` to pull the images (running
containers are recreated); use `bonsai start` if the stack was stopped.
For source checkouts, first pull the release changes, then run:

```bash
docker compose -f compose.dev.yml build --pull --no-cache cms watcher
docker compose -f compose.dev.yml up -d --no-deps cms preview watcher
```

The current Apache security package is `2.4.72-1~deb13u1` or newer on Debian 13.
These images are the local CMS/build environment; production hosting is managed
separately.

**`bonsai deploy` fails with an FTP/connection error**
Check `current/config/bonsai_config.php` for correct host/user/password. BonsaiPress uses explicit FTPS on port 21 — make sure your hosting firewall allows it and that you're not behind a proxy blocking outbound FTP.

**Still stuck?**
Run `bonsai status` for a quick health check, or [open an issue](https://github.com/Agundur-KDE/BonsaiPress2/issues) with the output of `docker compose -f compose.yml ps` and any error text.

**`network ... not found` while starting**
Docker can remove the project network while stopped Compose containers still
retain its old network ID. `bonsai start` detects this exact condition and
repairs it automatically. To trigger the same repair explicitly, run:
```bash
bonsai repair
```
This removes and recreates only the containers and networks belonging to the
BonsaiPress Compose project, then starts the stack again.

## Workflow

```bash
bonsai start                   # Docker up: CMS :8080, Preview :8081, Watcher :8001
bonsai stop                    # Docker down
bonsai repair                  # Repair stale Docker network state
bonsai status                  # Show status and URLs

bonsai new myclient            # New project from template, git-ready
bonsai new myclient <git-url>  # Same, with remote already configured
bonsai switch myclient         # Swap active project instantly
bonsai list                    # Show all projects

bonsai static                  # Generate static HTML into current/static/
bonsai deploy                  # Upload only changed files via FTPS
bonsai deploy -d               # Dry-run: show diff without uploading
```

## Apache security verification (28 November 2026)

The published CMS/Preview `latest` image was checked against
[CVE-2026-119618](https://security-tracker.debian.org/tracker/CVE-2026-119618).
It contains Debian's fixed `apache2` package `2.4.71-1~deb13u1`; HTTP/2 is
also not enabled. Existing installations still need `bonsai update` to pull
the current image and recreate running containers, followed by `bonsai start`
if the stack was stopped. An old local image is not updated by restarting it.

## Shell integration and upgrading existing installations

`bonsai install` also enables Bash/Zsh integration. Open a new terminal after
installing, or run `eval "$(bonsai shell-init)"` in an existing shell. After a
project switch, a shell inside `current/` re-enters that logical path so Git
commands and the prompt use the selected project immediately. Subdirectories
are preserved when present; otherwise the shell returns to `current/`.
Shells outside `current/` keep their working directory. The prompt hook also
handles `./bonsai switch` and switches made in another terminal.

Existing Git installations must update the CLI and run the installer again:

```bash
cd /path/to/BonsaiPress2
git pull --ff-only
./bonsai install
eval "$(./bonsai shell-init)"
```

For release archives, extract the complete new release (including `shell/`)
into your installation, preserving `clients/` and `current/`, then run the same
install and activation commands. Re-running the installer preserves existing
shell settings and does not duplicate its initialization line.

`bonsai update` updates Docker images only; it does not download CLI or shell
files. Rebuilding the Docker image alone cannot deliver this CLI fix.
Automatic integration supports Bash and Zsh. In other shells, re-enter
`current/` after switching; Bonsai prints the required `cd` command when it
detects a stale directory without active integration.

## Project structure

```
BonsaiPress2/
├── bonsai              ← CLI (start, stop, deploy, switch, ...)
├── cms/                ← CMS engine (generic, client-agnostic)
├── docker/             ← Dockerfiles and watcher
├── current/            ← symlink to active client project (not in git)
└── clients/            ← client projects, each a separate git repo (not in git)

current/  (a client project)
├── config/
│   ├── de/
│   │   ├── site_structure.xml   ← page tree
│   │   ├── contenfiles/         ← page content
│   │   ├── templates/           ← HTML templates
│   │   └── page_config/         ← per-page CSS/JS
│   ├── sass/
│   │   └── main.scss            ← compiled by watcher
│   └── bonsai_config.php        ← FTP, domain, CSS (gitignored — contains passwords)
└── static/
    └── _resources/              ← CSS, JS, images (committed)
```

## New client project

```bash
# `bonsai new` uses the public starter template automatically:
# https://github.com/Agundur-KDE/emptyContent
# No per-user configuration or GitHub SSH key is required.

# Optional: override the default template for your own setup
echo "BONSAI_TEMPLATE=https://github.com/yourorg/your-template.git" \
  >> ~/.config/bonsai/config

bonsai new myclient git@github.com:yourorg/myclient.git
```

BonsaiPress clones the template, strips the git history, wires up your remote,
and switches to the new project automatically.

After `bonsai new`, you'll see:

```
▶ Next steps:
  1. current/config/bonsai_config.php — fill in FTP credentials and domain
     ⚠  Contains passwords — already in .gitignore, never commit!
  2. bonsai static   — generate static HTML
  3. bonsai deploy   — deploy (creates web/ and include/ on server automatically)
  4. CI/CD optional: https://github.com/Agundur-KDE/ftp-hash-deploy-action
```

## Team workflow

Project configs are stored per-machine in `~/.config/bonsai/`. When you create
a new project and push it to GitHub, a colleague registers it on their machine:

```bash
bonsai add myclient git@github.com:yourorg/myclient.git
bonsai switch myclient   # clones on first switch
```

## Deploy

Add FTP credentials to `current/config/bonsai_config.php`, then:

```bash
bonsai static    # build
bonsai deploy    # upload changed files only
```

Uses explicit FTPS (port 21, cURL). No PHP ftp extension needed.
First deploy automatically creates `web/` and `include/` on Hetzner Managed servers.

## Running tests

```bash
composer install
./vendor/bin/phpunit
```

## Support

Found a bug or have a question? [Open an issue](https://github.com/Agundur-KDE/BonsaiPress2/issues) on GitHub.

## Credits

Based on [ecms3](https://sebastiany.net) by sebastiany.net.  
Rewritten and extended as BonsaiPress by [Agundur KDE](https://github.com/Agundur-KDE).

## License

MIT
