# Deployment: Without Docker

Elastic MDS is distributed as container images, but you are not required to run it under Docker. Many operators - particularly in regulated environments - prefer a conventional, native install they package and control themselves. This page shows how.

**Audience:** operators who run software natively rather than in containers. It assumes you have read [[Deployment: Basics|Deployment-Basics]] - the deployment-project model, configuration, and the gateway DNS setup all apply here unchanged.

---

## Why this works

A base image is not magic: it is a filesystem plus a startup (entrypoint) script and the environment it expects. Docker is one way to run that - a convenient one - but nothing about the software requires it. Extract the filesystem, point one environment variable at it, supply your configuration, and run the entrypoint script, and you have a running service with no Docker daemon involved.

---

## What you extract

Extracting a base image gives you the install tree the software runs from. The parts that matter:

```
<install-dir>/
  scripts/           run-application (the entrypoint), runosgi, java-env
  runtime/           the OSGi runtime the application executes from
  config/            defaults and deployment-config/ (your deployment.properties, resources/)
  logs/              log output and the config reports
  data/              persistent runtime state
```

This whole tree is what the environment variable `METAFLUENT` points at - the install directory.

---

## The environment

One variable is essential; two more are worth setting; the rest have working defaults.

- **`METAFLUENT`** - the install directory (the tree above). This is the anchor for everything else. If you launch from inside the install directory it defaults to the current directory, but set it explicitly for a service install.
- **`METAFLUENT_IMAGE`** and **`METAFLUENT_IMAGE_VERSION`** - the image name and its version. Not required to run, but worth setting: they identify this instance in logs and reports.
- **Deployment variables** - whatever your `deployment.properties` refers to with `$(NAME)` (for example `METAFLUENT_API_GATEWAY_HOST` and `METAFLUENT_API_GATEWAY_PORT`). These are exactly the values Docker would have passed in; set the same ones here. See [[Configuration: Basics|Configuration-Basics]].

The configuration anchors - where the software looks for defaults, overrides, resources, logs, and data - all default to the corresponding directories under `METAFLUENT`, so you normally do not set them. Your configuration itself is identical to the Docker path: the same `config/deployment-config/` (`deployment.properties`, `resources/`).

---

## Starting it

The entrypoint is always:

```
./scripts/run-application
```

Run from the install directory (with `METAFLUENT` set), it prepares the environment and launches the OSGi application, in the **foreground** - which is what a service manager wants. Add **`--disable-docker-user`** to run as the invoking account (a service user of your choosing) rather than having the script create and switch to its own user; this is the right choice for a native install.

```
export METAFLUENT=/opt/elastic-mds/mf-session
export METAFLUENT_IMAGE=mf-session
export METAFLUENT_IMAGE_VERSION=6.0.0
cd "$METAFLUENT"
./scripts/run-application --disable-docker-user
```

`logs/` and `data/` under the install directory must be writable by the account you run as.

---

## Packaging for conventional install

Once you can extract-and-run, wrap it up the way the rest of your estate is managed:

- **RPM** (or `.deb`) - package the install tree, your configuration, and a service definition as an installable OS package. Lay the tree under a fixed prefix (for example `/opt/elastic-mds/<image>`) and set `METAFLUENT` to it.
- **`systemd` unit** - because `run-application` runs in the foreground, a simple service works well: `Type=simple`, `Environment=METAFLUENT=...`, `ExecStart=.../scripts/run-application --disable-docker-user`, running as your service account. `systemctl` then manages start/stop/restart and boot.

Either gives you a Docker-free, conventionally managed install, controlled with the same tools as everything else you run.

---

## Where to go next

- [[Deployment: Basics|Deployment-Basics]] - the deployment model, configuration, and gateway DNS that this page builds on.
- [[Configuration: Basics|Configuration-Basics]] - what the configuration you supply actually contains.
- [[Deployment: Advanced|Deployment-Advanced]] - production-shaped topologies and scaling.
