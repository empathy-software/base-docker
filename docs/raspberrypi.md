
Base Docker on Raspberry Pi
===

64-bit Raspberry Pi OS is supported (Pi 4 with 4GB+ RAM recommended). Day-to-day DX is still **bdcli**; Base Docker selects ARM64 images where appropriate.

1. Install Docker, Python 3, and the usual bdcli prerequisites on the Pi (same idea as a Linux workstation).
2. Install [bdcli](https://github.com/mikejw/bdcli/releases) (Linux binary).
3. Run `bdcli init` (and `boot` / `qs` as needed). See the [bdcli README](/docs/bdcli/README.md).

You do not need a separate “Pi-only” Ansible workflow anymore. Architecture handling lives in the Base Docker stack that bdcli invokes.


Legacy note
---

Older docs had you clone Base Docker and run `ansible-playbook` with `-e "arch=pi"` by hand. Prefer `bdcli` instead.
