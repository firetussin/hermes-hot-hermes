# Hot Hermes on Hermes Agent 1.0.2

**Recommendation, December 11, 2026 — retire Hot Hermes as an agent accelerator.**
The probe created zero sessions. A new chat in a running process was already
about 4.46 seconds faster to initialize than the first chat without Hot Hermes.
The plugin showed no reliable additional saving on this PC. This is a decision
report for 0.1.2 at e5bba32. No release, removal or UI change was made.

## What stays warm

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

## Windows measurements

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

### Remote replies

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
