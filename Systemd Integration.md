# Systemd Integration

`domains` can install itself as a systemd template unit so that each domain becomes a proper `tomcat@<domain>.service` that starts on boot, restarts on failure, and integrates with `systemctl status` and `journalctl`. This page explains what `install-systemd` actually does, how commands are rerouted once systemd is in charge, and the quirks you need to know about unit naming.

## Installing

From the launcher root (must be a standalone install or a [[manager|Manager and Managed Installs]] — managed installs refuse this command and tell you to run it from the manager):

```bash
sudo domains install-systemd
```

This does the following, in order:

1. **Kills every running domain.** Systemd needs to own the processes from this point forward, so any domain started the old way must be stopped first.
2. **Creates `.pids/` if missing**, and adds it to `.gitignore` if one exists.
3. **Writes `/etc/systemd/system/tomcat@.service`**, overwriting any previous version (a warning is printed if it's overwriting). See [below](#the-unit-file) for the contents.
4. **`systemctl daemon-reload`** so the new unit is picked up.
5. **Enables a unit for every known domain** — `systemctl enable tomcat@<mangled-name>.service`.
6. **Creates the marker file** `conf/systemd`. Its presence is how the scripts decide to reroute future commands through systemctl.

## The unit file

```ini
[Unit]
Description=%i tomcat domain
After=syslog.target network.target

[Service]
Type=forking
Restart=on-failure
ExecStart=<LAUNCHER_ROOT>/bin/domains start %i
ExecStop=<LAUNCHER_ROOT>/bin/domains stop %i
ExecReload=<LAUNCHER_ROOT>/bin/domains restart %i
PIDFile=<LAUNCHER_ROOT>/.pids/%i
Environment=IN_SYSTEMD_UNIT_CTX=1
User=<CATALINA_USER>
Group=<CATALINA_USER>

[Install]
WantedBy=multi-user.target
```

Key points:

- `Type=forking` — `catalina.sh start` double-forks, which is what Tomcat does.
- `PIDFile` must match where `bin/domain` writes the PID. For [[manager installs|Manager and Managed Installs]] this is always under the manager's `.pids/`, which is what the `install-systemd` command assumes.
- `Environment=IN_SYSTEMD_UNIT_CTX=1` — this flag tells the scripts that they are already inside a systemd unit and should **not** reroute back through `systemctl` (which would cause infinite recursion). See [Command rerouting](#command-rerouting).
- `Restart=on-failure` means a crashed Tomcat gets restarted automatically. Clean `stop` actions do not trigger a restart.

To model inter-service dependencies (e.g. "auth must start before orders"), copy the template unit to a renamed concrete unit and edit the `Requires=` / `After=` lines. Overwriting the template is wiped on every `install-systemd`, so keep customisations in a copy.

## Command rerouting

Once `conf/systemd` exists, running `domains start|stop|kill|restart|status <name>` no longer invokes `catalina.sh` directly. Instead, the wrapper rewrites the action as a `systemctl` call:

| `domains` action | Rerouted as |
| --- | --- |
| `start`   | `sudo systemctl start   tomcat@<mangled>.service` |
| `stop`    | `sudo systemctl stop    tomcat@<mangled>.service` |
| `restart` | `sudo systemctl restart tomcat@<mangled>.service` |
| `kill`    | `sudo systemctl kill    tomcat@<mangled>.service` |
| `status`  | `systemctl status tomcat@<mangled>.service` (trimmed) |
| `full-status` / `systemd-status` | `systemctl status tomcat@<mangled>.service` (full output) |

Inside a systemd unit, `IN_SYSTEMD_UNIT_CTX=1` is set by the `Environment=` directive, which disables this rewriting — so the `ExecStart` invocation runs `catalina.sh` normally without recursing.

**Commands that are not rerouted** still go straight through to `bin/domain`: `log`, `tclog`, `pid`, `stacktrace`, `heap`, `histo`, `configtest`, `list-stale-webapps`, `redeploy-stale-webapps`, etc. These don't manage process lifecycle, so systemd doesn't need to know about them.

## Unit name mangling

Systemd unit instance names **cannot contain `:`** (it's the template separator). On a manager install every domain has a [[scoped name|Name Resolution]] like `web01:main`, which is translated to `tomcat@web01_main.service` for systemd purposes. The rules are simple:

- `:` → `_` when mangling a scoped name to a unit name.
- When resolving a name that contains `_` and doesn't match anything, the resolver retries with `_` → `:`. See [[the resolver's fallback rule|Name Resolution#Systemd underscore fallback]].

This means you can use either form at the command line:

```bash
systemctl start tomcat@web01_main.service    # systemd-native
domains start web01:main                     # script-native, equivalent
domains start web01_main                     # also works (resolved via fallback)
```

The PID file path follows the same mangling — it's stored at `.pids/web01_main`, matching `PIDFile=` in the unit file.

**Caveat:** because of this mangling, a local domain whose name legitimately contains `_` can collide with a scoped name that mangles to the same string. On a manager install, avoid naming local domains with underscores if you have remote domains that might share the suffix.

## Disabling systemd mode

There is no `uninstall-systemd` command. To revert:

1. Stop and disable every unit: `sudo systemctl disable --now tomcat@<domain>.service` for each.
2. Remove the template unit: `sudo rm /etc/systemd/system/tomcat@.service && sudo systemctl daemon-reload`.
3. Remove the marker: `sudo rm <LAUNCHER_ROOT>/conf/systemd`.

Once the marker is gone, `domains` commands stop rerouting through systemctl and go back to invoking `catalina.sh` directly.
