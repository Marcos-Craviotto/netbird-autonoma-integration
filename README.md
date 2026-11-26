## 👋 Autonoma × NetBird: a test-data endpoint

Hey! This is a fork of [NetBird](https://github.com/netbirdio/netbird) (an open-source VPN) that adds one thing: an endpoint that lets [Autonoma](https://github.com/Autonoma-AI/autonoma)'s AI agents spin up a full test scenario in NetBird before an E2E run and wipe it clean afterwards.

I built it while working as a Forward Deployed Engineer at Autonoma AI. It's written in Go on top of the [Autonoma Test Planner SDK](https://github.com/Autonoma-AI/sdk). I sent it upstream as a PR, but it didn't get merged (fair enough, it's pretty specific), so it lives here.

**→ [See the whole diff](https://github.com/netbirdio/netbird/compare/main...Marcos-Craviotto:netbird-autonoma-integration:autonoma-test-data-endpoint)** · the code lives in [`management/server/http/handlers/autonoma`](management/server/http/handlers/autonoma)

### Demo

Autonoma's test flow running on a PR:

https://github.com/user-attachments/assets/a148a844-973c-456a-a607-efc26e804a16

### Why this exists

A bit of context on NetBird first: it connects your machines over WireGuard® tunnels into a private network, and a central management service decides who can reach what (peers, groups, access policies, DNS, routes). All of that together is what a test *scenario* has to set up.

Autonoma's agents run E2E tests against a preview deployment. Every run needs a realistic scenario to be there when it starts, and to be completely gone when it ends. Doing that through the public REST API meant dozens of calls per run, in the right order, and if a run died halfway through, nothing made sure the cleanup ever happened.

So instead: one endpoint that does the whole thing.

### What I built

- **`POST /api/autonoma`**, with three actions: `discover` (here's what I can create), `up` (create this scenario) and `down` (delete it).
- **It's off unless you opt in.** The route only mounts when `AUTONOMA_SHARED_SECRET` and `AUTONOMA_SIGNING_SECRET` are both set (and different). A normal NetBird deployment never even serves it.
- **Every request is HMAC-signed** over its exact body. The teardown token that `up` returns is signed with a second secret that never leaves the server, so a `down` can only delete what its own `up` created.
- **27 factories** covering accounts, users, PATs, invites, groups, setup keys, peers, policies, posture checks, routes, DNS, networks, the reverse proxy and the agent network.
- **The factories go through NetBird's own managers**, not raw inserts. That way peers get real overlay IPs and DNS labels, policies bump the network serial, and users actually exist in the embedded IdP. Otherwise the tests would be poking at data the product never produces, which kind of defeats the point.
- **Teardown deletes the account and everything hanging off it**, including stuff a test created mid-run. The few tables without a GORM association get scoped, idempotent deletes.
- **A preview image**: a multi-stage Dockerfile plus an entrypoint that writes `config.yaml` when the container starts, because a preview's URL doesn't exist until deploy time.

**Hardening after review.** A review pass caught a few real holes, and I fixed them. The body was read before the signature check with no size cap, so now it's a 413 instead of unbounded memory. Teardown wasn't scoped: the shared secret alone was enough to delete *any* account, and now it only touches accounts created in the same run. I also added validation the factories were taking on trust, since seeding goes around the REST handlers' checks.

### Does it work?

Yep. I ran it against a real server: a scenario with ten models seeds and then tears down back to zero rows. The unit tests run with:

```bash
go test ./management/server/http/handlers/autonoma/...
```

If you want to run the preview image yourself:

```bash
docker build -f infrastructure_files/preview/Dockerfile -t netbird-preview .
docker run -p 8080:8080 \
  -e NB_PREVIEW_PUBLIC_URL=http://localhost:8080 \
  -e AUTONOMA_SHARED_SECRET=change-me \
  -e AUTONOMA_SIGNING_SECRET=change-me-too \
  netbird-preview
```

The other knobs (Postgres URL, bootstrap admin, encryption keys…) are documented at the top of [`entrypoint.sh`](infrastructure_files/preview/entrypoint.sh).

---

This is a fork of [netbirdio/netbird](https://github.com/netbirdio/netbird). For what NetBird is and how to run it, see the [original README](https://github.com/netbirdio/netbird#readme).
