# Hot Hermes on Hermes Agent 1.0.2

**December 11, 2026 — retire Hot Hermes as a switching accelerator.** The
plugin did keep all 12 available server sockets open. It shaved 67 ms
off median activation in the matched Desktop comparison. The median
time to a usable session list went from 3.163 s to 3.226 s, then 3.314 s
after idle. The four short replies showed no gain. The old pool setting
has no effect in 1.0.2. This assessment concerns 0.1.2 at e5bba32.
No release, withdrawal or UI change was made.

## Windows Desktop connected to the live SSH server

**Scope.** Desktop's agent roster, its profile routes, the server's profile
inventory and the running gateway all agreed on **12** SSH agents (the default
and eleven named agents). The gateway reported zero parked agents. The
expected 14 were not reproducible. The local default belongs to a separate
source. No local or duplicate entries were added to reach a count.

The initial local test below missed an important distinction. A single
gateway can serve many agents while Desktop opens a separate WebSocket for
each one. On [SSH gateway attach](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/electron/ssh-shared-profile-backend.ts#L22-L27)
a ticket is bound to the agent's home. [The resolver](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/electron/ssh-shared-profile-backend.ts#L152-L158)
declines to share the primary socket in that case. Read-only SSH checks
found one running gateway, one separate dashboard and, with Desktop
connected, 13 gateway ticket helpers. These helpers issue credentials for
connections. They are not 13 inference backends. The gateway PID stayed
unchanged.

**The old pool file is inert.** Neither `pool-limits` nor `maxBackends`
appeared in the installed 1.0.2 Desktop source or built JS. We reproduced
the existing 10 / 600000 settings unchanged. Desktop held more than ten
sockets simultaneously and dropped others well before ten minutes.
[Secondary sockets](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/store/gateway.ts#L2026-L2082)
have a [30-second minimum lifetime](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/store/gateway.ts#L1844).
[Activity changes and a 60-second sweep](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/app/gateway/hooks/use-gateway-boot.ts#L1587-L1616)
prune unneeded routes. A [retention handle](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/store/gateway.ts#L1338-L1383)
holds a request count that exempts a secondary from pruning. Raising the
old file's limit would not change this logic.

### Measured switches

Used the installed Windows Electron build and its public SDK against the
existing SSH primary, with a separate temporary Desktop data directory.
The same SSH host, user and key path were used without copying stored
tokens. The source on both ends was v1.0.2. The baseline had no Hot Hermes
loaded. The second run used the existing Desktop 0.1.2 file (byte-identical
to the repository before adding a test-only reference to its model) and
the Desktop enable preference. The real model's `keep` action selected every
route. Initial acquisition, verification and the plugin's 2.2 s sampling
delay took **4.407 s**. Some status refreshes returned HTTP 404 for the
optional metrics endpoint. Retention continued.

Each row represents one SSH route in a fixed order. All times are cumulative
milliseconds from the start of [SDK activation](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/sdk/index.ts#L793-L800)
using the same store path as [new chat](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/app/session/new-session-route.ts#L83-L88).
First pass shows **open / session list**. The matched passes show **open /
ping reply / session list**. Open means `ensureAgent` returned on a connected
route. Ping verifies a working active socket. The read was a routed
`session.list` with limit 1. These measure SDK response, excluding UI paint
and transcript rendering. The initial pass includes startup outliers. It
is separate from the repeat comparison. No gateway was intentionally cooled.

| Agent | First pass, off | Repeat, off | Held | Held after idle |
|---|---:|---:|---:|---:|
| 1 | 439.5 / 4330.8 | 186.7 / 2808.2 / 3087.6 | 297.5 / 2893.6 / 3209.6 | 353.8 / 2133 / 2943.6 |
| 2 | 4977.6 / 10397.9 | 265.1 / 2439.9 / 2733.7 | 227.9 / 3109.1 / 3242.8 | 264.3 / 3511.2 / 3635.8 |
| 3 | 280.2 / 2833.9 | 171.8 / 2856.3 / 3000.8 | 164.4 / 2763.2 / 2938.7 | 191.3 / 3200.4 / 3396.3 |
| 4 | 302.9 / 6429.6 | 243.8 / 3135.2 / 3354.2 | 218.8 / 3419.1 / 3668.6 | 202.1 / 2929.8 / 3091.1 |
| 5 | 262.9 / 3491.4 | 244.7 / 2786.1 / 2899.3 | 146.9 / 2871.8 / 3050.1 | 206.8 / 3289.7 / 3510.8 |
| 6 | 256.9 / 3956.7 | 242.4 / 3679.2 / 3845.9 | 149.4 / 3236.9 / 3322.2 | 250 / 3062.2 / 3276.3 |
| 7 | 274.4 / 3477.4 | 276.2 / 3143.9 / 3363.8 | 193 / 3236.9 / 3407.6 | 238.1 / 3413.5 / 3749.2 |
| 8 | 277.1 / 4056.2 | 308.8 / 3476.2 / 3801 | 144 / 3204 / 3419.6 | 212.4 / 2998 / 3210 |
| 9 | 284.3 / 3585.5 | 275.7 / 3148.6 / 3238.1 | 230.3 / 3322.8 / 3450.7 | 196.4 / 3201.2 / 3351.5 |
| 10 | 261.5 / 3284.7 | 270.3 / 2896.4 / 3063.3 | 190.2 / 2746.7 / 2989.2 | 212.4 / 3267.5 / 3355.8 |
| 11 | 265.4 / 4039.1 | 237.7 / 2918 / 3055.8 | 144.2 / 2760.7 / 2985.7 | 254.1 / 2763 / 2963.3 |
| 12 | 277.8 / 3110 | 237.1 / 3433.2 / 3732.1 | 145.7 / 2766.7 / 3042.1 | 218.4 / 2427.7 / 2744.3 |
| **Median** | **277 / 3771** | **244 / 3027 / 3163** | **177 / 3001 / 3226** | **215 / 3131 / 3314** |

After opening all twelve, the first three lists returned in 3151, 2920 and
2733 ms without retention in the first pass. The second and third agents
used new socket objects. In the matched repeat with ping, the first three
revisits took 3115, 2830 and 3113 ms off versus 3732, 3261 and 3397 ms held.
The held revisits reused their sockets. A faster activation did not translate
into a consistent reduction in first useful response time.

We then left Desktop idle with the plugin's ordinary 15-second verification
loop running. All 60 ten-second samples showed all twelve observed WebSockets
open and twelve retained handles. At 615 s all twelve original sockets were
still open. The next full sweep reused the same objects, as did a further
revisit to agents 1–3 (3190, 2995 and 4031 ms through the list). The
unretained comparison used more than ten agents and crossed the actual
pruning interval. Only the held run waited out the old ten-minute setting.

Repeating the original no-ping sequence while held gave medians of
169 ms to activate and 3211 ms through the list. The first unheld sweep
took 3771 ms through the list, including a 10.4 s outlier. The repeat
control (3163 ms even with a ping) suggests that crediting all of the
first-pass difference to retention would overstate the benefit.

### Separating connection reuse from switching

We also took a foreground lease, pinged and read the same list through
`requestProfile` **without changing the active agent**, then released the
short lease. This resembles [routed requests](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/plugins/hermes-bots/canonical-chat.ts#L964-L987).
With Hot Hermes already holding the routes, the medians were 12 ms to
acquire, 69 ms through ping and 128 ms through the list. We disposed of
Hot Hermes and waited 100 s for pruning. Only two of the twelve observed
sockets remained open, while the server still had one gateway and thirteen
ticket helpers. The same sequence then measured 136 / 160 / 195 ms.
This shows a small connection benefit for a direct request (about 67 ms
through the list). It does not explain the multi-second wait during a
foreground switch. This comparison was sequential and the server was live.
The precise source of the remaining delay was not isolated.

Keeping twelve sockets also costs up to 48 verification calls per minute
plus inventory and metrics refreshes. I would investigate the work Desktop
does on active-agent changes before investing in a redesign. A separate
diagnostic tool could report connection state, but a “ready” lease is
insufficient evidence of a ready conversation.

### Four live replies

Sent the same short request for “OK” with no tools to two server agents
in each arm, in fresh hidden test chats. All four replied OK. Times in ms
use first streamed text and completion events. The first column of timings
includes activation and `session.create`. The other two start at
`prompt.submit`, after creation.

| Agent | Run | Open through creation | Submit to first text | Submit to complete |
|---|---|---:|---:|---:|
| 1 | Off | 328 | 2181 | 2463 |
| 1 | Held | 2780 | 2681 | 3309 |
| 3 | Off | 3096 | 2468 | 2719 |
| 3 | Held | 2792 | 2725 | 3244 |

The request timing depends on remote service and session state. One pair
per agent cannot estimate a provider speedup. The canonical gateway rejected
`session.close` as an unknown method after the first reply. We left the
four hidden chats to normal gateway cleanup on disconnect. The server may
retain their history. No existing chats, server configuration, agents or
services were edited, installed or restarted.

### Local rollback

Backed up the original Desktop plugin JS and pool file before testing.
The Desktop instance started with temporary `HERMES_DESKTOP_USER_DATA_DIR`
and `HERMES_HOME` under the worktree, an SDK timing helper and its own
preference store. To undo, release the test model's handles, close that
instance, then remove the worktree's temporary `.validation-home` directory.
No installation into the user's regular Desktop was necessary. We verified
the original plugin and pool file still matched the backups before removing
the test directory. All test ticket helpers exited.

## Earlier isolated local test

This section concerns only the local default agent. Its simulated primary
route cannot establish what happens to SSH secondaries.

### What stays warm

* [Agents](https://hermes-agent.nousresearch.com/docs/user-guide/profiles)
  are separate homes. The installed data root had only the default agent
  under the documented identity-file test. [Desktop](https://hermes-agent.nousresearch.com/docs/user-guide/multi-connection-desktop)
  caches connections, prewarms on hover with SSH restrictions and uses
  persistent local gateways without idle shutdown. The [classic CLI](https://hermes-agent.nousresearch.com/docs/developer-guide/gateway-classic-cli)
  also attaches to a gateway. No CLI path runs our Desktop controller.
* [The SDK](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/sdk/index.ts#L1337-L1381)
  still exposes retention. [Desktop's implementation](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/desktop/src/store/gateway.ts#L1286-L1348)
  returns a no-op release on primary and shared-primary routes. A dedicated
  secondary can keep a socket through multiple calls. That could avoid a
  redial or shift a first launch earlier, especially over SSH. This PC had no
  second local agent to test that case. The earlier eleven-agent shared-host
  trial in [the README](../README.md) found no extra backends.
* [Our controller](../src/page.mjs) calls `retainProfile` then
  [profiles.list](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tui_gateway/methods_profiles.py#L271-L293)
  with session previews off. Every 15 seconds it refreshes the source and
  checks each held route again, up to 44 checks/minute for eleven handles
  plus source reads. The [Python tool](../__init__.py) and [hidden dashboard
  API](../dashboard/plugin_api.py) only sample resources.
* [session.create](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tui_gateway/methods_session.py#L370-L382)
  returns lazy info and [schedules construction](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tui_gateway/session_registry.py#L555-L566)
  after 50 ms. [An immediate request](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tui_gateway/session_registry.py#L342-L354)
  can start it sooner. The live session owns the agent. Separately,
  [messaging gateway cache defaults](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/apps/docs/content/en/developer-guide/gateway-session-lifecycle.md#L556-L568)
  are 128 session keys and one hour idle, subject to memory pressure.
  These limits do not describe the Desktop socket pool. [Hermes 1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)
  also manages eligible provider prompt caches. A roster read sends no prompt.

### Local Windows measurements

Used the installed [v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2)
source (750c82d8) and managed Python 3.14 runtime. Each trial ran in a fresh
process with an empty workspace-local Hermes home, minimal v57 config and
the configured remote model route supplied in memory. Disabled lazy installs
for measured runs. No live home writes, plugin installation or local inference.
These are in-process gateway handler timings, excluding service launch,
Desktop rendering, socket transport, authentication discovery and personal
agent customizations. Cold means first session in that process, not a reboot.

For the controlled comparison, read the roster once in both arms. In the
plugin arm run the actual [RetentionController](../src/logic.mjs) in Node
with a no-op release matching the primary route and bridge its verification
to the installed Python RPC. Keep the handle until trial end. Time
`session.create` through immediate `_sess` readiness with a monotonic clock,
then look up the same session twice and create two more. No prompts in these
trials. Order was plugin/control/control/plugin, then the reverse.

| Measurement in ms | Control | With controller |
|---|---:|---:|
| First session, four trials | 4699, 4585, 4758, 4415 | 4770, 4535, 4547, 4566 |
| First session median | 4642 | 4556 |
| First session mean | 4614 | 4604 |
| New session in warm process, median of eight | 179 | 184 |
| Existing agent lookup, same object | 0.003–0.014 | 0.004–0.014 |
| Extra pre-session probe | none | 2.48–5.82 |

The first-session median difference of 86 ms shrinks to 10 ms by mean,
changes direction across pairs and falls within the observed spread.
Warm creation was 5 ms slower by median. No probe populated the session
registry. In a second comparison without the initial roster read, four
trials per arm gave 4641 vs 4572 ms median, with 58–60 ms spent on the
plugin's first probe outside the timer. Imports took about 1.7–2.0 seconds
separately. These samples cannot establish a small speedup.

### Remote replies from the local test

One fresh process per arm, control first, without a preliminary roster read.
Submitted “Reply only OK. Do not use tools.” twice in the same ready session
via `prompt.submit`. Four successful remote Codex responses, all “OK”.
Times below start at submission for each reply and exclude agent creation.

| Measurement in seconds | Control | With controller |
|---|---:|---:|
| Agent creation through ready | 4.469 | 4.553 |
| First reply, first text / complete | 9.017 / 9.380 | 6.872 / 7.202 |
| Follow-up, first text / complete | 1.401 / 1.525 | 1.649 / 1.794 |

The first remote delta arrived 2.145 s earlier in the second run and its
follow-up arrived 0.248 s later. A single ordered pair cannot separate
provider load, caching or network variation. Neither controller action
touches the model. This is no basis for advertising a response-time gain.

## Compatibility and decision

The [native plugin contract](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins)
still supports `plugin.yaml` and `register(ctx)`. The installed
[v56→57 migration](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/hermes_cli/config_migrations.py#L1082-L1087)
removes the old default delegation iteration cap and has no retention setting.
The [legacy dashboard extension surface](https://hermes-agent.nousresearch.com/docs/user-guide/features/extending-the-dashboard)
is deprecated. A future diagnostics product would use the [Desktop SDK](https://hermes-agent.nousresearch.com/docs/developer-guide/desktop-plugin-sdk)
design-system primitives and theme tokens, and label a successful check as
connectivity. That would be a different goal. No UI rebuild or screenshots
were warranted. Existing tests passed (15 Node, 13 Python). The decision
to withdraw the plugin remains with the maintainer.
