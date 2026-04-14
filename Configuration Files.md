# Configuration Files

Everything under `LAUNCHER_ROOT/conf/` controls how the scripts behave. Most entries are plain text files — typically a single line, sometimes empty (used as a marker). This page is a reference for every entry.

## Required

### `conf/user`

The unix user that Tomcat runs as. When invoked by another account the scripts try to `sudo -u <user>` to this account before doing anything privileged. Example:

```
tomcat
```

### `conf/java`

The `JAVA_HOME` directory. The scripts set `JAVA_HOME` to this value before invoking `catalina.sh`. Example:

```
/usr/lib/jvm/java-17-openjdk-amd64
```

## Optional

### `conf/name`

A short, human-readable name for this installation. Used as the scope prefix in [[scoped names|Name Resolution]] (e.g. `web01:core`).

- **Unset, non-manager install**: domains are referred to by bare name.
- **Unset, manager install**: defaults to `domparent`.
- **Unset, managed install**: the first `domains` run auto-discovers the name by finding itself in the manager's `conf/remotes/` and writes it here.

Set it explicitly with `domains name <new-name>`. See [[Manager and Managed Installs]].

### `conf/managed-by`

Absolute path to the managing install's launcher root. Written automatically by `domains manage` on the managed side. Its presence means:

- PID files live in the manager's `.pids/` folder, not the local one.
- Most `domains` commands are refused locally — you must run them from the manager.
- `domains log` and `domains tclog` are the only commands still permitted locally, as a convenience for tailing logs on the box.

You generally should not touch this file by hand. To unmanage an install, delete this file and also delete the matching `conf/remotes/<alias>` on the manager.

### `conf/allow-sudo`

Controls whether non-root invocations escalate to the tomcat user. Accepted values:

- `yes`, `true`, `1` — sudo to `$CATALINA_USER` for every invocation.
- `no`, `false`, `0` — never sudo. Commands that require the tomcat user will fail with a clear error. Useful when the operator has no sudo access and only needs read-only commands.

If the file is absent entirely, the behaviour is **no sudo** (same as `no`), which is usually fine for developer workstations. Root invocations always sudo to the tomcat user regardless of this setting.

### `conf/rotatelog`

If set to `yes`/`true`/`1`, `catalina.out` is piped through `bin/rotatelog` (which you must supply). See [[Rotating catalina.out]] for details. If set to `no`/`false`/`0` or the file is absent, Tomcat writes `catalina.out` itself.

### `conf/systemd`

Marker file (content is ignored). Its presence tells the scripts that systemd is in charge, and that `start`/`stop`/`kill`/`restart`/`status` commands should be rerouted through `systemctl` instead of calling `catalina.sh` directly. Created by `domains install-systemd`; see [[Systemd Integration]].

### `conf/alias/<name>`

User-defined alias. Each file under `conf/alias/` is named after the alias and contains a comma- or space-separated list of other names (domain names, other aliases, special tokens). See [[Aliases]].

Example — `conf/alias/core`:
```
auth,main,db
```

### `conf/remotes/<alias>`

Symlink to another launcher root. Its presence makes this install a [[manager|Manager and Managed Installs]] of that remote install. Written automatically by `domains manage <remote_root> [alias]`.

Do not create these by hand — the `manage` command also writes `conf/managed-by` on the far side, which is the other half of the pairing.

## Summary table

| File | Kind | Required | Purpose |
| --- | --- | --- | --- |
| `conf/user` | text | yes | Unix user for Tomcat |
| `conf/java` | text | yes | `JAVA_HOME` |
| `conf/name` | text | no | Installation name |
| `conf/managed-by` | text (path) | no (auto) | This install is managed |
| `conf/allow-sudo` | text (yes/no) | no | Sudo behaviour for non-root |
| `conf/rotatelog` | text (yes/no) | no | External log rotation |
| `conf/systemd` | marker | no (auto) | Systemd mode enabled |
| `conf/alias/<name>` | text | no | Alias definition |
| `conf/remotes/<alias>` | symlink | no (auto) | Managed remote install |
