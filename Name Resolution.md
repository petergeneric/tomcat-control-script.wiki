# Name Resolution

Every `domains` command that acts on a set of domains accepts a **name expression**. Name resolution is the process by which the wrapper turns that expression into the actual list of domains to operate on.

The grammar is small but expressive, and is the same for every command (`start`, `stop`, `restart`, `log`, `status`, `kill`, …).

## Syntax

A name expression is one or more names, separated by commas **or** whitespace. Both of these are valid and equivalent:

```bash
domains status auth,main,db
domains status "auth main db"
```

If you specify no names at all, the default is `all`.

```bash
domains status         # same as: domains status all
```

## Special tokens

### `all`

Every known domain. On a standalone install: every subdirectory of `LAUNCHER_ROOT` that contains `DOMAIN.txt`. On a [[manager|Manager and Managed Installs]] install: every local domain plus every domain under every managed remote, all of which appear with [scoped names](#scoped-names).

### `none`

Matches nothing. Useful for quickly no-op'ing a scripted invocation.

### `running`, `started`, `online`

Every domain whose PID file resolves to a live Java process owned by the tomcat user. These three tokens are synonyms.

### `stopped`, `offline`

Every domain whose PID file does not resolve to a live process. Synonyms.

### `local`

Every domain that is **not** scoped — i.e., whose resolved name does not contain `:`. On a non-manager install, this is every domain. On a manager install, where even the local domains are scoped by convention, this matches nothing (because all names have a scope prefix).

### `remote`

Every domain whose resolved name **does** contain `:`. On a non-manager install, matches nothing. On a manager install, matches every domain on every managed remote — but not the manager's own locally-hosted domains.

## Scoped names

On a [[manager install|Manager and Managed Installs]], every domain name is reported with a scope prefix of the form `<installation-name>:<domain-name>`. For example:

```
webservers:auth
webservers:main
db-host:postgres-adapter
```

This ensures names are unique across the whole fleet (two remotes might both have a domain called `main`). A bare name on a manager install is ambiguous and won't resolve — use the scoped form.

### Scoped special tokens

Special tokens can be scoped to one remote:

- `<remote>:all` — every domain on `<remote>`
- `<remote>:running`, `<remote>:started`, `<remote>:online` — running domains on `<remote>`
- `<remote>:stopped`, `<remote>:offline` — stopped domains on `<remote>`

Example:

```bash
domains restart webservers:running     # restart whatever's running on webservers
domains log db-host:all                # tail every log on db-host
```

## Resolution order for a bare name

When a name doesn't match any of the special tokens above, it's resolved by trying each of the following in order until one hits:

1. **Domain folder.** Is there a `LAUNCHER_ROOT/<name>/DOMAIN.txt`?
2. **Alias file.** Is there a `conf/alias/<name>`? If so, read its contents and recursively resolve them. See [[Aliases]].
3. **Remote folder.** Is there a `conf/remotes/<name>/` symlink? If so, expand to every domain under that remote (equivalent to `<name>:all`).

If none of the three match, the command dies with:

```
Not a local/remote domain name, domain attribute, or valid alias: <name>
```

## Systemd underscore fallback

Systemd unit names cannot contain `:`, so the scripts mangle `<remote>:<domain>` to `<remote>_<domain>` when generating unit names. The resolver has a matching fallback: if a name contains `_` and doesn't resolve, it's retried with every `_` replaced by `:`. This means you can run:

```bash
systemctl start tomcat@webservers_auth    # from systemd
domains status webservers_auth            # also works — resolved as webservers:auth
```

The fallback only fires after the direct lookup fails, so local domains that legitimately contain an underscore are unaffected.

## Duplicates and order

`resolve_aliases` sorts and de-duplicates results before handing them to the caller, so you can write overlapping expressions without worrying:

```bash
domains restart auth,running,core   # auth will only be restarted once, even if it's also running and in the 'core' alias
```

The final order in which the command acts on each domain is not guaranteed to match the order you wrote. If order matters (e.g., you want to stop `db` before `app`), issue two commands.

## Examples

```bash
domains start all                       # start everything
domains stop running                    # clean stop everything currently up
domains restart core                    # restart the 'core' alias (whatever it contains)
domains log online                      # tail every running domain's catalina.out
domains status web01:all                # show status for every domain on web01
domains kill stopped                    # no-op — stopped domains aren't running
domains start web01:main,web02:main     # start 'main' on two remotes
```
