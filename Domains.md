# Domains

A **domain** is a self-contained Tomcat instance — its own `CATALINA_BASE` with its own `conf/`, `webapps/`, `logs/`, `temp/` and `work/` directories — that shares a single `CATALINA_HOME` with every other domain in the same install.

Think of it like this: one copy of Tomcat, many independent JVM processes, each serving different webapps on different ports, each producing its own `catalina.out`.

## What marks a folder as a domain?

A subdirectory under `LAUNCHER_ROOT` is recognised as a domain **if and only if** it contains a file called `DOMAIN.txt`. That's the whole test. The contents of `DOMAIN.txt` are not inspected — the scripts create it with a human-readable comment explaining what the folder is, but the file's mere existence is what matters.

`domains list` walks the launcher root and emits every subdirectory containing `DOMAIN.txt`.

This means:

- You can move a domain out of the way temporarily by renaming its folder (or deleting `DOMAIN.txt`). It will stop appearing in `domains list` and will not be touched by `domains start all`.
- You cannot add a new domain by just making a folder — use [[`domains create`|Creating a Domain]], which sets up the symlinks and config correctly.

## Reserved names

The following names are refused by `domains create` because they collide with launcher-root folders or special tokens:

`distribution`, `shared`, `bin`, `lib`, `endorsed`, `conf`, `logs`, `temp`, `work`, `all`

Additionally, if you intend to use this install as a [[manager|Manager and Managed Installs]], avoid domain names that contain `:` (used as the scope separator) or `_` (clashes with the [[systemd unit name mangling|Systemd Integration]]).

## Isolation: what's shared and what isn't

**Shared across all domains in one launcher root:**

- The unpacked Tomcat distribution (`distribution/`)
- The `shared/` folder — initially a copy of `distribution/bin` and `distribution/lib`
- `conf/user`, `conf/java`, and everything else in `conf/`

**Per-domain (fully isolated):**

- `webapps/` — each domain deploys its own set
- `conf/server.xml` — each domain has its own ports and connector config
- `logs/` — including `catalina.out`
- `temp/`, `work/`
- JVM process — each domain is a distinct `java` process with its own PID

The `lib/` folder under each domain is a set of relative symlinks into `distribution/lib`, so classpath additions you put in `distribution/lib` (or `shared/ext` — see the `relink` command) are picked up by every domain.

## The DOMAIN.txt file

When `domains create` sets up a new domain it writes:

```
This is a tomcat domain managed by external scripts. You should not attempt to use this tomcat install directly.
Please refer to the documentation in the parent directory.
```

to `DOMAIN.txt`. This is aimed at sysadmins who stumble into the folder and start poking at `bin/startup.sh` by hand — which would bypass the per-domain environment setup and probably start Tomcat in the wrong directory as the wrong user.

## Next

- [[Creating a Domain]]
- [[Name Resolution]] — how `domains` figures out which domain(s) you mean
