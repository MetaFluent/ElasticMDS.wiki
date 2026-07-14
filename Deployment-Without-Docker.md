# Deployment: Without Docker

Elastic MDS is distributed as container images, but you are not required to run it under Docker. Many operators - particularly in regulated environments - prefer a conventional, native install they package and control themselves. This page shows how.

**Audience:** operators who run software natively rather than in containers. It assumes you have read [[Deployment: Basics|Deployment-Basics]] - the deployment-project model, configuration, and the gateway DNS setup all apply here unchanged.

---

## Why this works

A base image is not magic: it is a filesystem plus a startup (entrypoint) script and the environment it expects. Docker is one way to run that - a convenient one - but nothing about the software requires it. Extract the filesystem, set the environment, supply your configuration, and run the same entrypoint script, and you have a running service with no Docker daemon involved.

---

## The approach

1. **Extract the base image's contents** to a directory on the host.
2. **Set the environment variables** the container would otherwise set.
3. **Add your configuration** - the same `deployment-config/` you would use under Docker (see [[Deployment: Basics|Deployment-Basics]] and [[Configuration: Basics|Configuration-Basics]]).
4. **Run the image's own entrypoint script** - the same one Docker would invoke - to start the service.

The configuration model is identical to the Docker path; only the mechanics of getting the files onto the host and launching them differ.

---

## Packaging for conventional install

Once you can extract-and-run, wrap it up the way the rest of your estate is managed:

- **RPM** (or `.deb`) - package the extracted filesystem, your configuration, and a service definition as an installable OS package.
- **Tarball + `systemd` unit** - lay the files down under a chosen prefix and manage start/stop/restart with a `systemd` service unit.

Either gives you a Docker-free, conventionally managed install that starts on boot and is controlled with the same tools as everything else you run.

---

> **To be expanded.** This page will grow a fully worked example - the exact environment variables the image expects, the precise entrypoint to invoke, and a sample RPM spec / `systemd` unit - verified against a current image.

---

## Where to go next

- [[Deployment: Basics|Deployment-Basics]] - the deployment model, configuration, and gateway DNS that this page builds on.
- [[Configuration: Basics|Configuration-Basics]] - what the configuration you supply actually contains.
- [[Deployment: Advanced|Deployment-Advanced]] - production-shaped topologies and scaling.
