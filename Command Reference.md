# Command Reference

Complete reference for the two scripts. The one you usually want is `domains`; `domain` is the single-domain script that `domains` dispatches to under the hood.

Throughout this page, `<name>` means a single or comma-separated list of domain names, aliases, or [[special tokens|Name Resolution]]. Where it's optional, the default is `all`.

## `domains` — the multi-domain wrapper

### Lifecycle commands

These commands accept a `<name>` argument. If omitted, they default to `all`.

| Command | Action |
| --- | --- |
| `domains start [<name>]` | Start the matched domains. Kills any existing process first. |
| `domains stop [<name>]` | Request a clean Tomcat shutdown (via `catalina.sh stop`). |
| `domains stop-wait [<name>]` | Like `stop` but waits up to 5 minutes for shutdown. |
| `domains try-stop [<name>]` | Request shutdown with a 30 s wait, but don't fall back to kill. |
| `domains kill [<name>]` | SIGKILL the matched domains. |
| `domains restart [<name>]` | `stop` followed by `start`. |
| `domains debug [<name>]` | Start with debugging enabled. |
| `domains jpda [<name>]` | Start with JPDA remote debugging enabled. |
| `domains status [<name>]` | Print "running" or "not running" for each matched domain. |

When [[systemd mode|Systemd Integration]] is enabled, `start`/`stop`/`restart`/`kill`/`status` are automatically rerouted through `systemctl`.

### Log commands

| Command | Action |
| --- | --- |
| `domains log [<name>]` | `tail -f` the `catalina.out` of every matched domain, in parallel. |
| `domains tclog [<name>]` | Synonym for `log`. |
| `domains startlog [<name>]` | `start` followed by `log` — handy for watching a fresh startup. |

### Inspection commands

All of these act on the matched set and print per-domain output.

| Command | Action |
| --- | --- |
| `domains list [<name>]` | Print the resolved domain names. With no args, prints every domain. With a name expression, prints the resolved set — useful for testing a [[name pattern\|Name Resolution]]. |
| `domains pid [<name>]` | Print the PID of each matched domain, or `-1` if not running. |
| `domains folder [<name>]` | Print the filesystem folder for each matched domain. |
| `domains configtest [<name>]` | Run Tomcat's `configtest` (syntax check) for each matched domain. Refuses to run on a running domain. |

### Diagnostic commands

These produce JVM diagnostics against a running domain.

| Command | Action |
| --- | --- |
| `domains stacktrace <name>` | Send SIGQUIT to the JVM, which writes a thread dump to `catalina.out`. |
| `domains gc <name>` | Trigger a full GC via `jcmd <pid> GC.run`. |
| `domains heap <name>` | Print `jmap -heap` output (heap summary). |
| `domains histo <name>` | Print a histogram of all objects on the heap. |
| `domains histo:live <name>` | Same but only live (reachable) objects — triggers a GC first. |
| `domains dump:<opts> <name>` | Pass a custom `jmap -dump:<opts>` command, e.g. `dump:live,format=b,file=heap.bin`. |

### Top-level commands

These don't act on a name expression — they operate on the install as a whole.

| Command | Action |
| --- | --- |
| `domains create <name> --port <port>` | [[Create a new domain\|Creating a Domain]] with the given HTTP port. |
| `domains delete <name>` | Kill and remove a domain. No undo. |
| `domains name` | Print the current installation name (`conf/name`). |
| `domains name <new-name>` | Set the installation name. |
| `domains manage <remote_root> [<alias>]` | Register another install as a managed remote. See [[Manager and Managed Installs]]. |
| `domains install` | Symlink `bin/domains` as `/usr/bin/domains`. |
| `domains install-cron` | Install `/etc/cron.d/tomcat`. See [[Cron Setup]]. |
| `domains install-systemd` | Install the `tomcat@.service` systemd template. See [[Systemd Integration]]. |
| `domains relink` | Re-create symlinks from `shared/ext` into `distribution/lib` and every domain's `lib/`. Run after changing `shared/ext` or `setenv.sh`. |

`install-cron` is also accepted as `setup-cron` or `enable-cron`; `install-systemd` as `setup-systemd` or `enable-systemd`; `create` as `add`. These aliases exist for historical reasons.

### Stale webapps commands

| Command | Action |
| --- | --- |
| `domains list-stale-webapps [<name>]` | List webapps whose `.war` is newer than the extracted folder. |
| `domains stat-stale-webapps [<name>]` | Like list, with mtimes. |
| `domains redeploy-stale-webapps [<name>]` | Force a redeploy of stale webapps. |

See [[Stale Webapps]] for details.

---

## `domain` — the single-domain script

You rarely invoke this directly; `domains` dispatches to it for each resolved name. The full invocation is:

```
domain -n <domain-name> -c <command> [args]
```

- `-n | --name <name>` — domain name (bare, not scoped — the wrapper strips scopes before dispatching)
- `-c | --command <command>` — what to do

### Commands supported by `bin/domain`

Every command listed above that takes a `<name>` ends up dispatched to `bin/domain` with the matching `-c`, so the same vocabulary applies:

`start`, `stop`, `stop-wait`, `try-stop`, `kill`, `restart`, `debug`, `jpda`, `pid`, `status`, `tclog`, `lesslog` (`ll`), `logfile`, `delete`, `stacktrace`, `gc`, `heap`, `histo`, `histo:live`, `clstats`, `dump`, `dump:<opts>`, `list-stale-webapps`, `stat-stale-webapps`, `redeploy-stale-webapps`, `configtest`.

A couple of these aren't exposed through the wrapper:

- `domain -n <name> -c lesslog` — opens `catalina.out` in `less` at the end (`+G`), so you can scroll back through history without interactive `tail`.
- `domain -n <name> -c logfile` — just prints the absolute path of `catalina.out` for the domain.

To run them: `bin/domain -n main -c lesslog`.

---

## Environment variables

A few environment variables affect behaviour:

| Variable | Meaning |
| --- | --- |
| `DOMAIN_PID_OVERRIDE` | Force `bin/domain` to use a specific absolute path for the PID file, bypassing the normal `.pids/` logic. Used internally by systemd units where the unit file's `PIDFile=` directive must match. |
| `IN_SYSTEMD_UNIT_CTX` | When `1`, disables the command rerouting through systemctl. Set by the systemd unit's `Environment=` directive. See [[Systemd Integration#Command rerouting]]. |
| `CATALINA_USER` / `JAVA_HOME` | Not normally set by the user — populated from `conf/user` and `conf/java`. |

---

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success |
| `1` | Generic error; a message will have been printed to stderr |
| `2` | Name resolution failed — the supplied name didn't match any domain, alias, or token |
| `10` | `pid` command, domain is not running |
| `100` | `distribution/` folder missing — not installed correctly |

Individual lifecycle commands exit with the exit code of `catalina.sh`, which is itself the exit code of the JVM. Don't rely on a specific non-zero code beyond "not zero means something went wrong".
