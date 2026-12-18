
Base Docker
===

What this is
---

The Docker / Ansible substrate for working on one or more [Empathy](https://github.com/mikejw/empathy) apps: local Compose stacks, quickstarts, proxy/test deploys, and optional AWS platform pieces.

**Day-to-day DX is [bdcli](/docs/bdcli/README.md).** Install and use that CLI for init, boot, switch, quickstart, deploy, secrets, and platform commands. You should not need to run Ansible playbooks by hand for normal development.

Base Docker still provides the playbooks, images, and config layout that bdcli drives. Dependencies (Python 3, virtualenv, Ansible, Docker; AWS CLI for platform commands) are installed through `bdcli init` on a new machine.


Getting started
---

1. Install [bdcli](https://github.com/mikejw/bdcli/releases) for your platform.
2. Follow the [bdcli README](/docs/bdcli/README.md) for first-time setup (`bdcli init`, then `boot` / `qs` / `switch` as needed).
3. On Windows, use the [bdcli Windows setup guide](/docs/bdcli/docs/windows.md) (WSL 2 + Ubuntu + Docker). Do not use the old Vagrant path documented in earlier Base Docker releases.


Docs in this repo
---

| Doc | Status |
|---|---|
| [Release 2.1.0 notes](/docs/base-docker/docs/RELEASE-2.1.0.md) | Current — upgrade notes for the Base Docker substrate |
| [Windows](/docs/base-docker/docs/windows.md) | Points at bdcli; legacy Vagrant instructions removed |
| [Raspberry Pi](/docs/base-docker/docs/raspberrypi.md) | Points at bdcli; ARM64 is handled by the stack under the hood |

Command reference, site secrets, and Windows install steps live in the **[bdcli docs](/docs/bdcli/README.md)**, not here.


Licence
---

MIT. See [LICENSE](./LICENSE).


Caveats
---

The default `app` container caches `config.yml` and DI `services.php` via APCu. After changing those files, clear the cache or restart the app container:

<pre><code class="language-bash">bdcli cc
# or
docker restart app
</code></pre>

If Ansible cannot reach Docker Desktop on macOS:

<pre><code class="language-bash">sudo ln -s "$HOME/.docker/run/docker.sock" /var/run/docker.sock
</code></pre>
