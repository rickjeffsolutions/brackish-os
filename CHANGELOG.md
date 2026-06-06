# CHANGELOG

All notable changes to BrackishOS are documented here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-29

- Patched a race condition in the chloride threshold alerting logic that was occasionally firing duplicate operator notifications during high-frequency sensor polling windows — reported in #1337, took me an embarrassingly long time to track down
- Fixed SCADA adapter reconnect behavior after ungraceful disconnects; the legacy Modbus bridge was silently dropping telemetry for up to 4 minutes without surfacing an error
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added support for multi-cluster sensor aggregation across geographically separated well field zones — operators can now view salinity gradients across the full aquifer extent in a single dashboard pane instead of toggling between site views (#892)
- Overhauled the FEMA coastal resilience report generator to align with the updated 2025 CFR guidance; the old templates were technically still passing validation but a state auditor flagged the formatting and I wasn't going to wait for it to become a real problem
- Immutable audit trail entries now include GPS-stamped sensor node identifiers, which a few municipalities had been requesting since basically forever
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Emergency patch for a timestamp normalization bug that was corrupting chloride trend data when sensor nodes spanned multiple timezone offsets — this was causing the EPA secondary MCL threshold projections to look better than they actually were, which is about the worst possible failure mode for this software (#441)
- Hardened the SCADA adapter layer against firmware version mismatches on older Schneider Electric RTUs; apparently "compatible" means something different to every vendor

---

## [2.3.0] - 2025-09-03

- Rewrote the alerting pipeline to support tiered operator escalation — if nobody acknowledges a threshold breach within a configurable window it now pages the next contact up the chain instead of just sending a second identical alert into the void
- Saltwater intrusion event detection now factors in tidal cycle data pulled from NOAA CO-OPS feeds, which meaningfully cuts down on false positives during normal tidal fluctuation (#788)
- Added a basic data export API so municipalities can pipe readings into their existing GIS platforms without needing me to write another one-off integration at 2am
- Audit log query performance is dramatically better on larger deployments; the old approach did not scale and I knew it when I wrote it