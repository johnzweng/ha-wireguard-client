# johnzweng fork

Fork of [DerGary/ha-wireguard-client](https://github.com/DerGary/ha-wireguard-client),
used for an unattended Home Assistant OS box (raspifranjo) that keeps a WireGuard
tunnel to our own server.

Differences to upstream:

- `wireguard_client/config.yaml` has **no `image:` key**: the Supervisor builds the
  app locally from this repository's Dockerfile (base image pinned by digest), so
  the code that runs is exactly the reviewed code here, not a prebuilt upstream image.
- `repository.yaml` / `url` point to this fork.
- **1.0.6:** `wireguard/run` rebuilds the tunnel (new random source port) after
  `REBUILD_AFTER=300` s without a working connection. Root cause seen 2026-11-28:
  router and Pi powered on together → the router kept a broken NAT entry for the
  tunnel's source port, kept alive by WireGuard's own retries; upstream only
  re-resolves the endpoint (same port) and never recovered. Candidate for an upstream PR.
- Fork versions may run ahead of upstream (needed so the Supervisor offers the update).

Updating from upstream: `git fetch upstream && git diff main upstream/main`,
review, merge, bump `version` in `wireguard_client/config.yaml`, push.
On the box keep **auto update off** for this app and update deliberately.
Every update is a local rebuild on the Pi (a few minutes).

Reviewed upstream commits: e368c03 (v1.0.4, 2026-11-19), 4ff4153 (v1.0.5, base image digest + CI).
