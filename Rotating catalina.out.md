# Rotating catalina.out

Tomcat's `catalina.out` file is append-only forever by default. On a long-running install it grows without bound until someone rotates it, which is awkward because Tomcat holds the file open and truncation mid-run loses position.

The scripts support redirecting `catalina.out` through an external rotator program, which takes care of rolling and compressing on the fly.

## How it works

When `conf/rotatelog` contains `yes` (or `true`/`1`), and `bin/rotatelog` exists in the launcher root, the scripts set two environment variables before starting Tomcat:

```
CATALINA_OUT=<domain>/logs/.catalina.out.pipe
CATALINA_OUT_CMD=<LAUNCHER_ROOT>/bin/rotatelog <$CATALINA_OUT \
                 --directory <domain>/logs \
                 --filename application \
                 --compress
```

Tomcat's `catalina.sh` recognises `CATALINA_OUT_CMD`: instead of writing directly to `catalina.out`, it creates a named pipe at `CATALINA_OUT` and runs `CATALINA_OUT_CMD` in the background to consume from that pipe. The rotator process then decides where and how to write the output.

## Supplying `bin/rotatelog`

The scripts do **not** ship a rotator. You must supply `bin/rotatelog` yourself. Any program that reads stdin and writes rotated, compressed output files works — popular choices include:

- **Apache `rotatelogs`** — ships with httpd (`apache2-utils` on Debian). The flag vocabulary in the command line above (`--directory`, `--filename`, `--compress`) matches a wrapper that exposes those flags. If you're using stock `rotatelogs`, write a small wrapper:

```bash
#!/bin/bash
# bin/rotatelog — thin wrapper around apache rotatelogs
exec /usr/sbin/rotatelogs -c "$(dirname "$0")/../${*:1}/application.%Y-%m-%d.log" 86400
```

- **`cronolog`** — slightly older but still available.
- **A custom script** that calls `logrotate` or similar.

The point is that **the scripts just plumb the pipe**. What you do with the bytes on the other side is up to you.

## Enabling it

```bash
echo yes | sudo -u tomcat tee /opt/tomcat/conf/rotatelog
```

On the next domain start, you should see:

```
Enabling CATALINA_OUT_CMD=/opt/tomcat/bin/rotatelog <...pipe...> --directory .../logs --filename application --compress
```

in the startup output, and rotated log files will start appearing in each domain's `logs/` directory.

## Disabling it

```bash
echo no | sudo -u tomcat tee /opt/tomcat/conf/rotatelog
# or simply:
sudo rm /opt/tomcat/conf/rotatelog
```

On the next restart, Tomcat writes to `catalina.out` directly again. Any existing rotated files stay where they are.

## Why not just use `logrotate(8)`?

You can — there's nothing stopping you running `logrotate` on `catalina.out` via a cron job in your [[nightly|Cron Setup]] script. The pipe-based approach has two advantages:

1. **No `copytruncate` gymnastics.** `logrotate` typically has to use `copytruncate` for files that are held open, which briefly copies the whole file and loses any bytes written during the copy. The pipe approach doesn't have this problem — the rotator owns the output file, so it can cleanly close and open new files at rotation time.
2. **Real-time rotation.** You can rotate at any granularity (hourly, by size) without cron. `logrotate` runs once a day by default.

The pipe approach's disadvantage is that you're responsible for keeping the rotator process alive. If `bin/rotatelog` crashes, Tomcat's stdout pipe will eventually fill and block — same failure mode as any named-pipe setup. Pick a rotator that's been around long enough to be trusted.

## Per-domain vs global

There is currently no per-domain override. The `conf/rotatelog` file applies to every domain in the launcher root. If you need mixed behaviour, you'll need to either (a) split into two launcher roots, or (b) hand-edit `bin/setenv.sh` inside the outlier domain to override `CATALINA_OUT_CMD`.
