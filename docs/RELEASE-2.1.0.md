# Base Docker 2.1.0

Release notes for developers upgrading from **2.0.x** (`v2.0.4` / undocumented patch after 2.0.3).

## Highlights

- **FrankenPHP** is the default local app image
- **Multi-file Compose**: base stack + optional project `docker-compose.partial.yml`
- **Caddy** proxy installs from GitHub releases; optional **HTTP basic auth**
- **Playwright MCP** container for LLM-driven browsing of the local site
- **Bootstrap 5** quickstart / blog theming improvements
- **Test / PaaS**: Jenkins + Tailscale hardening, optional **AWS CloudFormation** substrate

## Local developers

1. Pull `develop` (or the `v2.1.0` tag once cut) and re-run galaxy/role install if needed (`./ansible-install.sh`).
2. Regenerate Compose (`boot` / your usual Ansible entry) so `docker-compose.yml` picks up FrankenPHP and Playwright MCP.
3. If the project ships a partial, ensure it is named `docker-compose.partial.yml` and is applied with `-f` alongside the base file (Ansible does this when the file exists).
4. Projects that **omit** `db` / tooling services in the partial no longer fail on database wait / tooling tasks.
5. On multi-user machines, expect named volumes and corrected host UID/GID injection — recreate containers if file ownership looks wrong after upgrade.
6. Optional: Vagrant Fish provisioning via `dev/vagrant_fish.yml`.

## Proxy / deploy

- Caddy is installed from the **GitHub release** asset (not apt) so expired packaging keys cannot block deploys.
- HTTP basic auth is available via Caddyfile templating and related vault/keys — only enable when you set the auth values.

## Quickstarts

- App containers default to **FrankenPHP** (`franken-dev-wnode`); ARM64 is auto-selected where appropriate (Pi / `use_arch=pi`).
- Bootstrap 5 / elib-cms quickstart paths were refactored — re-run quickstart only on new scaffolds, or diff your project against the updated templates if you maintain a fork.

## Test environment / AWS

- Jenkins init waits for plugins and seed script approvals; jobs with no status are skipped so init can finish.
- Tailscale on the proxy supports a configurable host username and pins the service hostname to the test server hostname where configured.
- New optional path: `infra/aws` CloudFormation stack + `fetch-keypair.sh` for PEM material. This does **not** replace existing click-ops instances; see `infra/aws/README.md`.
- Test Compose includes a **global MySQL** service — avoid generic/colliding database names (boot guards against that).

## Migration checklist

- [ ] Regenerate local `docker-compose.yml` from templates
- [ ] Confirm project `docker-compose.partial.yml` still composes cleanly with the base file
- [ ] Recreate app containers if still on the pre-FrankenPHP image
- [ ] Recreate volumes only if UID/GID / named-volume migration leaves bad ownership
- [ ] Proxy hosts: re-run Caddy install play if apt-based Caddy previously failed
- [ ] Test/PaaS operators: read `infra/aws/README.md` before creating a new stack

## Upgrade

```bash
cd ~/.local/share/base-docker   # or your clone
git fetch --tags
git checkout v2.1.0             # after the tag exists
./ansible-install.sh            # if roles/collections changed
# then boot / partials as usual for your project
```
