# Aliases

An **alias** is a user-defined name that expands to a list of other names. Aliases let you group domains by function, environment, owner, or whatever else is useful, and then operate on the whole group with one command.

## Creating an alias

An alias is just a file under `conf/alias/`. The filename is the alias name; the contents are a comma- or space-separated list of domain names, other aliases, or [[special tokens|Name Resolution]].

```bash
# Create an alias called "core" covering three services
echo "auth,main,db" | sudo -u tomcat tee /opt/tomcat/conf/alias/core
```

Now every command that takes a name accepts `core`:

```bash
domains start core
domains stop core
domains log core
```

## Composition

Alias contents are resolved recursively, so aliases can contain other aliases:

```bash
# conf/alias/frontend:  web1,web2,web3
# conf/alias/backend:   auth,main,db
# conf/alias/stack:     frontend,backend
```

`domains restart stack` expands `stack` → `frontend backend` → `web1 web2 web3 auth main db`.

Special tokens work inside an alias too:

```bash
# conf/alias/all-but-auth — roundabout but legal
all,auth
```

Hmm, that doesn't subtract — aliases only add. There is no "not" operator; you'd need to write the explicit list.

## Resolution rules

1. On name lookup, if a bare name is not a live domain folder, the resolver checks `conf/alias/<name>`.
2. Aliases can reference [[scoped names|Name Resolution]] too (e.g. `web01:main`). This is how you build cross-remote groups on a [[manager install|Manager and Managed Installs]].
3. Aliases are resolved *after* domain-folder lookup, so an alias cannot shadow a real domain. If you have a domain `core` and an alias `core`, the domain always wins.
4. Duplicates produced by alias expansion are collapsed at the top level — see [[Duplicates and order|Name Resolution#Duplicates and order]].

## Examples

### Group by environment

```bash
# conf/alias/prod
web01:main,web02:main,db01:postgres

# conf/alias/staging
stg-web:main,stg-db:postgres
```

```bash
domains status prod
domains restart staging
```

### Group by role

```bash
# conf/alias/api
auth,catalog,orders,pricing

# conf/alias/workers
email-worker,indexer,report-builder
```

### Shorthand for a common pattern

```bash
# conf/alias/fe       — everything that serves HTTP directly
web1,web2,web3,api
```

## Listing aliases

There is no dedicated "list aliases" command. The alias files are plain text — just look at the folder:

```bash
ls /opt/tomcat/conf/alias/
cat /opt/tomcat/conf/alias/core
```

## Removing an alias

Delete the file:

```bash
sudo rm /opt/tomcat/conf/alias/core
```

That's it — no other state to clean up.
