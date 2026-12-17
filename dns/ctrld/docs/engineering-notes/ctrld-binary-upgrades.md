# ctrld binary upgrades

This plugin manages an already-installed `ctrld` binary; it never installs
or updates one (see `docs/ctrld.md`'s Known limitations -- there's no
FreeBSD port, same posture `dns/dnscrypt-proxy` takes). So the binary's
version is entirely the operator's responsibility, and this file is where
that gets tracked: how upgrades are done and why that way, a dated log of
each one, and what upstream changed that matters to this plugin.

Newest entry first in the log. Add a new entry every time the binary on the
production box changes.

## How upgrades are done, and why

Upgrades use a small, hand-run, **local-only** shell script (deliberately
not committed to this repo -- it's the operator's own maintenance tooling
for their own router, not part of the plugin). The design is what matters,
because each rule exists because of something that nearly went wrong:

1. **Download, verify the checksum, extract, and prove the new binary runs
   -- all *before* the running service is touched.** The release publishes
   a `checksums.txt` alongside the tarballs; compare against it with the
   base-system `sha256 -q`. Then execute the extracted binary once
   (`--version`) while ctrld is still serving DNS. Anything that can fail
   cheaply (wrong architecture, truncated download, a changed tarball
   layout, a changed CLI) fails here, with DNS untouched.
2. **Only then: stop, swap, start.** The new binary is staged in
   `/usr/local/bin` itself (same directory as the real one) and moved into
   place with `mv`, so the swap is an atomic same-filesystem rename, not a
   partial overwrite. The old binary is copied to a timestamped
   `ctrld.bak.*` first.
3. **Automatic rollback** if `service ctrld start` / `status` fails after
   the swap: restore the backup and start again.
4. **A human still has to look afterwards.** `rc.d/ctrld` runs ctrld under
   `daemon -r`, which respawns a crashing child; a crash-looping binary can
   therefore still report "running" from `service ctrld status` (see
   gotchas.md's `daemon(8)` section). The script can't distinguish that
   from healthy, so the post-upgrade checklist below is not optional.

### Post-upgrade health checklist

Run on the router after every upgrade:

- `ctrld --version` reports the expected tag.
- Exactly one `daemon` supervisor and one `ctrld run --config
  /etc/controld/ctrld_active.toml` child in `ps`.
- `/var/run/ctrld.pid` (the child) is the same PID before and after a
  5-second sleep -- not respawning.
- `sockstat -4 -6 | grep ctrld` shows port 53, TCP **and** UDP, on every
  configured listener address. The WireGuard listener is the one to look
  for specifically; it's the interface class that caused this project's two
  real outages.
- `tail /var/log/ctrld.log` shows live queries answered `NOERROR` (real
  client traffic is a better end-to-end test than a synthetic query).
- `grep -E '^\s*\[(listener|upstream)\.' /etc/controld/ctrld_active.toml`
  shows plain-integer keys (required since 1.5.11).
- `ctrld clients list` still populates; compare against the Discovered
  Clients page.
- Refresh the GUI page (SSH-driven restarts don't update the service
  buttons live).

### Why not ctrld's own `ctrld upgrade` / `ctrld rollback`?

ctrld has built-in `upgrade` (and, since 1.5.11, `upgrade --version` and
`rollback`). Reading the source of `initUpgradeCmd()` in
`cmd/cli/commands.go`: it reads ctrld's config, builds ctrld's own
router/service integration, checks whether ctrld's *own* service install
exists, and (when it does) stops that service and calls `router.Cleanup()`
and `resetDNS()` around the swap. This plugin deliberately bypasses all of
that (it runs
`ctrld run` under `rc.d` + `daemon(8)`, with a patched runtime config), so
the behavior of `upgrade` against this setup is unknown and, on a live
router, not worth finding out by experiment. Not tested; not used. The
hand-rolled script already provides the same checksum + rollback
properties with behavior we understand.

## Upgrade log

### 2026-12-17: v1.5.7 -> v1.5.13

**Why now:** a periodic check found six releases (1.5.8 to 1.5.13) since
the last deploy. No update was urgent -- none of the six release notes cite
a CVE -- but several fixes touch things this plugin relies on.

**Security-relevant, as it applies to a FreeBSD router** (the "Security"
sections in 1.5.8/1.5.9 are about DNS64 AD-bit handling, log redaction, and
Active Directory/plaintext-fallback leaks on macOS and Windows, which don't
apply here):

- **1.5.13: the dnsmasq MAC-address EDNS option is now stripped from
  replies and from the cache.** ctrld forwards the client's MAC upstream,
  and an upstream could echo that option back; the response cache would
  then serve the *first* client's MAC to other clients asking for the same
  name. This plugin enables caching by default and sends per-client
  metadata, so it applied. Stays on the LAN, but it was a real
  cross-client leak.
- **1.5.11: memory leak when DoH/DoH3 upstream transports are replaced**
  (e.g. after a network change), plus several data races around config
  reload and a few crashes (a config with no listener, router cleanup, a
  reload that drops a listener). Relevant to a long-uptime router.
- 1.5.9: `golang.org/x/net` bumped to v0.60.0 with Go 1.26.

**Behavior changes that touch this plugin:**

- **1.5.13: ctrld now starts when the configured DHCP lease file doesn't
  exist yet** (dnsmasq creates it only after its first lease). Before, a
  missing file at boot -- e.g. after a power cut -- made ctrld refuse to
  start with "invalid config", taking all DNS down. We point at
  `/var/db/dnsmasq.leases` explicitly (see gotchas.md), so we were exposed
  in principle. `/var/db` normally persists across reboots, so it was
  probably rare in practice; not verified either way.
- **1.5.11: listener and upstream keys must be plain integers.** `[listener.01]`
  or `[listener.main]` now fail the start (exit 59). Our template emits
  `[listener.0]`..`[listener.N]` and `[upstream.0]`..`[upstream.N]` from a
  Jinja counter, so it's compatible; verified on the live rendered config
  after the upgrade.
- **1.5.11: `ctrld reload` / `SIGUSR1` is refused when the new config would
  drop a running listener** (ctrld keeps the old config; `ctrld reload`
  restarts the service instead). This plugin's `[reload]` action and
  `rc.d/ctrld`'s `reload` go through `ctrld reload`, so removing a listener
  and then reloading can now cause a brief restart rather than a
  hot-reload.
- **1.5.12: cache lifetime is the smallest record TTL in the answer** (was
  the first record's TTL, applied to every record, so a long CNAME TTL could
  stretch a short CDN TTL), and **UDP answers are truncated to the client's
  EDNS buffer size** (512 bytes without EDNS) with TC set. Expect slightly
  more upstream queries; more correct answers.
- **1.5.11: every log line is redacted before it reaches any output**
  (URL userinfo/paths/queries, the `*.dns.controld.com` resolver ID, etc.).
  The Log page keeps unparseable lines verbatim, so no parser change was
  needed.
- 1.5.12: DHCP lease files that the DHCP server replaces by rename are now
  kept under watch (client names/addresses stay current).
- 1.5.8: every NextDNS endpoint under `nextdns.io` is now recognised, so
  those upstreams also receive client info.

**New options upstream added that this plugin does not expose yet** (a
possible future feature, not needed now): `cache_negative_ttl`,
`cache_servfail_ttl`, `cache_ttl_min`, `cache_ttl_max` (1.5.12; note
`cache_ttl_min` also stretches a block answered with an address record),
and `--log-level` (1.5.12; irrelevant here since the template always sets
`log_level` explicitly).

**Method:** the local upgrade script described above, default version
changed to 1.5.13, run on the router.

**Verified afterwards** (health checklist above): `ctrld --version` =
v1.5.13; one supervisor + one child; child PID stable over 5 seconds; port
53 TCP+UDP bound on all six listener addresses (four VLANs, WireGuard,
loopback), identical to the September check; real client queries answered
`NOERROR`; client-info headers still sent upstream; ctrld's startup DNS
self-loop check clean; rendered config keys all plain integers.

**Not verified at the time of writing:** the `ctrld clients list` output
and a warn/error grep of the log were not reported back. Behavior of the
plugin's own pages (Discovered Clients, Log) on 1.5.13 was not separately
exercised beyond that.

**Also set up:** a monthly scheduled check of the upstream releases page
(runs on the 1st of each month, read-only, reports anything newer than the
version recorded in its prompt). It needs the app open and the computer
awake; update its baseline version after each upgrade logged here.

### 2026-09-07: previous version -> v1.5.7

The version being replaced wasn't recorded -- an argument for this log
existing. v1.5.7 (released 2026-09-01) was picked as the then-latest
release; the motivating item was the v1.5.3 (2026-06-22) security release
(quic-go bump for CVE-2026-40898, oversized DoH/DoH3/DoQ response
rejection, DoQ framing validation), which the installed version may
have predated.

This upgrade is where the script's design was earned. The first draft had
two real bugs, both caught by the "prove the new binary runs *before*
touching the service" rule, or by looking before running:

- **The release tarball is not flat.** The binary sits at
  `dist/ctrld_<ver>_freebsd_<arch>/ctrld`, not at the top level. The first
  draft installed from a hard-coded top-level path, which would have failed
  *after* `service ctrld stop` and left DNS down until someone noticed. Found
  by listing the real tarball (`tar -tzf`) before shipping the script; the
  script now locates the binary with `find`.
- **There is no `ctrld version` subcommand.** It's the `--version` flag on
  the root command (cobra's auto-generated flag from the `Version` field set
  in `cmd/cli/cli.go`). The first draft used the subcommand; on the real box
  the pre-flight sanity check failed with `unknown command "version"`
  *before* the service was stopped -- nothing was touched. Exactly the
  failure the ordering exists to absorb.

Verified afterwards: `v1.5.7`, supervisor + child, PID stable, port 53 on
all six listeners, `NOERROR` replies from real clients.

Also worth keeping from that session: a release's asset list and tarball
layout are facts to **check against the real release**, not assume from
convention, before writing the script that depends on them.
