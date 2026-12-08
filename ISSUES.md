# Issues

Observations flagged while working on something else — not acted on unless asked. Every entry starts as `TBD`. Once fixed, delete the line entirely — git history and `CHANGELOG.md`/`DOCS-CHANGELOG.md` already record what happened. If resolved as `Won't fix` or `Ignored` (no actual change made), update the line in place with that status prefix instead, since there's no other record of the decision.

## TBD

- (2026-12-08, sim rig debugging) The UniFi integration disabled `device_tracker.simrig_pc` itself (`disabled_by: integration`, registry entry modified around 13 Nov 2026), which silently broke `Man Cave: Sim Rig On`/`Off`. Re-enabled it on 2026-12-08, but the cause is unknown: UniFi options looked fine (client + wired-client tracking on, no filters). The entity is also marked `entity_category: diagnostic`. Worth finding out what disables it so it doesn't recur, and possibly checking whether other UniFi client trackers used by automations are disabled the same way.
