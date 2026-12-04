# NetVision Equipment History: Status Classification Integration

**Polar Semiconductor | Vendor discussion brief**

**Vendor talking points | EQUIPHIS / EQUIPHIS4 and dbo.EQUIPSTS1**

**Objective:** Use equipment status history together with NetVision-maintained classification flags to support consistent availability and downtime reporting.

---

## 1. Use EQUIPSTS1 as the authoritative status reference

- EQUIPHIS / EQUIPHIS4 records equipment status changes over time.
- dbo.EQUIPSTS1 maintains the definitions and classification flags for STATUS1 states.
- Join the historical STATUS1 code to EQUIPSTS1.STATUS1_CODE, subject to validation of the deployed schema, key uniqueness, and historical behavior.
- The Copilot agent must NOT hardcode status-to-availability, production, or SEMI E10 mappings in prompts, SQL CASE expressions, or application logic.
- Changes to EQUIPSTS1 should flow through a governed refreshable lookup into subsequent agent reporting; the vendor must address reproducibility of historical reports.

---

## 2. Distinguish different definitions of Up and Down

The table contains separate classification schemes. They should not be treated as interchangeable.

| Field(s) | Meaning |
| --- | --- |
| AVAILABILITY | General UP / DOWN / NOOP |
| PRODUCTION_UP / PRODUCTION_DOWN | Production-oriented Up / Down flags |
| E10_UP / E10_DOWN | SEMI E10 uptime / downtime |
| E10_DOWNSCHED / E10_DOWNUNSCH | Scheduled / unscheduled E10 downtime |
| E10_UPENG / E10_UPPROD | Engineering / productive uptime |
| E10_UPSTNDBY | Standby uptime |
| E10_NONSCHED | Nonscheduled time |

**Key point:** A general DOWN classification does not necessarily mean E10 unscheduled downtime.

---

## 3. Use classifications to calculate equipment metrics

The joined history can support total uptime/downtime, scheduled versus unscheduled downtime, production availability, engineering/standby time, and equipment utilization.

1. Identify valid equipment status transitions for each machine.
2. Calculate the elapsed interval between each transition and the next valid transition, respecting reporting-window boundaries.
3. Look up the relevant EQUIPSTS1 classification flags for the status in effect during each interval.
4. Allocate interval duration to the appropriate categories, recognizing that some flags may be hierarchical or overlapping.
5. Aggregate by equipment, equipment type, and requested reporting period.

**Implementation note:** Validate treatment of comment-only records, NOOP statuses, NULL flags, tie-breaking timestamps, and historical lookup changes before finalizing calculations.

---

## 4. Do not infer classification from status names

Examples from the supplied dbo.EQUIPSTS1 extract:

| Status | AVAILABILITY | E10 classification |
| --- | --- | --- |
| PROD_UP | UP | E10 productive uptime |
| MAINT_UP | UP | E10 engineering uptime |
| PROD_DOWN | DOWN | E10 unscheduled downtime |
| MAINT_DOWN | DOWN | E10 unscheduled downtime |
| PM_DOWN | DOWN | E10 scheduled downtime |
| STNDBY | UP | E10 standby uptime |
| STANDBY | DOWN | E10 nonscheduled time |

**Vendor expectation:** Demonstrate that the agent obtains these classifications from dbo.EQUIPSTS1, not from the wording of STATUS1_NAME or a static mapping.

---

*Source: Polar-provided dbo.EQUIPSTS1 schema and status rows. Join details and runtime behavior require vendor validation.*
