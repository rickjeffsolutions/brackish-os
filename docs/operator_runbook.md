# BrackishOS Operator Runbook — Emergency Alert Reference
### version 0.9.4 (changelog is lying, this is actually closer to 1.2, Renata stop asking)

> last touched: sometime in April, updated again June 2026 after the Eastside incident
> author: tkowalski — ping me on Signal if this is wrong, NOT email, I don't check email

---

## ¿Por qué existe esto?

Because Dmitri and I got paged at 3am on a Tuesday and neither of us knew which alert level meant "the well is fine, sensor is just wet" vs "the aquifer is compromised and 40,000 people are drinking estuary water." This document is what we wish existed. It is NOT a replacement for the SOP binder. That binder is in the server room cabinet next to the dead plant.

---

## Quick Reference: Alert Tiers

| Alert Code | Name | Wake Someone Up? | Severity |
|---|---|---|---|
| CL-1 | Chloride Spike Low | No | Informational |
| CL-2 | Chloride Spike Medium | Maybe (see below) | Warning |
| CL-3 | Chloride Spike CRITICAL | YES. RIGHT NOW. | Emergency |
| EC-1 | Conductivity Drift | No | Informational |
| EC-2 | Conductivity Surge | Depends on source zone | Warning |
| EC-3 | Full Conductivity Breach | Call the mayor. Seriously. | Emergency |
| TDS-W | TDS Within Range (weird) | No, ignore | Noise |
| SAL-1 | Salinity Index Rising | Log it, watch it | Watch |
| SAL-2 | Salinity Index Threshold | Wake duty officer | Warning |
| SAL-3 | Saline Intrusion Confirmed | CALL EVERYONE | 🔴 |
| SENS-F | Sensor Fault | No (usually) | Informational |
| SENS-D | Sensor Disconnect | Check field unit | Maintenance |
| PMP-B | Pump Backpressure | Yes if sustained >12min | Warning |
| GW-INT | Groundwater Interface Shift | Log + escalate by 9am | Watch |

---

## Alerts You Can Probably Ignore Until Morning

### CL-1 — Chloride Spike (Low)

This fires constantly during rain events when surface runoff infiltrates the monitoring boundary. It is almost certainly nothing. Unless it fires on wells W-04 or W-11 — those two are close to the estuary edge and CL-1 on either of those is actually a SAL-1 in disguise. We have a ticket open for this (#441, open since March 2024, Omar says it's "low priority", Omar is wrong but whatever).

What to do: Log it. Check the dashboard trend. If it's been firing for less than 40 minutes and the trend line is flat or dropping, go back to sleep.

### EC-1 — Conductivity Drift

Normal. Seasonal thermal variation causes this constantly. The threshold was calibrated against Q3 2023 TransUnion SLA data — wait no that's wrong, it was calibrated against the municipal baseline from the 2023 winter survey. Anyway, ignore it unless it's accompanied by a SAL-1.

### TDS-W — TDS Within Range (Weird Flag)

This is a bug. It fires when TDS is *within* acceptable range but the variance calculation trips a secondary threshold. I told Renata this needs to be fixed. She agrees. It is not fixed. Ignore it entirely.

```
// NOTE: TDS-W is a known false positive — do NOT escalate
// JIRA-8827 tracks this, has been "in review" since February
// если увидишь это в 3 утра — спи дальше
```

### SENS-F — Sensor Fault

99% of the time this is moisture in the junction box. Field team is aware. Log it and add to the morning maintenance queue. If the same sensor has thrown SENS-F more than 3 times in a 6-hour window, that's different — escalate to field supervisor.

---

## Alerts That Need a Human Awake

### CL-2 — Chloride Spike (Medium)

Threshold: >180 mg/L sustained for >20 minutes at any monitored point.

This one depends heavily on *which well*. Zone A wells (W-01 through W-08) have natural chloride variation and CL-2 is common after tidal surges. Zone B and C wells (W-09 through W-19) are inland enough that CL-2 is unusual and warrants attention.

**Action:**
1. Check adjacent sensor readings — is it isolated or cluster-wide?
2. Cross-reference with tide gauge API (endpoint: `/api/v2/tidal/current` — API key is in the `.env.production` file on the server, or ask me)
3. If cluster-wide AND Zone B/C: wake the duty officer
4. If isolated single sensor: flag for morning, go back to sleep

### SAL-2 — Salinity Index Threshold

This means the salinity index has crossed 1.4 ppt on any monitored well. Do not ignore this.

**Action:**
1. Wake duty officer regardless of time
2. Pull the last 6 hours of trend data from the dashboard (Ops > Wells > Trend Analysis)
3. Check if the source correlation panel shows coastal coupling — if the Pearson r value shown is above 0.7, that's bad
4. Begin pre-notification checklist (Appendix C in the SOP binder — yes the physical one)

### EC-2 — Conductivity Surge (Zone-dependent)

Same logic as CL-2. Zone A: annoying but manageable. Zone B/C: wake someone.

The dashboard shows a zone map. Use it. The color coding is: green = fine, yellow = watch, orange = someone should know, red = todo ask Dmitri what the red threshold actually is (he set it, I don't have the original config anymore — CR-2291)

### PMP-B — Pump Backpressure (sustained)

If this fires and sustains for more than 12 minutes, a pump seal may be failing. This isn't a salinity issue but it CAN cause one — failed seals on the coastal intake pumps are how we end up with seawater mixing events. Page the field supervisor.

---

## Alerts That Mean Call Someone Right Now

> I'm serious. These do not wait. I don't care if it's 4am. I don't care if there's a game on.

### CL-3 — Chloride Spike CRITICAL

Threshold: >400 mg/L at any well, or >250 mg/L across 3+ wells simultaneously.

This means significant saltwater is in the distribution-adjacent groundwater. Depending on which wells are affected, this could be hours from entering the treatment intake.

**Immediate Actions:**
1. **Call duty officer** — if no answer, call backup duty officer, then call the operations manager
2. Isolate affected well(s) from active draw — this requires field access OR remote command via the control panel (you need admin credentials, they're in the sealed envelope in the server room)
3. Notify treatment plant: they need to adjust coagulation chemistry NOW, not in the morning
4. Log everything with timestamps — the county will ask

**Who to call:**
- Duty Officer: posted on the board by the door (I'm not putting phone numbers in a document that lives in a git repo)
- Operations Manager: same board
- Treatment Plant Supervisor: same board
- If you can't reach anyone in 15 minutes: call the mayor's office emergency line. It's on the board. I know that sounds extreme. Do it anyway.

### SAL-3 — Saline Intrusion Confirmed

This is the one we built the whole system to catch before the county monitoring network does. If SAL-3 fires, the algorithm has cross-correlated salinity, conductivity, tidal data, AND historical intrusion patterns and concluded with high confidence that active saltwater intrusion is occurring.

The county's nearest monitoring station is W-downstream-4, and based on historical flow rates there's roughly a 6-8 hour window before they'd detect the same event independently. That's your window to respond.

**Immediate Actions:**
1. Duty officer — called
2. Emergency drawdown protocol — physical SOP binder, Section 7, do not skip steps
3. Activate backup well cluster (B-cluster startup procedure is on the laminated card in the pump house, it's taped to the wall, you can't miss it)
4. Notify treatment plant to switch intake source if B-cluster is online
5. Prepare initial incident report — template is `/ops/templates/incident_initial.docx` on the shared drive
6. Consider whether municipal advisory is warranted — this call is NOT yours alone, get operations manager on the line

### EC-3 — Full Conductivity Breach

Same response as SAL-3. This fires slightly faster because conductivity sensors respond before the salinity index algorithm converges. Treat it as SAL-3 confirmed unless you have a specific reason to think otherwise (sensor array failure, storm surge anomaly, etc.)

---

## The Dashboard

URL: https://ops.brackish.internal (only accessible on the ops VLAN — if you're remote, VPN first, you know the drill)

The main screen you want is **Well Status Matrix**. Red = problem. Everything else is probably fine.

The trend graphs sometimes lie during daylight saving time transitions. We have a ticket. It's been open a while. Don't make decisions based on trends during the first 48 hours after DST change. (#BRCK-112 si alguien quiere mirarlo algún día)

---

## Things That Have Fooled Us Before

- **Sensor reads normal, but two adjacent sensors both read slightly elevated**: this is a real signal, the algorithm under-weights it, trust your gut (GW-INT will eventually fire but it can lag 2+ hours — filed as JIRA-8827... wait no different ticket. whatever.)
- **Storm surge + CL-1 at W-04**: always treat this as SAL-1 minimum. Always.
- **"The well is fine, the sensor is just dirty"**: said by someone before the June 2025 event. Don't be that person.
- **Dashboard shows green after a CL-3 clears**: the index resets but the underlying water hasn't gone anywhere yet. Maintain monitoring posture for 24 hours post-CL-3.

---

## Appendix: Contact Protocol Summary

*Phone numbers are NOT stored here — phoned posted by the ops room door, backup copy in the SOP binder*

| Situation | First Call | If No Answer | Escalate After |
|---|---|---|---|
| CL-1/EC-1/TDS-W | No call needed | — | — |
| CL-2/EC-2/SAL-2 | Duty Officer | Backup Duty Officer | 15 min |
| PMP-B sustained | Field Supervisor | Ops Manager | 10 min |
| CL-3/EC-3/SAL-3 | Duty Officer + Ops Manager simultaneously | Mayor's Emergency Line | 15 min |

---

*this document is a living thing. if something is wrong in here please fix it and tell me. don't just silently fix it, TELL ME so I know what I didn't know. — tkowalski*

*подумаю о том чтобы добавить раздел про зимние события, когда будет время*