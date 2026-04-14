# Tomcat Control Script

A pair of Bash scripts for running multiple Tomcat "domains" (isolated `CATALINA_BASE` instances) from a single shared Tomcat distribution, with optional [[systemd|Systemd Integration]] and cross-install [[management|Manager and Managed Installs]] support.

One Tomcat distribution unpacked once. Many independent Tomcat instances (called **domains**) sharing that distribution, each with its own ports, webapps, logs and JVM process. A single command controls them all, or a specific subset selected with [[expressive name patterns|Name Resolution]].

## Start here

- [[Installation]] — from zero to a working install
- [[Creating a Domain]] — create your first domain
- [[Launcher Root Layout]] — what lives where on disk
- [[Command Reference]] — every command and flag

## Concepts

- [[Domains]] — what a domain is and how it's marked
- [[Configuration Files]] — everything under `conf/`
- [[Name Resolution]] — `all`, `running`, `local`, `remote:all`, aliases and scoped names
- [[Aliases]] — user-defined groups of domains
- [[Manager and Managed Installs]] — control multiple installs from one place
- [[Systemd Integration]] — `tomcat@<domain>.service` units

## Guides

- [[Creating a Domain]]
- [[Stale Webapps]] — how `.war` redeployment works
- [[Cron Setup]] — nightly and weekly maintenance crons
- [[Rotating catalina.out]] — using an external rotator
- [[Troubleshooting]]

## The two scripts

- **`domain`** — operates on a **single** domain. You usually don't run this directly.
- **`domains`** — the user-facing multi-domain wrapper. Dispatches to `domain` for each resolved name, plus top-level commands like `create`, `list`, `manage`, `install-cron`, `install-systemd`.

See [[Command Reference]] for the full list.

## Requirements

- Linux (GNU coreutils — `readlink -f`, `stat -c`, `cut --output-delimiter` are all used)
- Bash 4+ (arrays, `[[`, parameter expansion tricks)
- Java 8 or newer
- Apache Tomcat 8.0 or newer (you provide the distribution tarball)
- `sudo` if you intend to start Tomcat as a non-login user

macOS is not supported out of the box — the scripts rely on GNU-flavoured `readlink` and `stat`. Install `coreutils` from Homebrew and shim them onto your `PATH` if you really need to.
