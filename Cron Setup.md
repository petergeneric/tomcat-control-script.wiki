# Cron Setup

`domains install-cron` installs `/etc/cron.d` entries that run nightly and weekly maintenance scripts. The maintenance scripts themselves are **user-provided** — the control script just wires up the cron entries.

## What `install-cron` writes

Running

```bash
sudo domains install-cron
```

creates `/etc/cron.d/tomcat` with roughly this content:

```
SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=
# m   h   dom mon dow   user       command
55   23   *   *   *     tomcat     "<LAUNCHER_ROOT>/bin/nightly.sh" "by nightly /etc/cron.d job"
0    3    7   *   *     tomcat     "<LAUNCHER_ROOT>/bin/weekly.sh"  "by weekly /etc/cron.d job"
30   23   *   *   *     root       chown -R "tomcat:tomcat" "<LAUNCHER_ROOT>"
```

There are three jobs:

1. **`nightly.sh`** at 23:55 every day, running as the tomcat user. You supply this script.
2. **`weekly.sh`** at 03:00 on the 7th of each month, running as the tomcat user. You supply this script.
3. **`chown`** at 23:30 every day, running as root. This is a safety net — if any file in the launcher root has ended up owned by the wrong user (e.g. because someone edited as root), this normalises ownership.

The 23:30 chown runs *before* the 23:55 nightly on purpose: ownership is fixed up, then the maintenance script runs as the tomcat user and doesn't hit permission surprises.

## You must provide nightly.sh and weekly.sh

`install-cron` does **not** create these scripts. If they don't exist, cron will run them every night anyway and produce "No such file or directory" errors. Create at least a stub before installing:

```bash
sudo -u tomcat tee /opt/tomcat/bin/nightly.sh >/dev/null <<'EOF'
#!/bin/bash
# Nightly Tomcat maintenance. $1 is a human-readable trigger label.
echo "[$(date)] nightly run: $*"
EOF
sudo -u tomcat chmod +x /opt/tomcat/bin/nightly.sh

# Likewise for weekly.sh
```

Typical things to put in `nightly.sh`:

- Rotate and compress `catalina.out` (unless you're using [[`bin/rotatelog`|Rotating catalina.out]]).
- Prune old files from each domain's `logs/` and `work/`.
- Check disk usage.

Typical things to put in `weekly.sh`:

- Heavier cleanup (e.g. old heap dumps).
- Dependency audit, backup verification.

The scripts are invoked with a single argument describing the trigger — `"by nightly /etc/cron.d job"` or `"by weekly /etc/cron.d job"`. You can reuse the same scripts for ad-hoc invocations with a different trigger string for easier log filtering.

## On a manager install

If this is a [[manager install|Manager and Managed Installs]] with remotes, `install-cron` also writes a per-remote cron file for each entry in `conf/remotes/`:

```
/etc/cron.d/tomcat-<alias>
```

Each remote gets its own nightly/weekly/chown entries, invoking the remote's own `bin/nightly.sh` and `bin/weekly.sh` by absolute path. You must provide these scripts inside each remote's launcher root — the manager doesn't carry copies of them.

**Managed installs refuse `install-cron`.** Running it on a managed install dies with:

```
This tomcat install is managed by <path>, which manages global cron!
```

Run it on the manager instead.

## Removing the cron entries

There is no `uninstall-cron` command. Remove them by hand:

```bash
sudo rm /etc/cron.d/tomcat
sudo rm /etc/cron.d/tomcat-*     # if you had remotes
```

## Why `/etc/cron.d` and not `crontab -e`?

`/etc/cron.d/tomcat` is a drop-in file managed by the scripts. It doesn't clobber per-user crontabs, it's easy to version-control, and it survives user changes. The scripts always overwrite the whole file on `install-cron`, so if you hand-edit it your changes will be lost on the next install. Put customisations in `nightly.sh` / `weekly.sh` instead.
