# Launcher Root Layout

Everything lives under a single directory, the **launcher root**. The scripts derive it from their own path at runtime: whatever directory sits one level above `bin/domain` (or `bin/domains`) becomes `LAUNCHER_ROOT`.

## The tree

```
<LAUNCHER_ROOT>/
├── bin/
│   ├── domain                # from this repo — per-domain script
│   ├── domains               # from this repo — multi-domain wrapper
│   ├── nightly.sh            # (optional, user-supplied) invoked by install-cron
│   ├── weekly.sh             # (optional, user-supplied) invoked by install-cron
│   └── rotatelog             # (optional, user-supplied) used when conf/rotatelog is set
│
├── conf/
│   ├── user                  # REQUIRED — unix user Tomcat runs as
│   ├── java                  # REQUIRED — JAVA_HOME
│   ├── name                  # optional — installation name, used as scope prefix
│   ├── managed-by            # optional — absolute path of the managing install
│   ├── allow-sudo            # optional — yes/no, whether to sudo to the tomcat user
│   ├── rotatelog             # optional — yes/no, pipe catalina.out through bin/rotatelog
│   ├── systemd               # marker file — systemd mode is enabled
│   ├── alias/
│   │   └── <name>            # optional — user-defined alias (see Aliases)
│   └── remotes/
│       └── <alias>           # optional — symlink to a managed install's root
│
├── distribution/             # unpacked Tomcat (you provide this)
│   ├── bin/
│   ├── lib/
│   └── conf/
│
├── shared/                   # auto-created from distribution on first run
│   ├── bin/                  # without *.bat
│   ├── lib/
│   └── endorsed/
│
├── .pids/                    # PID files (runtime, auto-created)
│   ├── <domain>              # local domain PID
│   └── <remote>_<domain>     # remote domain PID, if this install is a manager
│
├── <domainName>/             # one folder per domain
│   ├── DOMAIN.txt            # marker — "this is a domain"
│   ├── bin/
│   ├── conf/                 # copied from distribution/conf at create time
│   ├── lib/                  # symlinks into distribution/lib
│   ├── webapps/
│   ├── logs/
│   ├── temp/
│   └── work/
│
└── .gitignore                # auto-managed (adds .pids/)
```

## Who creates what

| Path | Created by | When |
| --- | --- | --- |
| `bin/domain`, `bin/domains` | **You** | During [[Installation]] |
| `bin/nightly.sh`, `bin/weekly.sh` | **You** (if you want them) | Before running [[install-cron\|Cron Setup]] |
| `bin/rotatelog` | **You** (if you want it) | Before setting `conf/rotatelog` |
| `conf/user`, `conf/java` | **You** | During [[Installation]] |
| `conf/name` | **You** or auto | You set it, or `domains manage` writes it on the managed side |
| `conf/managed-by` | Auto | By `domains manage` on the managed side |
| `conf/alias/*` | **You** | See [[Aliases]] |
| `conf/remotes/*` | Auto | By `domains manage` on the manager side |
| `conf/systemd` | Auto | By `domains install-systemd` |
| `distribution/` | **You** | During [[Installation]] |
| `shared/` | Auto | On first run, copied from `distribution/` |
| `.pids/` | Auto | On first domain start |
| `<domainName>/` | Auto | By `domains create` |
| `DOMAIN.txt` | Auto | By `domains create` — marks a folder as a [[domain\|Domains]] |

## How the launcher root is discovered

- `domains` uses `readlink -f` on `$0`, takes its parent and then one more parent. This means `/usr/bin/domains` can be a symlink into any launcher root and still resolve correctly.
- `domain` uses `cd "$(dirname "$0")"; cd ..` — simpler, but requires that `bin/domain` be a real file (or a relative symlink that resolves in place). If you publish `domain` via an absolute symlink from elsewhere, it will misbehave. In practice you don't publish `domain`; the wrapper resolves it correctly for you.

## Reserved names

When creating a domain, the following names are refused as reserved (they collide with folder names inside the launcher root):

`distribution`, `shared`, `bin`, `lib`, `endorsed`, `conf`, `logs`, `temp`, `work`, `all`

See [[Domains]] for the rest of the rules around domain naming.
