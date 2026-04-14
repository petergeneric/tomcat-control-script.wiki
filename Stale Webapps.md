# Stale Webapps

Tomcat deploys a `.war` file by extracting it into a matching folder under `webapps/`. If you later replace the `.war` with a newer version, Tomcat's auto-deploy normally notices and redeploys — but only while it's running and only if auto-deploy is enabled. When Tomcat is stopped, or on hosts where auto-deploy has been turned off, the old extracted folder silently wins and your newer `.war` has no effect.

The scripts call a webapp **stale** when its `.war` file is newer than its extracted folder. Stale webapps are handled automatically every time you `start` a domain, and can also be inspected or re-deployed manually.

## The definition

A webapp `foo` in domain `main` is stale iff:

- `main/webapps/foo.war` exists, **and**
- `main/webapps/foo/` exists, **and**
- the `.war`'s mtime is newer than the folder's mtime (`test -nt`).

If the folder doesn't exist at all, it's not "stale" — it's new, and Tomcat will extract it on next start without any help.

## Automatic handling on start

When you run `domains start <name>` (or `restart`, `debug`, `jpda`), the domain script runs `redeploy-stale-webapps` before invoking `catalina.sh`. This:

1. Calls `list-stale-webapps` to get the stale set.
2. For each stale webapp:
   - **If the domain is stopped**, removes the `webapps/<name>/` folder. Tomcat will re-extract from the `.war` when it boots.
   - **If the domain is running** (which happens during a `restart`), touches `webapps/<name>.war` to bump its mtime. Tomcat's auto-deploy will re-extract it on the next scan.

Either way, the outcome is that the new `.war` wins by the time the domain finishes starting.

## Manual commands

These are all per-domain — call them through `domains <command> <name>` or directly through `bin/domain -n <name> -c <command>`.

### `list-stale-webapps`

Prints one stale webapp name per line. Safe to run on a running or stopped domain.

```bash
domains list-stale-webapps main
```

### `stat-stale-webapps`

Prints the stale webapps along with the mtimes of the `.war` and the extracted folder, so you can see which is newer and by how much.

```bash
domains stat-stale-webapps main
```

> **Note:** this command also touches each stale `.war` as it runs, which will cause the next `list-stale-webapps` to still report the same webapps as stale until you redeploy — see [[#Known issues]].

### `redeploy-stale-webapps`

Runs the stale-handling logic described in [[#Automatic handling on start]] as a standalone operation. Useful if you want to force a redeploy without restarting the domain:

```bash
domains redeploy-stale-webapps main
```

If the domain is running, this just touches the `.war` files and Tomcat's auto-deploy picks them up within a few seconds. If the domain is stopped, it deletes the extracted folders so they'll be re-extracted on next start.

## Why not just always touch?

For a running domain, touching is enough. For a stopped domain, touching doesn't help — Tomcat isn't watching — so the folder has to be physically removed. The scripts pick the right strategy automatically based on whether a live PID is found.

## Known issues

- `stat-stale-webapps` touches `.war` files as a side effect, which is almost certainly a bug. Use `list-stale-webapps` when you want a read-only check.
- The staleness test is `test -nt`, a simple mtime comparison. If you copy in a `.war` with `cp -p` (preserve timestamps) from an older source, it may register as *older* than the already-extracted folder and be skipped. Either use `cp` without `-p` or `touch` the `.war` after copying.
