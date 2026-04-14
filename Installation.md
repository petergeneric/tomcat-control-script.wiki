# Installation

This guide walks you from an empty folder to a working install that can run multiple Tomcat [[domains|Domains]].

## Prerequisites

- A Linux host with GNU coreutils (`readlink -f`, `stat -c`, `cut --output-delimiter`).
- Bash 4 or newer.
- A JDK (Java 8+) installed somewhere.
- A downloaded and unpacked Apache Tomcat 8.0 or newer distribution.
- A dedicated unprivileged unix user for Tomcat to run as. This guide uses `tomcat`, but it can be any user. Create it now if you haven't already: `sudo useradd -r -s /bin/false tomcat`.

## Step 1 — pick a launcher root

Create an empty directory that will become the **launcher root**. This directory will hold the Tomcat distribution, every domain, all configuration, and (through a `bin/` folder) the control scripts themselves.

```bash
sudo mkdir -p /opt/tomcat
sudo chown tomcat:tomcat /opt/tomcat
```

Throughout the docs this directory is referred to as `LAUNCHER_ROOT`. See [[Launcher Root Layout]] for the full on-disk structure.

## Step 2 — unpack the Tomcat distribution

Unpack the Tomcat tarball into `LAUNCHER_ROOT/distribution/`:

```bash
cd /opt/tomcat
sudo -u tomcat tar xzf ~/Downloads/apache-tomcat-10.1.30.tar.gz
sudo -u tomcat mv apache-tomcat-10.1.30 distribution
```

The scripts detect the distribution by the presence of `distribution/bin/catalina.sh` and friends. On first run they copy `distribution/bin` and `distribution/lib` into a peer `shared/` folder, which all domains then share.

## Step 3 — install the control scripts

Clone this repository somewhere, then copy or symlink the two scripts into `LAUNCHER_ROOT/bin/`:

```bash
sudo -u tomcat mkdir /opt/tomcat/bin
sudo -u tomcat cp /path/to/tomcat-control-script/multi-tomcat/domain   /opt/tomcat/bin/domain
sudo -u tomcat cp /path/to/tomcat-control-script/multi-tomcat/domains  /opt/tomcat/bin/domains
sudo -u tomcat chmod +x /opt/tomcat/bin/domain /opt/tomcat/bin/domains
```

Symlinks work too, but copies decouple your install from the repo checkout, which is usually what you want on a server.

Optionally, publish `domains` globally so you don't have to type the full path:

```bash
sudo /opt/tomcat/bin/domains install
```

This creates `/usr/bin/domains` as a symlink into the launcher root. `domain` is not published; you rarely need to invoke it directly.

## Step 4 — write the required config files

Two files are mandatory:

```bash
echo tomcat           | sudo tee /opt/tomcat/conf/user
echo /usr/lib/jvm/default-java | sudo tee /opt/tomcat/conf/java
```

- `conf/user` — the unix user Tomcat runs as.
- `conf/java` — the value used for `JAVA_HOME`.

See [[Configuration Files]] for the full list of optional config files.

## Step 5 — first run

Run the wrapper with no arguments as any user. On the first invocation it will create `shared/` from the distribution, which takes a second or two:

```bash
domains list
```

If everything is wired up correctly, this prints nothing (you have no domains yet) and exits cleanly. You're now ready to create one — see [[Creating a Domain]].

## Running as non-root without sudo

If the operator account is neither root nor the tomcat user, the scripts will try to `sudo` to the tomcat user for privileged operations. You can allow or forbid this explicitly:

```bash
echo yes | sudo tee /opt/tomcat/conf/allow-sudo  # default behaviour anyway
echo no  | sudo tee /opt/tomcat/conf/allow-sudo  # run everything as the invoking user
```

With `allow-sudo=no`, commands that require the tomcat user (start, stop, kill, delete) will fail with a clear error. Read-only commands like `list`, `status`, `log` still work.

## Upgrading Tomcat

To upgrade the bundled Tomcat distribution:

1. Stop every domain: `domains stop all`
2. Replace `distribution/` with the new Tomcat release.
3. Delete `shared/` so it is regenerated from the new distribution on next invocation.
4. Start domains again: `domains start all`

Each domain's `conf/`, `webapps/`, `logs/`, `temp/` and `work/` folders are untouched by upgrades.

## Next

- [[Creating a Domain]]
- [[Systemd Integration]] — run domains as systemd units
- [[Cron Setup]] — wire up nightly maintenance
