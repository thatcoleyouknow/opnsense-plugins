# ctrld

## Introduction

[ctrld](https://github.com/Control-D-Inc/ctrld) is a DNS forwarding proxy
from Control-D. This plugin gives it a native OPNsense GUI and runs it
alongside the existing Dnsmasq service, rather than replacing it: ctrld
takes over the client-facing DNS listener role, and Dnsmasq keeps handling
DHCP unchanged while also answering reverse (`*.in-addr.arpa`) and local
`internal` zone lookups on its own loopback DNS port. Unbound has no role
in this architecture and can be disabled entirely — see the
[hybrid DNS how-to](hybrid-dns-howto.md).

Unlike Unbound, ctrld's policy engine can route DNS queries to different
upstream profiles based on the source network, and can tag outgoing
DNS-over-HTTPS requests with per-client metadata (IP/MAC/hostname). This
plugin exists to make that possible with NextDNS specifically: a separate
NextDNS profile per VLAN, with individual devices distinguishable in
NextDNS's own dashboard and logs. Unbound's forward-zone model cannot do
this — forward-zone selection in Unbound can't vary by source client or
network, full stop.

## Why this design

**Why not just run multiple independent validating resolvers** (Unbound or
PowerDNS Recursor instances), each statically bound to one interface with a
single fixed forward-zone to one NextDNS profile, instead of adding a new
plugin? That alternative was considered and deliberately not chosen. It
preserves full end-to-end DNSSEC validation and achieves per-VLAN profile
separation, but it structurally cannot achieve per-device metadata tagging
inside NextDNS's own dashboard, since that capability inherently requires
the dynamic per-query routing this alternative avoids by design. It's also
not a "just use what's already there" shortcut: OPNsense's native Unbound
plugin has no multi-instance support today (it manages exactly one merged
configuration via `.opnsense.d` includes), so this alternative would itself
require comparable new plugin infrastructure to become GUI-manageable.

## DNSSEC

ctrld is a forwarding proxy and does not independently validate DNSSEC
locally. NextDNS does validate DNSSEC on its own infrastructure and blocks
responses with invalid signatures or on zones that aren't properly signed,
so validation isn't absent from the pipeline — it happens upstream instead
of locally.

This makes the trust model **hop-by-hop** (trusting NextDNS's validation and
infrastructure integrity) rather than **end-to-end** (independently
verifiable locally regardless of any intermediate party). That's a real
difference, but not an unusual posture: most consumer encrypted-DNS tooling,
including AdGuard Home's typical configuration, works the same way — its
DNSSEC option sets the DO bit and surfaces the upstream's AD bit rather than
validating against a local trust anchor.

> **Note**
> Don't try to "fix" this by inserting Unbound as a hop between ctrld and
> NextDNS. That would strip the per-client metadata ctrld attaches to
> outgoing DoH requests and defeat the entire reason this plugin exists.

## Installation

Once the plugin's files are in place (see the repo
[README](../../../README.md) for the current dev-loop deployment process —
there's no `pkg install os-ctrld` yet), a new **Services → ctrld** menu
entry appears. It requires that `ctrld` itself is already installed and
runnable at `/usr/local/bin/ctrld` — this plugin manages an already-present
binary, it does not install one (see **Known limitations** below).

## Settings

### General page

| Field | Description |
|---|---|
| Enable ctrld | Starts ctrld as the client-facing DNS listener on the interfaces configured under the Listeners page. Dnsmasq keeps running unchanged. |
| Log level | Verbosity of ctrld's own service log. |
| Local-zone resolver host/port | Where `*.in-addr.arpa` and `internal` queries are delegated to — normally Dnsmasq's own loopback DNS listener. See the [hybrid DNS how-to](hybrid-dns-howto.md). |
| Enable caching | Caches resolved responses in ctrld itself for each record's own TTL. On by default. |
| Cache size | Maximum number of cached records. |
| Cache TTL override | 0 respects each record's real TTL; a positive value (seconds) overrides it. |
| Serve stale on failure | Keeps answering already-cached names from a stale cache during an upstream outage, instead of failing outright. On by default; requires caching to be enabled. |

### Listeners page

One row per client-facing bind point. Each listener is bound to a specific
interface (never "all interfaces"/`0.0.0.0`), IP version, and port. A
special "Loopback (127.0.0.1 / ::1)" interface option is also offered, for
routing the firewall's own DNS through ctrld -- see the
[hybrid DNS how-to](hybrid-dns-howto.md#7-optional-route-the-firewalls-own-dns-through-ctrld-too).

A single listener binds one address, so a VLAN that needs both IPv4 and
IPv6 client-facing DNS needs two listener rows (same interface, same port,
different IP version).

| Field | Description |
|---|---|
| Enabled | Whether this listener starts with the service. |
| Description | Label shown in the list and used as the policy name in the generated config. |
| Interface | The specific interface/VLAN to bind to, or Loopback for the firewall's own DNS. |
| IP version | IPv4 or IPv6 -- which of the interface's addresses (or which loopback address) to bind. |
| Port | Usually 53. Checked against Unbound's/Dnsmasq's own bound ports on save, as a defensive check in case either is still running on that interface. |

### Upstreams page

One row per upstream resolver profile — typically one NextDNS profile per
VLAN, plus one entry representing Dnsmasq for local-zone delegation.

| Field | Description |
|---|---|
| Enabled | Whether this profile is available as a routing target. |
| Name | Label used in policy rules and the generated config. |
| NextDNS profile ID (quick-add) | Paste a bare profile ID to auto-fill Type/Endpoint for a NextDNS DoH3 upstream. |
| Type | `doh`, `doh3`, `dot`, or `legacy`. |
| Endpoint | URL for `doh`/`doh3`, `host[:port]` for `dot`/`legacy`. |
| Timeout | Upstream response timeout, in milliseconds. |

### Policies page

Maps a listener + match (CIDR / domain / MAC) to an upstream profile. The
primary use case is one row per VLAN, routing that VLAN's CIDR to a
dedicated NextDNS profile; domain-match rows handle local-zone delegation.

| Field | Description |
|---|---|
| Enabled | Whether this rule is applied. |
| Description | Label shown in the list. |
| Listener | Which listener this rule applies to. |
| Match type | `cidr` for VLAN/network routing, `domain` for split-horizon delegation (e.g. `*.in-addr.arpa`, `internal`), `mac` for per-device rules. |
| Match value | The CIDR, domain, or MAC address to match, depending on match type. For a `cidr` rule, this is filled in automatically from the selected listener's own interface, and refills every time you change the listener -- fully editable/overridable, not a locked value. For a `domain` rule, ctrld matches the value *exactly* -- it does not fall back to a suffix match. `example.com` matches only `example.com`, not `foo.example.com`; to also cover subdomains (at any depth), add a separate `*.example.com` wildcard rule. |
| Upstream profile | Where matching queries are routed. |
| Fallback upstream | Optional. Tried only if the primary upstream above times out or returns SERVFAIL -- not on every query. Leave blank for no fallback. |

Below the grid, **Create local-zone delegation policies** is a guided
shortcut: it creates an Upstream row for Dnsmasq (using the General page's
host/port) plus one pair of Policy rows *per enabled listener* — one
delegating `168.192.in-addr.arpa`, one delegating `internal`, both to that
Upstream — and reloads the grid above so the new rows show up immediately.
It reuses an existing "Local resolver" Upstream row if one is already
there, rather than creating a duplicate, so it's safe to click again after
adding a new listener (see the
[hybrid DNS how-to's optional loopback-listener step](hybrid-dns-howto.md#7-optional-route-the-firewalls-own-dns-through-ctrld-too)
for a case where that matters). `168.192.in-addr.arpa` covers the common
`192.168.0.0/16` home range specifically; add further reverse-zone Policy
rows by hand for other private ranges (`10.0.0.0/8`, etc.). Equivalent by
hand: an Upstream row named "Local resolver", type `legacy`, endpoint
matching the General page's local-zone resolver host/port, and one
`domain`-match Policy row per zone per listener.

Below that, a second quick-add does the same thing for an arbitrary
domain: enter a domain (e.g. `example.com`), and **Add domain delegation
policy** creates one Policy row per enabled listener, routed to the same
"Local resolver" Upstream (reused/created exactly as above). **Include
subdomains** is checked by default and adds a second `*.<domain>` wildcard
row alongside the exact one, per the exact-match caveat above -- uncheck
it if you specifically want only the bare domain delegated.

### Discovered Clients page

Mirrors `ctrld clients list` output so you don't need SSH to see what
ctrld has seen.

## Log

**Services → ctrld → Log File**. Shows ctrld's own service log (`/var/log/ctrld.log`, set via
`log_path` in the rendered config -- not user-configurable), newest line
first, as a searchable/sortable grid -- the same search box, row-count
selector, pagination, and refresh icon every other grid in this plugin
(and other OPNsense plugins' own Log File pages) already has, rather than
a static block of text. This is the first place to look when something
doesn't seem to be working: an empty log after enabling the service
usually means ctrld never actually started.

## Known limitations

- **No FreeBSD port for `ctrld` yet.** It's distributed only as a manual
  binary download from Control-D's GitHub releases. This plugin assumes
  `ctrld` is already installed, the same posture `dns/dnscrypt-proxy` takes
  toward its own port dependency. Keeping the binary current is therefore
  your job; see
  [`engineering-notes/ctrld-binary-upgrades.md`](engineering-notes/ctrld-binary-upgrades.md)
  for a safe upgrade procedure, a post-upgrade health checklist, and a log
  of what each upgrade changed.
- **`ctrld clients list` output parsing.** ctrld has no JSON/API mode for
  client discovery, so `ClientsController::searchAction()` parses its
  human-readable table: a box-drawn ASCII table (`+---+` border lines,
  `|`-delimited cells), with columns named IP/Hostname/Mac/Discovered
  (verified against a live instance's real output -- an earlier version of
  this parser assumed a plain whitespace-aligned table with a "Source"
  column instead, which matched nothing and left the page empty). If a
  future `ctrld` version changes this table format again, the parser will
  need updating the same way -- run `ctrld clients list` directly (SSH) to
  compare its real output against the parser's assumptions.
- **The generated `ctrld.toml` matches ctrld's documented config shape**
  (`networks`/`rules` arrays, multi-upstream fallback lists,
  `failover_rcodes`) verified against ctrld's own `docs/config.md`, by
  rendering the template against sample data and parsing the result as
  TOML, and (as of the WireGuard-listener incidents documented in
  [`docs/engineering-notes/incident-postmortems.md`](engineering-notes/incident-postmortems.md))
  by a live `ctrld` instance actually consuming it in production. Still
  worth a spot-check of the rendered config
  (`/etc/controld/ctrld_active.toml` -- the patched runtime config ctrld
  actually reads, not the pristine `/etc/controld/ctrld.toml` render) the
  first time you enable a new listener type.
- **Log rotation only happens on restart, not on a schedule or size
  limit.** ctrld opens `/var/log/ctrld.log` once at startup and holds
  that file handle for the life of the process -- it has no built-in
  size-based rotation, and doesn't respond to any signal that would make
  it reopen the file (confirmed by reading ctrld's own Go source). What
  it *does* have: every time it starts (`service ctrld restart`, a
  reboot, or `daemon -r` respawning it after a crash), it backs up
  whatever was in `ctrld.log` to `ctrld.log.1` (overwriting any previous
  `.1`) before starting a fresh, empty log -- so a restart is a real,
  working rotation, just an unscheduled one with a single generation of
  history. An external `newsyslog.conf` entry that renames/compresses the
  file out from under ctrld's open handle without also restarting ctrld
  was tried and reverted -- that just blanks the Log File page, since
  ctrld keeps writing into the now-unlinked file instead of the new one.
  See the gotcha in
  [`docs/engineering-notes/gotchas.md`](engineering-notes/gotchas.md) for
  the full investigation, including the newsyslog `R`-flag approach
  (rotate, then restart ctrld to reopen) that would give this a real
  size/schedule trigger, not yet implemented. Until then, size is only
  ever bounded by how often the service happens to restart -- keep an eye
  on `/var/log/ctrld.log` if you run at `debug` level for an extended
  stretch without restarting.
- **No DNS Rebinding Protection.** Unbound's `private-address`/
  `private-domain` options have no equivalent in this plugin. If you relied
  on Unbound for this, NextDNS has its own rebinding-protection toggle in
  its dashboard's Security settings.
- **IPv6 listeners are unverified against a live `ctrld` instance.**
  Selecting "IPv6" for a listener's IP version resolves the interface's
  `ipaddrv6` (or `::1` for Loopback) and passes it straight through as
  ctrld's listener `ip` value -- this is standard for Go network code and
  should work, but ctrld's own docs don't show an explicit IPv6 listener
  example to confirm against. Spot-check `/etc/controld/ctrld.toml` and
  that the service actually starts, the first time you use it.
- **HA/CARP config sync covers config.xml, not the ctrld binary itself.**
  This plugin registers a `ctrld_xmlrpc_sync()` hook (System > High
  Availability > Settings) so `Services > ctrld`'s configuration syncs to
  a CARP backup node the same way core services' config does. That does
  *not* install the `ctrld` binary on the backup node -- it's still your
  responsibility to have it present there too (same posture as the
  primary; see the FreeBSD-port note above). Each node's own
  `patch_listener_ips.php` resolves its own live interface addresses
  independently after sync, which is the correct behavior -- a backup
  node's WireGuard/DHCP-assigned interfaces have their own addresses, not
  the primary's.

## Troubleshooting

**A new/changed menu entry doesn't appear after redeploying files.**
OPNsense caches the merged menu/ACL XML to disk
(`/var/lib/php/tmp/opnsense_menu_cache.xml`) with a 1-hour TTL. A real
`pkg install` flushes this automatically via `rc.configure_plugins`; a
manual file sync doesn't. Run `/usr/local/etc/rc.configure_plugins` (or wait
out the hour) after copying files — `dns/ctrld/tools/deploy-dev.sh` already
does this for you.

**Discovered Clients shows devices that don't match anything on your
network, and restarting ctrld doesn't clear them.** ctrld's client
discovery doesn't only watch the lease file this plugin configures
(`dhcp_lease_file_path` in Settings) -- it also unconditionally tries
roughly a dozen more hardcoded, platform-specific lease-file paths
(OpenWrt, Merlin, UDM/UDR, Synology, Tomato, EdgeOS, Firewalla, plus
OPNsense/pfSense's own legacy ISC `dhcpd` and Kea paths), silently
ignoring whichever don't exist. If this box ever ran a different DHCP
server before settling on the one it uses now, a leftover, real (not
empty) lease file at one of those other paths gets picked up too --
and re-read fresh on every restart, which is why restarting doesn't help.
Check for stale lease files at (among others)
`/var/dhcpd/var/db/dhcpd.leases` (ISC `dhcpd`) and
`/var/lib/kea/dhcp4.leases` (Kea) -- if one has real, unexpected content,
confirm that DHCP server isn't actually in use (`service dhcpd status` or
equivalent) and move the stale file aside.

**Config validation flags a listener as conflicting with Unbound/Dnsmasq.**
This is a live check against those services' own config models — resolve
the actual conflict (usually: Unbound is still enabled and bound to the
same interface/port a listener wants; disable it per the
[how-to](hybrid-dns-howto.md#8-disable-unbound-optional-cleanup)) rather
than working around it.

**A listener on a WireGuard/OpenVPN/DHCP/PPPoE/other dynamic-address
interface won't start, or one bad listener seems to take every other
listener down too.** Those interface types don't store a fixed, always-valid
address the way a static VLAN's `<ipaddr>` does -- some store nothing at
all (WireGuard, OpenVPN: config.xml has no `<ipaddr>` element, which
renders as the literal string `ip = 'None'`), others store one of
`interfaces.inc`'s own placeholder strings instead (`dhcp`, `pppoe`,
`track6`, `slaac`, `dhcp6`) -- so the config template alone can't resolve
any of them. `rc.d/ctrld`'s `start_precmd`/`reload_precmd` runs
`opnsense/scripts/OPNsense/Ctrld/patch_listener_ips.php` immediately before
ctrld starts, which checks each listener's rendered `ip` value with
`is_ipaddr()` (catching all of the above, not just the literal `'None'`
case), resolves it via the same `get_interface_ip()`/`get_interface_ipv6()`
every core OPNsense service uses, and — critically — *removes* (rather than
starts with an invalid address) any listener whose interface has no live
address yet, so one interface being down can't crash ctrld's single
process and take every other listener with it.

This patching happens on a separate runtime file, not the Jinja2-rendered
one: ctrld actually reads `/etc/controld/ctrld_active.toml`, which
`patch_listener_ips.php` regenerates fresh from `/etc/controld/ctrld.toml`
(the pristine, unpatched render -- inspect this one to see the raw
placeholder values) on every start/restart/reload, specifically so a plain
`service ctrld restart` re-attempts resolution too, not just a full Apply.
Deliberately not under `/var/run` -- that's cleared on every boot, which
would leave ctrld with no config at all after a reboot rather than the
last known-good one. To confirm the patch actually ran:
`/etc/controld/ctrld_active.toml` should never contain an unresolved
placeholder for a listener whose interface is actually up -- if it does
(or the file's missing entirely), the precmd
hook didn't fire or failed; check `/var/log/messages` for `ctrld:
patch_listener_ips.php failed: ...` or `ctrld: listener count mismatch
...`.

**The firewall itself still seems to be using another DNS server after
pointing System DNS servers at ctrld's loopback listener.** Check
**System → Settings → General → "Allow DNS server list to be overridden by
DHCP/PPP on WAN"** -- it's on by default, and when it is, your ISP's
DHCP-assigned DNS servers get written into `/etc/resolv.conf` ahead of
whatever's manually configured. Uncheck it. See the how-to's
[loopback-listener step](hybrid-dns-howto.md#7-optional-route-the-firewalls-own-dns-through-ctrld-too).

**The service-status widget (top of the page) goes blank/hidden whenever
ctrld isn't running.** Root cause (found by a later maintainer-level
review, now fixed): `rc.d/ctrld status` exits 1 when the service is
stopped -- correct rc.subr behavior -- but configd's `script_output`
action type runs every command with `check=True` by default, so that
non-zero exit raised `CalledProcessError`, which configd swallowed into
the literal string `"Execute error"` instead of ctrld's real status text.
`statusAction()` didn't recognize that string, so the widget landed in an
`unknown` state it doesn't know how to render. Fixed by adding `; exit 0`
to `actions_ctrld.conf`'s `[status]` command (same pattern OPNsense
core's own `dns/dnscrypt-proxy` plugin already uses), so a stopped ctrld
now reports its real "not running" status instead of an opaque error. If
you're still seeing this on an up-to-date checkout, check **Services →
ctrld → Log** and `service ctrld status` / `ps aux | grep ctrld` directly
-- something else is likely wrong (ctrld binary missing, malformed
`ctrld.toml`, a port conflict).

**A newly-added action (e.g. the Log page) returns "Action not allowed or
missing."** configd (`processhandler.py`'s `ActionHandler.load_config()`)
reads every `actions.d/actions_*.conf` file exactly once, at its own
process startup -- not per-request, and not on file change. Syncing a
changed `actions_ctrld.conf` to disk (e.g. via `deploy-dev.sh`) has no
effect on an already-running configd until it's restarted: `service
configd restart`. `deploy-dev.sh` does this automatically as of the
version in this repo; if you're seeing this on an older checkout, restart
configd by hand.

**Discovered Clients stays empty despite the service running.** Check in
this order: (1) has any client on a configured VLAN actually sent a DNS
query through a ctrld listener yet -- if nothing's queried through it,
there's nothing to discover, which is correct behavior, not a bug; (2)
ctrld's own DHCP-lease-based client discovery (`discover_dhcp`, on by
default) relies on finding a lease file -- its own "common file
locations" auto-discovery has no reason to know OPNsense's specific
paths, which is why this plugin's template explicitly sets
`dhcp_lease_file_path`/`dhcp_lease_file_format` to
`/var/db/dnsmasq.leases` (confirmed as dnsmasq's actual FreeBSD-default
lease file on a live box -- `ps auxww | grep dnsmasq` showed no
`--dhcp-leasefile` override, and that file's mtime tracks real DHCP
activity while OPNsense's other two lease-adjacent paths sat stale);
(3) even once found, `discover_refresh_interval` defaults to 120 seconds,
so allow a couple of minutes after traffic flows before expecting to see
anything; (4) if `ctrld clients list` (SSH) shows real rows but the UI
still doesn't, that's a parser mismatch -- see the known limitation above
for the exact table format the parser expects, and compare against what
your version of `ctrld` actually prints.

**`service ctrld stop` appears to succeed but a new ctrld process is
running again moments later, and/or `service ctrld start` fails with
"process already running, pid: -1".** `rc.d/ctrld` runs ctrld under
`daemon(8)` with `-r` (auto-restart on exit) for resilience. Confirmed
against `daemon(8)`'s own man page: the `-p`/`--child-pidfile` flag records
the *child's* PID, and rc.subr's stop action only knows how to signal
whatever PID is in the tracked pidfile -- so with only `-p` set, `stop`
kills the child, but the still-running daemon(8) *supervisor* process
(separate from the child, visible in `ps` as `daemon: ...(daemon)`)
immediately respawns it per `-r`, since nothing ever told the supervisor
itself to stop. Fixed by also passing `-P`/`--supervisor-pidfile` and
pointing rc.subr's own `pidfile`/`procname` at the *supervisor*, not the
child -- confirmed via the same man page that signaling the supervisor
correctly forwards the kill to the child first, with no restart. If
you're on an older checkout, this may explain the earlier `/etc/controld/
ctrld.toml` mystery too: with `stop` not actually working, a stale ctrld
process could have kept running on whatever config it loaded at its own
last real start, regardless of how many times the file was correctly
regenerated afterward, or how many "reload" calls followed. Redeploy and
retry the stop/reload/start sequence from scratch.
