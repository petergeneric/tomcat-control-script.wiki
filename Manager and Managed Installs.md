# Manager and Managed Installs

A single `domains` install can act as a **manager** for other installs on other hosts, letting you control an entire Tomcat fleet from one place. This page explains what that means, how to set it up, and the rules that follow once you do.

## The concept

- A **standalone** install has no `conf/remotes/` and no `conf/managed-by`. It runs its own domains and is unaware of any other install. Domains are referred to by bare name.
- A **manager** install has one or more `conf/remotes/<alias>` symlinks pointing at other installs' launcher roots. It has a `conf/name` (defaulting to `domparent`), and its `domains list` reports **every** domain — local or remote — with a scope prefix of the form `<installation-name>:<domain-name>`.
- A **managed** install has `conf/managed-by` containing the absolute path of its manager. Most `domains` subcommands refuse to run locally — you must use the manager.

Manager and managed installs are paired. The pairing is persistent state on both sides of the relationship (a symlink on the manager, a file on the managed install), and is created and destroyed by the `domains manage` command rather than by editing files.

## Prerequisites

Both installs must be accessible to the same unix user on the same host. This design does **not** use SSH — the manager invokes the managed install's `bin/domain` script by absolute path. Use it for:

- Multiple installs on one host that logically belong to different teams or release trains.
- A shared filesystem (NFS, etc.) where the manager host can see the managed install's directory.
- Containerised setups where both installs are on mounted volumes in the same container.

## Setting it up

From the machine you want to be the **manager**:

```bash
# From the manager's launcher root
domains manage /srv/web-fleet/web01 web01
```

This does two things:

1. Creates `conf/remotes/web01` as a symlink to `/srv/web-fleet/web01` on the manager side.
2. Writes the absolute path of the manager to `conf/managed-by` on the managed side.

The alias (`web01` in the example) is how the manager refers to the remote from now on. If you omit the alias and the remote has a `conf/name` set, that name is used:

```bash
domains manage /srv/web-fleet/web01        # picks up name from remote's conf/name
```

`manage` refuses to proceed if:

- The remote is already managed by someone else (`conf/managed-by` on the far side already exists).
- The alias you asked for is already in use (`conf/remotes/<alias>` exists on the manager).

## What changes once an install becomes a manager

**Name reporting.** `domains list` on a manager always prefixes every entry with the installation name, **even for its own local domains**. If the manager has a local `auth` domain and a `conf/name` of `hq`, it will appear as `hq:auth`. This makes bare names ambiguous — always use scoped names on a manager.

**Name resolution.** [[Name resolution rules|Name Resolution]] still work, but tokens like `all`, `running`, and `stopped` now cover every remote too. `local` selects bare names only (on a manager that's an empty set); `remote` selects everything with a scope prefix.

**PID files.** PID files for every domain — local and remote — live under the **manager's** `.pids/`. This is so systemd's `PIDFile=` directive (which is absolute) keeps pointing at the same path regardless of which install's `bin/domain` is invoked. Filenames use `_` instead of `:` to match the [[unit name mangling|Systemd Integration]].

## What changes once an install becomes managed

**Most commands are refused locally.** Running `domains start core` on a managed install fails with:

```
This installation is managed by domains script in /path/to/manager - run there instead
(N.B. you may need to use scoped domain names)
```

The only commands still permitted are `log` and `tclog`, as a convenience so you can tail catalina.out without having to jump through the manager.

**Cron and systemd installation are also refused**, with a clear error. Install them on the manager side — the manager's `install-cron` walks its remotes and sets up per-remote cron entries.

**Name auto-discovery.** The first time `domains` runs on a managed install, if `conf/name` isn't already set, it walks the manager's `conf/remotes/` looking for a symlink that points back at itself. If it finds one, it adopts that alias as its own name and writes it to `conf/name` for future use. If it can't find one, it falls back to `unknown`.

## The `domains manage` command

```
domains manage <remote_launcher_root> [<alias>]
```

- `<remote_launcher_root>` — absolute path to the managed install's root. Must contain `bin/domain`.
- `<alias>` — the name this install will use to refer to the remote. Optional if the remote has a `conf/name` set, in which case that name is used.

## The `domains name` command

```
domains name               # print the current installation name
domains name <new-name>    # set the installation name
```

Use this to rename an install. On a manager, it renames the manager itself (and the scope prefix used by its local domains). On a managed install, it renames the local view — but the **manager** continues to refer to the remote by whatever alias was used in `conf/remotes/`, which is independent.

## Unmanaging

There is no `unmanage` command. To undo a `manage` operation:

1. Make sure no domains are running on the managed install (stop them from the manager).
2. On the manager: `rm conf/remotes/<alias>` — but first consider whether any systemd units or cron entries refer to the scoped names. You'll need to clean those up too (`systemctl disable tomcat@<alias>_<domain>` and remove `/etc/cron.d/tomcat-<alias>`).
3. On the managed install: `rm conf/managed-by`.

The order matters: removing `conf/remotes/<alias>` first means the manager no longer sees those domains, then removing `conf/managed-by` restores local control.

## Cross-references

- [[Name Resolution]] — how scoped names and special tokens interact with management
- [[Systemd Integration]] — unit name mangling and PID file paths are closely tied to the manager relationship
- [[Cron Setup]] — the manager handles cron for itself and every remote
