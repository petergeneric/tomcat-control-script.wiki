# Troubleshooting

Common errors you'll see from the scripts and what they mean.

## "No user configured in .../conf/user"

The required `conf/user` file is missing. See [[Installation step 4|Installation#Step 4 — write the required config files]].

```bash
echo tomcat | sudo tee /opt/tomcat/conf/user
```

## "No JVM configured in .../conf/java"

The required `conf/java` file is missing.

```bash
echo /usr/lib/jvm/default-java | sudo tee /opt/tomcat/conf/java
```

## "No distribution folder found in ..."

You haven't unpacked a Tomcat distribution into `LAUNCHER_ROOT/distribution/`. See [[Installation step 2|Installation#Step 2 — unpack the Tomcat distribution]]. The script exits with code 100 in this case.

## "No such domain: <name>"

Either the domain doesn't exist, or its `DOMAIN.txt` marker is missing. Check:

```bash
ls /opt/tomcat/<name>/DOMAIN.txt
domains list
```

If you have a folder but no `DOMAIN.txt`, the folder isn't recognised as a domain. Either re-create with `domains create`, or (if you know what you're doing) touch `DOMAIN.txt` by hand.

## "Not a local/remote domain name, domain attribute, or valid alias: <name>"

The [[name resolver|Name Resolution]] couldn't find the name. Things to check:

- Typo in the name — `domains list` shows every valid domain name.
- On a [[manager install|Manager and Managed Installs]] you usually need the scoped form (`<remote>:<domain>`). Bare names only work on standalone installs or where the manager's own local domain matches.
- If you're using an [[alias|Aliases]], check the file exists under `conf/alias/`.

## "This installation is managed by <path> - run there instead"

You're running a command on a [[managed install|Manager and Managed Installs]] that's only allowed on the manager. Only `log` and `tclog` are permitted locally on a managed install. For everything else, run the command on the manager identified in the error message, using a [[scoped name|Name Resolution#Scoped names]].

## "Remote name <alias> is already in use!"

You tried `domains manage <remote> <alias>` with an alias that already exists in `conf/remotes/`. Pick a different alias or remove the existing entry first.

## "Remote '<path>' is already managed by '<other>'!"

The remote install you're trying to manage has a `conf/managed-by` file pointing at a different manager. Either that's a genuine conflict (you have two managers fighting), or the remote was managed in the past and the file wasn't cleaned up. If you're sure it's stale:

```bash
sudo rm <remote>/conf/managed-by
```

Then retry `domains manage`.

## `domains start` appears to succeed but nothing is running

Check:

1. `domains status <name>` — does it report not-running?
2. `domains log <name>` — is there an error in `catalina.out`?
3. `domains pid <name>` — does the PID file resolve to a real process?
4. If you're using systemd, check `systemctl status tomcat@<name>.service` and `journalctl -u tomcat@<name>.service`.

A common cause is a port clash — the HTTP port is already taken by another process or another domain. `catalina.out` will show a `BindException`.

## "cannot use `readlink -f`" or similar on macOS

The scripts require GNU coreutils. On macOS, BSD `readlink` doesn't support `-f`. Install coreutils from Homebrew:

```bash
brew install coreutils
```

…and ensure the `g`-prefixed binaries are shimmed onto your `PATH` as their unprefixed names (`readlink`, `stat`, `cut`). Even with this, full support on macOS isn't guaranteed — the scripts are developed and tested on Linux.

## Permission denied / "Operation requires that we be tomcat user"

A command that requires privileged filesystem access (start, stop, delete, kill) tried to run as the wrong user. Check:

1. `whoami` — are you root, the tomcat user, or a third user?
2. `cat conf/allow-sudo` — if it says `no`, non-root users cannot auto-escalate. Either switch to the tomcat user manually, enable `allow-sudo`, or run as root.

## Systemd unit fails to start after reboot

If systemd restarts Tomcat and it immediately fails, check:

- `systemctl status tomcat@<name>.service` for the reason.
- `journalctl -u tomcat@<name>.service -n 200` for the last few hundred lines.
- The `PIDFile=` path — for manager installs this is the manager's `.pids/` folder, which must exist at boot. If you've just converted a standalone install to a manager, re-run `domains install-systemd` to rewrite the unit file with the new path.
- Whether the domain name contains `_`. Systemd unit instance names can't contain `:`, so [[the scripts mangle `:` → `_`|Systemd Integration#Unit name mangling]]. A local domain called `my_service` will collide with a scoped name that mangles to the same thing.

## Stale webapp keeps redeploying on every restart

Something is bumping the `.war` mtime repeatedly. Possible causes:

- You're calling `stat-stale-webapps` in a script. It touches the `.war` as a side effect — see [[Stale Webapps#Known issues]]. Use `list-stale-webapps` instead.
- Your deployment pipeline is `cp -p`-ing the same file each deploy. Preserve timestamps means the mtime never changes — Tomcat keeps thinking the old extracted folder is still current.

## "Cannot mkdir: .../.pids"

The `.pids/` folder couldn't be created. Usually a permissions problem:

- The directory isn't writable by the invoking user.
- On a [[manager|Manager and Managed Installs]] install the managed install is trying to write to the manager's `.pids/`, but the filesystem is read-only or the path doesn't exist. Manager installs should have `.pids/` created by `domains install-systemd`; run it there first.

## When in doubt

- Check `domains list` — does the script even see your domain?
- Check `domains pid <name>` — what PID does it think the domain is?
- Check the actual `.pids/` folder — does the file exist? Does it contain a live PID?
- Check `ps -u tomcat -f | grep java` — are the JVMs actually alive?

Most failures fall out of a mismatch between these four sources of truth.
