# Homelab work plan

This is a shared, dated view of the public projects. It turns actual Git history into a record and keeps proposed work visible without presenting plans as finished results. Dates use Asia/Riyadh time.

## Recent record

| Date | Project | Completed work | Detail |
| --- | --- | --- | --- |
| 2026-10-02 | All public repositories | Prepared and published sanitized source and documentation. | Private identities, credentials, application data, and private hosts were excluded. |
| 2026-10-03 | Continuous Calendar | Added an isolated, synthetic screenshot gallery. | The gallery includes day, week, year, settings, and bilingual examples. |
| 2026-10-06 | Continuous Calendar | Added shared needs and navigation/language polish. | The [Calendar work log](https://github.com/Ananas0dev/continuous-calendar/blob/main/docs/work-log.md) names the code paths and planned follow-up. |
| 2026-10-18 | Homelab + Continuous Calendar | Added the project planning and task-record structure. | This file provides cross-project priorities; Calendar adds a GitHub task form. |

## Next work, in priority order

| Project | Task | Target window | Evidence of completion |
| --- | --- | --- | --- |
| Continuous Calendar | Test the needs API, user roles, and stale-update behavior. | Oct 19–20 | Focused server tests and recorded result. |
| Continuous Calendar | Design password-storage and persistence recovery improvements before changing data formats. | Oct 21 | Design issue/document with migration and rollback steps. |
| Continuous Calendar | Check Arabic/English and mobile paths with synthetic data. | Oct 22 | Short test checklist with results and any follow-up tasks. |
| TX3 Home Router | Reconcile the live V4 observation with the V5D experiment, then collect repeatable latency/load measurements. | Next network-maintenance window | Timestamped test method, rates, duration, and results; no production change until reviewed. |
| TX3 Home Router | Reproduce the USB Ethernet problem against a current supported kernel before considering any upstream report. | After measurement work | Minimal reproduction and correctly attributed evidence. |
| LAN Share | Add a repeatable trusted-LAN validation plan for stored shares, direct relay limits, cancellation, and restart behavior. | Next application test window | Documented cases and observed outcomes, with no real files committed. |

## Update rhythm

- Before work: create a small GitHub task with goal, target date, scope, and completion check.
- During work: commit coherent, real changes with a clear title; do not create empty commits simply to color the contribution graph.
- After work: update the project work log/changelog with what changed, affected code, and verification actually performed.
- Weekly: move incomplete tasks to a new date with a brief reason, and remove tasks that no longer matter.

## Project records

- [Continuous Calendar work log](https://github.com/Ananas0dev/continuous-calendar/blob/main/docs/work-log.md)
- [TX3 Home Router roadmap](https://github.com/Ananas0dev/tx3-home-router/blob/main/ROADMAP.md)
- [LAN Share source and limitations](https://github.com/Ananas0dev/lan-share/blob/main/docs/limitations.md)

This plan intentionally avoids private schedules, network addresses, user data, and secret values.
