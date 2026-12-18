
Base Docker on Windows
===

Use **bdcli**, not the old Vagrant / VirtualBox control+node setup.

Windows support runs through **WSL 2, Ubuntu, and Docker**. Install the Linux bdcli binary inside Ubuntu and drive Base Docker from there.

Follow the current guide:

- [bdcli Windows setup](/docs/bdcli/docs/windows.md)

After that, all normal DX is the same as on macOS/Linux: `bdcli init`, `boot`, `switch`, `qs`, and so on. See the [bdcli README](/docs/bdcli/README.md).


Legacy note
---

Earlier Base Docker docs described a Vagrant `control` / `node` pair and hand-run Ansible with `variable_host=node`. That path is obsolete. Do not use it for new machines.
