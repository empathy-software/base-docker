
# Changelog


## [2.1.2] - 2026-12-27

### Fixed

- Stop exporting `UID` into Ansible task environments. `bash`/`sh` treat `UID` as readonly, so local boot failed with `UID: readonly variable` before Compose started. Host UID/GID still go into the project `.env`, and every Compose call reads that file.


## [2.1.1] - 2026-12-18

### Changed

- Documentation now treats **bdcli** as the universal DX entrypoint; README / Windows / Raspberry Pi guides redirect to bdcli instead of hand-run Ansible or legacy Vagrant
- On-site `/docs/...` cross-links for navigation from this site

### Notes

- Docs-only patch. Substrate behaviour unchanged from **2.1.0** — see `docs/RELEASE-2.1.0.md` for upgrade notes


## [2.1.0] - 2026-12-18

### Added

- FrankenPHP as the default app container image (`franken-dev-wnode`), including quickstart support
- Multiple Compose files pattern: base `docker-compose.yml` plus optional project `docker-compose.partial.yml`
- Caddy reverse-proxy install from GitHub releases (avoids expired apt-key failures) with optional HTTP basic auth
- Playwright MCP container on the local stack so an LLM can open and drive the dev site; boot ensures `/tmp/playwright-mcp` is writable
- Bootstrap 5 quickstart / theming path for Empathy blog and related templates
- Optional Fish shell provisioning for Vagrant
- ARM64 auto-detection for Pi / Apple Silicon image selection
- Test / PaaS track: Jenkins init hardening (plugin wait, script approvals, skip jobs with no status), Tailscale on proxy with configurable host username and hostname pinning
- AWS CloudFormation substrate (`infra/aws`) for proxy + test hosts, plus `fetch-keypair.sh` for PEM retrieval into Ansible vault
- Global MySQL service on the test Compose stack
- Named Docker volumes and clearer docker-user / host UID·GID handling for multi-user machines

### Changed

- Partials templating cleaned up around the multi-file Compose workflow
- elib-cms quickstart refactor and Remix/FE boot build fixes (including Vagrant `node_modules` edge cases)
- bdcli install path supports pre-release downloads; SSH/bdcli setup simplified
- System-wide container stop and git `safe.directory` / config handling for multi-user hosts
- Test host sizing notes / free-tier-oriented instance choice (4 GiB)

### Fixed

- Skip database wait and tooling commands when a project partial removes those services
- Cache host wiring across partials
- Compose host UID/GID handling in Ansible
- Nginx / synced-folder / Windows Vagrant fixes
- Prevent generic default database names
- Smarter hostname regex so Tailscale-like suffixes do not break host parsing
- Env-file handling that could leave Remix restarting incorrectly
- Assorted FE quickstart polish (lightbox, preview, blog accents, footer)

### Notes

- Changelog was missing **2.0.4** (roles-only tag); that release is recorded below for continuity
- See `docs/RELEASE-2.1.0.md` for upgrade and migration notes


## [2.0.4] - 2025-09-12

### Fixed

- Ensure VMs have correct hosts file entries
- Always get latest `bdcli` on provision
- Vagrant roles dependency pin


## [2.0.3] - 2025-09-10

### Fixed

- Ensure file sync mount on `control` VM
- Use correct remote compose dir on `node` VM
- Use correct locations for partials templating
- Install unzip to `node` VM
- More misc Vagrant fixes


## [2.0.2] - 2025-09-10

### Fixed

- Vagrant fixes, specicially for running on Windows
- Ensure bdcli is installed to VirtualBox `control` VM


## [2.0.1] - 2025-07-10

### Fixed

- Add default BDCLI host keys


## [2.0.0] - 2025-07-04

### Changed

- Restructure/refactor


## [1.6.0] - 2025-07-03

### Added

- Create default BDCLI secrets keys


## [1.5.3] - 2025-06-20

### Fixed

- Expose memcache port


## [1.5.2] - 2025-06-07

### Fixed

- Improve config loading in ELib CMS React files


## [1.5.1] - 2025-06-07

### Fixed

- Create React Router server directory for ELib CMS quickstart


## [1.5.0] - 2025-06-06

### Changed

- Create nginx config file automatically (symlink) based on active host name


## [1.4.0] - 2025-05-28

### Changed

- Update lib versions
- Update to Docker PHP 8.4 app container

### Fixed

- Remove orphan containers on boot


## [1.3.0] - 2025-05-23

### Changed

- Update lib versions


## [1.2.0] - 2025-05-22

### Added

- Create headless CMS with React Router container front-end with `elib-cms` quickstart


### Fixed

- Stop containers as first task before populating any `docker-compose.yml`
- Stop containers only when pre-existing `docker-compose.yml` file found


## [1.1.7] - 2025-05-19

### Fixed

- Update deps


## [1.1.6] - 2025-05-18

### Fixed

- Update deps


## [1.1.5] - 2025-05-16

### Fixed

- Add missing blog caching config


## [1.1.4] - 2025-04-30

### Fixed

- Refactor logging container fix


## [1.1.3] - 2025-04-30

### Fixed

- Fix ELib CMS quickstart database dump
- Update `README.md` to mention background image


## [1.1.2] - 2025-04-23

### Fixed

- Demonstrate dynamic sections with `ELib CMS` quickstart template
- Ensure thats logging container works as expected


## [1.1.1] - 2025-04-14

_See [`README.md#initialise-global-developer-flag`](README.md) for `developer` flag implications._ 

### Added

- Introduce new `base-docker.ini` flag: `developer`


## [1.0.1] - 2025-04-14

### Fixed

- Enable all `APCUDebug` flags as default
- Use current mainline development branch for `elib-cms` quickstart templating (`bootstrap4`)

