# Quick Start

This guide takes you from nothing to a **running Elastic MDS system with live, streaming data**, on a single machine, in about 20 minutes. You will bring the whole system up with one command, confirm it is healthy, and watch a simulated market-data feed stream to a subscribing client.

> **What this is - and what it isn't.** This Quick Start runs the entire system as a *single container* on one host, driven by Docker Compose and fed by a built-in simulator. That is the fastest way to see Elastic MDS working and to explore it hands-on. It is an **evaluation and learning setup, not a production deployment** - real deployments run each service separately, across hosts, with resilience and scaling. When you are ready for that, see **[[Deployment: Basics|Deployment-Basics]]**. There is a short note on why Compose is not a production answer at the [end of this page](#why-this-isnt-how-you-run-it-in-production).

**Audience:** anyone evaluating Elastic MDS. No prior MetaFluent knowledge assumed.

---

## Before you begin

You need four things. The first two are generic; follow the linked instructions if you do not already have them.

| # | Requirement | How to get it |
|---|-------------|---------------|
| 1 | **A Linux host** with a shell. | Any modern Linux distribution. (macOS or Windows with Docker Desktop also work; the commands are the same, but this guide assumes Linux.) |
| 2 | **Docker Engine + the Docker Compose plugin.** | Follow Docker's official install guide: <https://docs.docker.com/engine/install/>. Then verify: `docker --version` and `docker compose version` should both print a version. |
| 3 | **A GitHub account with access to MetaFluent images.** | The images are private. Sign up at <https://github.com/join> using your corporate email, then email **support@metafluent.com** to request access. Once you are granted access to the MetaFluent projects, access to the corresponding images follows automatically. |
| 4 | **A GitHub Personal Access Token (PAT)** with the `read:packages` scope. | Create a classic PAT: <https://github.com/settings/tokens>. Tick **`read:packages`**. Copy the token somewhere safe - you cannot view it again. |

---

## Step 1 - Log in to the image registry

Elastic MDS images are published to the GitHub Container Registry, `ghcr.io`. Authenticate Docker to it once, using the PAT from requirement 4:

```
export CR_PAT=<your-personal-access-token>
echo "$CR_PAT" | docker login ghcr.io -u <your-github-username> --password-stdin
```

You should see `Login Succeeded`.

> **Stuck here?** If you see `denied` or `unauthorized`, the login worked but your account cannot see the images yet - that is an access grant, not a Docker problem. Confirm you completed requirement 3 (and that the grant has been applied), then try again. This is the single most common place newcomers get stuck, so it is worth getting right before moving on.

---

## Step 2 - Get the deployment recipe

The deployment recipes live in the `docker-compositions` repository. Clone it and move into the `consolidated` recipe:

```
git clone git@github.com:MetaFluent/docker-compositions.git
cd docker-compositions/consolidated
```

The `consolidated` recipe is a `docker-compose.yml` that defines **two services**:

- **`mf-mds-consolidated`** - the entire Elastic MDS system in one container: the API gateway, the session / pub-sub / SQL query servers, the push and refresh distribution servers, and a market-data projector. This one container *is* your Elastic MDS.
- **`mf-eta-simulator`** - a market-data simulator that replays recorded data (equities, indices) as a live feed, so you have something to look at without connecting a real data source.

---

## Step 3 - Set up the gateway hostname

Everything you do with a running Elastic MDS system - checking health, reading statistics, controlling it - goes through its **API gateway**. Across the documentation, and in real deployments, the gateway is addressed by a stable convention name: **`mf-api-gateway`**. Map that name to your own machine so the same commands work here and everywhere else:

```
echo "127.0.0.1 mf-api-gateway" | sudo tee -a /etc/hosts
```

**Why this matters.** Using the convention name (rather than `localhost`) means every gateway command in this guide, in the rest of the docs, and the built-in tools such as `sim-ctl` - which is hardwired to `mf-api-gateway:9090` - all work unchanged, here and when you later move to a multi-container or production deployment. It is a small step that pays off immediately and keeps your commands portable.

**If you skip it.** You can substitute `localhost` for `mf-api-gateway` in the commands below and the basic checks still work - but tools hardwired to the convention name will not, until you add the mapping. We recommend doing it now.

---

## Step 4 - Start the system

Compose needs to know which host user account owns the files the containers write. Set that, then bring everything up:

```
export METAFLUENT_HOST_UID=$(id -u)
docker compose up -d
```

The **first** run downloads the images from `ghcr.io`, so it takes a few minutes; later runs start in seconds. When the command returns, both containers are launching.

---

## Step 5 - Confirm it is healthy

Ask the gateway for the operational state of every component in the deployment:

```
curl -s http://mf-api-gateway:9090/api/application-state/v1/*
```

Each constituent should report an operational state such as `RUNNING` / `ACTIVE`. You will see the consolidated system's components and the `mf-eta-simulator` alongside them. If everything is running, your Elastic MDS is up.

> If the command returns nothing or connection-refused, give it another few seconds (the first startup does the most work), then retry. Persistent failures usually trace back to Step 1 (image access) - check the container logs with `docker compose logs`.

---

## Step 6 - Watch live data

Elastic MDS is **interest-driven**: a data source produces content only when an application actually subscribes to it. So to see the feed, you start a subscriber and ask for an instrument.

Run the sample subscriber and subscribe to a single instrument - here, Vodafone on the simulated `RDF` service:

```
java -cp client.jar:libs/* com.metafluent.examples.simplesub.SimpleSubscriber \
     -connect localhost:8900 \
     -context com.metafluent.jms_context.mds \
     RDF.VOD.L
```

You will first see an **image** - a full snapshot of the instrument's current field values - followed by a stream of **updates** as the simulator changes those values. The default rate is deliberately modest and human-readable: this is a "does it work?" check, not a load test. (Elastic MDS can drive enormous update rates; that belongs in a performance exercise, not here - and a console client printing every update would not keep up.)

Press `Ctrl+C` to stop the subscriber. To learn the subscription model properly - topics, contexts, message types, and how your existing JMS code carries over - see **[[JMS Application Development|Develop-JMS]]**.

---

## Step 7 - Stop the system

From the `consolidated` directory:

```
docker compose down
```

For a completely clean slate before a fresh run, also clear the working directories:

```
rm -rf logs/* data/*
```

---

## Where to go next

- **[[Architecture: Basics|Architecture-Basics]]** - the mental model: what just happened, and the handful of concepts everything builds on.
- **[[JMS Application Development|Develop-JMS]]** - write your own subscribing or publishing application. If you have MetaFluent v5 code, start here - it still works.
- **[[Deployment: Basics|Deployment-Basics]]** - real deployment topologies, and how they differ from this single-host demo.
- **[[Operations: Monitoring & Diagnostics|Operations-Monitoring]]** - seeing what a running system is doing.

---

## Why this isn't how you run it in production

Running the whole system as one container with Docker Compose is perfect for *seeing it work* and understanding the pieces - but it is a convenience, not an architecture. A real deployment separates the services (so each can be sized, placed, and secured independently), runs redundant instances for resilience, and scales elastically under load - which is what container orchestration (Kubernetes) is for. Compose on one host gives you none of those properties. It is an on-ramp, not a destination. See **[[Deployment: Basics|Deployment-Basics]]** for the real options and the trade-offs between them.
