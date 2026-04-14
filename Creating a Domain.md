# Creating a Domain

Assuming you've completed [[Installation]], you can now create your first [[domain|Domains]]. This guide walks through it end-to-end.

## The command

```bash
domains create <name> --port <http-port>
```

- `<name>` — the domain name. Must not collide with [[reserved names|Domains#Reserved names]]. Will become a subdirectory of `LAUNCHER_ROOT`.
- `--port <http-port>` — the HTTP connector port. Required.

Example:

```bash
domains create main --port 8080
```

Both flags also accept the long forms `-n/--name` and `-p/--port`.

## What this does

1. **Creates `LAUNCHER_ROOT/main/`** — the new domain's folder.
2. **Symlinks `lib/`** — `main/lib` points into `distribution/lib`, so the new domain inherits the shared set of JARs.
3. **Copies `conf/`** — `distribution/conf` is copied verbatim to `main/conf`. This is where you'll edit `server.xml`, `context.xml`, and friends.
4. **Creates empty `bin/`, `webapps/`, `logs/`, `temp/`, `work/`.**
5. **Writes `main/DOMAIN.txt`** — the marker file that makes `domains` recognise this folder as a domain.
6. **Patches `server.xml`**:
   - **Shutdown port set to `-1`** — disables the plaintext shutdown socket. Shutdown is performed by signalling the process instead. This is a security improvement: nothing on localhost can kill your Tomcat just by opening a TCP connection.
   - **AJP connector removed** — matches Tomcat's own post-CVE-2020-1938 defaults. Add it back by hand if you need AJP.
   - **HTTP connector port set to your `--port` value.**
7. **If `conf/systemd` exists**, also runs `systemctl enable tomcat@<name>.service` so the new domain starts on boot. See [[Systemd Integration]].

The scripts don't touch Tomcat's other default connectors (HTTPS, etc.) — those remain commented out in `server.xml` as they are in the stock distribution. If you need them, edit `conf/server.xml` in the new domain folder.

## Starting the new domain

```bash
domains start main
# or, if the name collides or you just prefer the scoped form:
domains start hq:main
```

Then check the log:

```bash
domains log main
```

`log` tails `catalina.out` in `-f` mode. Hit `Ctrl-C` to stop tailing; the domain keeps running. For a one-off status check:

```bash
domains status main
```

## Deploying a webapp

Drop your `.war` file into `main/webapps/` and restart:

```bash
sudo -u tomcat cp myapp.war /opt/tomcat/main/webapps/
domains restart main
```

On start, Tomcat extracts the WAR, noticing it's newer than any existing folder of the same name. The scripts themselves also handle [[stale webapps|Stale Webapps]] automatically when they see a WAR newer than its extracted folder.

## Deleting a domain

```bash
domains kill main       # if it's running
domains delete main     # blow away the folder
```

`delete` refuses to remove a domain while it's running — it first runs `kill` and dies if that fails. The entire `main/` folder is then removed, including its `conf/`, logs, webapps and everything else. There is no undo.

If you used systemd, also disable the unit:

```bash
sudo systemctl disable tomcat@main.service
```

## Customising the domain

Everything you'd normally configure in a single-instance Tomcat lives in `main/conf/` and is isolated to this domain:

- **Ports** — `main/conf/server.xml`
- **Memory / JVM flags** — create `main/bin/setenv.sh` (Tomcat's own convention)
- **Webapps** — `main/webapps/`
- **Logging** — `main/conf/logging.properties`

Changes to `main/conf/` take effect on the next restart of that specific domain — other domains are unaffected.
