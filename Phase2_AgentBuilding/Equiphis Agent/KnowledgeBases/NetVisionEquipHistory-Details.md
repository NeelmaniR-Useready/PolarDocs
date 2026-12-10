# EQUIPHIS4 Metadata

## Source and scope

This document preserves the view details, all 28 column metadata entries, and both sample rows supplied from the query results.

- **Fully qualified table:** `[MES_Analytics].[vw_EQUIPHIS4]`
- **Platform context:** Microsoft Fabric
- **Object:** View
- **Definition availability:** The supplied results contain view details and column metadata, not an original `CREATE TABLE` statement.
- **Sample scope:** Two sample rows only; these do not establish the full viewcontents or latest records.
- **Value notation:** `NULL` represents a supplied null value. An empty cell represents a supplied blank value, distinct from `NULL`.

## 1. Table details

| SchemaName | TableName | ObjectID | ObjectType | CreatedDate | ModifiedDate |
| --- | --- | --- | --- | --- | --- |
| MES_Analytics | vw_EQUIPHIS4 | 1212895738 | USER_TABLE | 2026-10-01T19:51:26.290 | 2026-10-01T19:51:26.290 |

## 2. Column metadata

| OrdinalPosition | ColumnName | DataType | MaxLengthBytes | PrecisionValue | ScaleValue | IsNullable | IsIdentity | IsComputed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | DATE_TIME_RUN | datetime2 | 8 | 26 | 6 | 1 | 0 | 0 |
| 2 | EMPID | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 3 | MACHINE | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 4 | MACHINE_DESCRIPTION | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 5 | MACHINE_GROUP | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 6 | MACHINE_TYPE | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 7 | MACHINE_KIND | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 8 | DATE_TIME | datetime2 | 8 | 26 | 6 | 1 | 0 | 0 |
| 9 | STATUS1_CODE | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 10 | STATUS1_NAME | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 11 | STATUS2_CODE | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 12 | STATUS2_NAME | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 13 | PM_CODE | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 14 | PM_NAME | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 15 | REPAIR1_CODE | int | 4 | 10 | 0 | 1 | 0 | 0 |
| 16 | REPAIR1_NAME | int | 4 | 10 | 0 | 1 | 0 | 0 |
| 17 | REPAIR2_CODE | int | 4 | 10 | 0 | 1 | 0 | 0 |
| 18 | REPAIR2_NAME | int | 4 | 10 | 0 | 1 | 0 | 0 |
| 19 | REPAIR3_CODE | int | 4 | 10 | 0 | 1 | 0 | 0 |
| 20 | REPAIR3_NAME | int | 4 | 10 | 0 | 1 | 0 | 0 |
| 21 | IGNORE_RECORD | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 22 | COMMENTS | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 23 | USERNAME | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 24 | COMMENTTYPE | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 25 | LINEORDER | int | 4 | 10 | 0 | 1 | 0 | 0 |
| 26 | MACHINE_PRIORITY | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 27 | REPAIRCODE | varchar | 8000 | 0 | 0 | 1 | 0 | 0 |
| 28 | MachineId | int | 4 | 10 | 0 | 1 | 0 | 0 |

## 3. Sample rows

### Complete query-result layout

| DATE_TIME_RUN | EMPID | MACHINE | MACHINE_DESCRIPTION | MACHINE_GROUP | MACHINE_TYPE | MACHINE_KIND | DATE_TIME | STATUS1_CODE | STATUS1_NAME | STATUS2_CODE | STATUS2_NAME | PM_CODE | PM_NAME | REPAIR1_CODE | REPAIR1_NAME | REPAIR2_CODE | REPAIR2_NAME | REPAIR3_CODE | REPAIR3_NAME | IGNORE_RECORD | COMMENTS | USERNAME | COMMENTTYPE | LINEORDER | MACHINE_PRIORITY | REPAIRCODE | MachineId |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-07-27 03:54:32.980000 | NULL | ENDURA306.SIP_3 | only chamber3 | METAL | ENDURA | FAB | 2026-07-27 03:54:32.980000 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | Virtual tool status changed based on machine status change. | KIMY | CS | 4 | 0 | NULL | 8933 |
| 2025-12-25 14:03:06.760000 | NULL | ENDURA210.TI_TIN |  | METAL | ENDURA | FAB | 2025-12-25 14:03:06.760000 | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | Virtual tool status changed based on machine status change. | SMESMER | CS | 4 | 0 | NULL | 10330 |

### Field-by-field layout for readability

The same two records are reproduced below without changing their values.

| ColumnName | Sample row 1 | Sample row 2 |
| --- | --- | --- |
| DATE_TIME_RUN | 2026-07-27 03:54:32.980000 | 2025-12-25 14:03:06.760000 |
| EMPID | NULL | NULL |
| MACHINE | ENDURA306.SIP_3 | ENDURA210.TI_TIN |
| MACHINE_DESCRIPTION | only chamber3 |  |
| MACHINE_GROUP | METAL | METAL |
| MACHINE_TYPE | ENDURA | ENDURA |
| MACHINE_KIND | FAB | FAB |
| DATE_TIME | 2026-07-27 03:54:32.980000 | 2025-12-25 14:03:06.760000 |
| STATUS1_CODE | NULL | NULL |
| STATUS1_NAME | NULL | NULL |
| STATUS2_CODE | NULL | NULL |
| STATUS2_NAME | NULL | NULL |
| PM_CODE | NULL | NULL |
| PM_NAME | NULL | NULL |
| REPAIR1_CODE | NULL | NULL |
| REPAIR1_NAME | NULL | NULL |
| REPAIR2_CODE | NULL | NULL |
| REPAIR2_NAME | NULL | NULL |
| REPAIR3_CODE | NULL | NULL |
| REPAIR3_NAME | NULL | NULL |
| IGNORE_RECORD | NULL | NULL |
| COMMENTS | Virtual tool status changed based on machine status change. | Virtual tool status changed based on machine status change. |
| USERNAME | KIMY | SMESMER |
| COMMENTTYPE | CS | CS |
| LINEORDER | 4 | 4 |
| MACHINE_PRIORITY | 0 | 0 |
| REPAIRCODE | NULL | NULL |
| MachineId | 8933 | 10330 |

## 4. Metadata observations

- All 28 columns have `IsNullable = 1`, `IsIdentity = 0`, and `IsComputed = 0`.
- `DATE_TIME_RUN` and `DATE_TIME` are `datetime2` columns with scale 6.
- All supplied `varchar` columns have `MaxLengthBytes = 8000`.
- `REPAIR1_NAME`, `REPAIR2_NAME`, and `REPAIR3_NAME` are reported as `int`; their types are preserved exactly as supplied despite the `NAME` suffix.
- `MACHINE_PRIORITY` is reported as `varchar`; its sample value is `0` in both records.
- The second sample row has a blank `MACHINE_DESCRIPTION`, not the literal value `NULL`.
- Both sample comments read: "Virtual tool status changed based on machine status change."
- No timezone, keys, indexes, constraints, or business definitions were supplied in these results.

---

# NetVision Equipment History — Query Context Guide

## Purpose

Use this guide as semantic context when querying the Fabric view:

`[MES_Analytics].[vw_EQUIPHIS4]`

The guide describes how to identify the relevant fields and query patterns for equipment-history analysis.

The agent should infer which fields are needed from the user's intent, select an appropriate time range and equipment scope, and build a query that retrieves source events needed to answer the request. Prefer retrieving the underlying records first; calculate durations, counts, rankings, and timelines from those records only when the required definitions and data are available.

---

## 1. Source view and field inventory

### Equipment identity and classification

Use these fields to identify equipment, constrain a query to a tool, or group/compare equipment:

- `MACHINE` — equipment identifier/name. Use as the primary human-readable equipment filter and output identifier.
- `MachineId` — numeric machine identifier. Use when a stable numeric ID is needed, when grouping/joining is supported, or to disambiguate machines with similar names.
- `MACHINE_DESCRIPTION` — descriptive text about the machine or a component/chamber, when populated.
- `MACHINE_GROUP` — equipment group/category.
- `MACHINE_TYPE` — equipment type/family.
- `MACHINE_KIND` — equipment kind/classification.

For equipment-type comparisons, use `MACHINE_TYPE`, `MACHINE_KIND`, and/or `MACHINE_GROUP` as the grouping dimensions, as appropriate to the requested comparison. Do not assume that any one of these fields is a canonical equipment-family definition .

### Event time and event ordering

- `DATE_TIME` — datetime field associated with the equipment-history record. It is a candidate event timestamp for chronology and interval calculations.
- `DATE_TIME_RUN` — datetime field also present on each record. Inspect it alongside `DATE_TIME`; do not assume they are interchangeable or that one is always the authoritative event time.
- `LINEORDER` — integer field that provides ordering/context.The value of it is constant set to 1 . Do not use this field while forming the query .
For timelines, retrieve both timestamp fields initially when relevant. Order by the confirmed event-time field, with a secondary ordering key only where justified.

### Status/event descriptors

- `STATUS1_CODE`, `STATUS1_NAME` — first status code/name pair.This field helps identify the current status of the machine whether the AVAILABILITY is UP or DOWN
- `STATUS2_CODE`, `STATUS2_NAME` — second status code/name pair.The field may be populated or empty .This field helps the specific reason for the STATUS1_NAME .
These are the primary status-related fields to inspect for status transitions and event context. Retrieve code and name together.

### Preventive-maintenance context

- `PM_CODE`
- `PM_NAME`

Inspect these fields when identifying PM-related history. Retrieve them with timestamps, equipment identity, status fields, and comments to understand the recorded PM event.

### Repair-related context

- `REPAIR1_CODE`, `REPAIR1_NAME`
- `REPAIR2_CODE`, `REPAIR2_NAME`
- `REPAIR3_CODE`, `REPAIR3_NAME`
- `REPAIRCODE`

The supplied schema reports the six `REPAIR1/2/3_CODE` and `REPAIR1/2/3_NAME` columns as `int` (including the columns suffixed `_NAME`) they are all null values; `REPAIRCODE` is reported as `varchar`and focus on the this column only in this set . It may be empty sometimes it is populated so use that .

### Comments, user, and record classification

- `COMMENTS` — free-text event/comment content.It is blank field.
- `USERNAME` — username associated with the record, if populated.
- `EMPID` — employee identifier, if populated.
- `COMMENTTYPE` — comment/event type classification; For the current view the value set is CS . Do not use this filter while writing queries.
- `IGNORE_RECORD` — field that appears to indicate record-ignore status. Only values in it are N , Null , " " . DO not use this filter while quering.
- `MACHINE_PRIORITY` — priority-like field; data type is `varchar`,use it for secondary ordering.

---

## 2. Intent-to-data retrieval patterns

Use the patterns below to determine which field groups should be retrieved. These are **semantic retrieval instructions**, not fixed query templates. Combine field groups as needed; retain source timestamps and evidence columns in the result.

### A. Latest/current state and state at a point in time

When the intent is to establish the equipment state at the present/latest recorded point or at a requested historical time:

- Scope by `MACHINE` and/or `MachineId`.
- Retrieve `DATE_TIME`, `DATE_TIME_RUN`, `STATUS1_CODE`, `STATUS1_NAME`, `STATUS2_CODE`, `STATUS2_NAME`.
- Include  `PM_CODE`, `PM_NAME`, `REPAIRCODE` when they may explain the event.
- Use the validated event-time and status-transition semantics to select the applicable record and reconstruct the state.
- For a historical point-in-time state, retrieve the event(s) immediately before and after the requested time when needed to establish the state interval.

**Important:** The table's metadata alone does not identify a definitive "current status" rule, status-transition direction, or authoritative timestamp.

### B. Chronological history, incident reconstruction, and before/while/after analysis

When the intent is a history or narrative for a machine and time window:

- Filter by equipment identifier and the requested time range.
- Retrieve both timestamp fields , status code/name pairs, PM fields, REPAIRCODE, `USERNAME`, `EMPID`, and equipment descriptors.
- Sort chronologically using the validated event timestamp;
- Include the events around the target transition, not only the transition row, to provide context.
- For an incident timeline, include records from the beginning of the relevant interval through recovery/return-to-state.
Report what is recorded and distinguish documented causes from possible interpretations.

### C. Down events, recovery, downtime, and interval duration

When the intent concerns downtime, down transitions, recovery, duration, or repeated failure intervals:

- Retrieve Machine identity, timestamp(s), both status code/name pairs, event classification, and repair/PM context.
- Establish the qualifying start and end transitions using an approved mapping of status values and transition rules.
- Pair transitions into continuous intervals before counting incidents; avoid counting multiple records within the same continuous interval as separate incidents.
- Calculate interval duration from validated timestamps.
- Preserve each interval's start/end event records so calculations can be explained and audited.


### D. Availability, MTTR, MTBF, counts, and rankings

When the intent is a performance metric or comparison across machines:

- Retrieve machine identity and classification fields (`MACHINE`, `MachineId`, `MACHINE_GROUP`, `MACHINE_TYPE`, `MACHINE_KIND`).
- Retrieve event timestamps, status code/name pairs, and contextual PM/REPAIRCODE fields.
- Build the qualifying event/interval set according to documented business rules.
- Aggregate only after intervals/events have been deduplicated and classified.
- Retain date range, event count, interval count, total durations, and supporting records alongside metric values.
- For rankings, group by the intended equipment identifier and sort by the requested calculated metric.


### E. PM history and performance after PM

When the intent concerns PM history or events occurring after a PM:

- Retrieve `PM_CODE`, `PM_NAME`, both timestamp fields, status code/name pairs, machine identity, and REPAIRCODE .
- Determine PM event/interval boundaries using documented PM semantics.
- To examine subsequent events, retrieve history after the validated PM completion time for the requested time window.
- Link records by machine and chronology; do not assume a later Down event was caused by PM.


### F. Repeated problems, similar events, and patterns

When the intent is to find recurrence on the same machine or compare similar equipment:

- Retrieve machine identity and type/group/kind fields.
- Inspect status pairs, PM and repair fields, and timestamps.
- Compare records using observable attributes (status sequence, classifications).
- Return the occurrence dates, machine identifiers, associated status/event context, and interval duration if duration can be validly calculated.
- Explain the basis for similarity. Do not label similar symptoms as the same root cause unless the source explicitly establishes that.

For cross-equipment comparisons, select the peer group using the relevant machine classification fields, but verify that the selected group is appropriate before treating machines as comparable.

### G. Recorded cause or explanation

When asked what caused an event or what the history says about it:

- Retrieve the relevant incident STATUS records and the surrounding chronological context.
- Prioritize status fields, PM and repair fields.
- Treat explicit documented cause as a recorded fact only when the source text clearly states it.
- Otherwise summarize recorded events, comments, and observed sequence, and state that the cause is not established in the available history.

---

## 3. Query construction and evidence requirements

1. **Identify the equipment scope.** Prefer exact `MACHINE`; use `MachineId` to disambiguate or support grouping when available.
2. **Identify the requested time window.** Apply explicit date/time boundaries. If the user uses a relative period, resolve it using the current date/time and state the resulting range.
3. **Retrieve relevant source evidence.** Do not query only aggregate values if the answer requires event timestamps, explanations, or auditability.
4. **Select appropriate columns.** Include the field groups described above for the intent; retrieve status codes and names together and comments when explanation is required.
5. **Use validated semantics.** Do not assume status, PM, repair, ignore-record, timestamp, or ordering definitions that are not documented.
6. **Calculate transparently.** Explain formulas, interval boundaries, classification criteria, and any assumptions. Avoid aggregating duplicate or same-incident records incorrectly.
7. **Show supporting evidence.** Answers should include the records, timestamps, status transitions or intervals supporting the result when available.
8. **Represent uncertainty.** Separate recorded facts, calculated results, observed patterns, interpretations, and information unavailable from this table.
9. **Respect scope.** This history is for understanding what was recorded, when it occurred, how events relate chronologically, and what patterns are present. Do not provide step-by-step repair, maintenance, calibration, adjustment, tuning, rebuilding, or physical troubleshooting instructions.

---

## 4. Schema reference (28 columns)

| Column                  | Type          | Query role / notes                                                                |
| ----------------------- | ------------- | --------------------------------------------------------------------------------- |
| `DATE_TIME_RUN`       | `datetime2` | Timestamp field; exact meaning unconfirmed. Inspect alongside`DATE_TIME`.       |
| `EMPID`               | `varchar`   | Employee identifier; may be useful for record attribution if populated.           |
| `MACHINE`             | `varchar`   | Human-readable machine/equipment identifier; primary equipment filter.            |
| `MACHINE_DESCRIPTION` | `varchar`   | Machine/component descriptive context.                                            |
| `MACHINE_GROUP`       | `varchar`   | Grouping/classification for equipment analysis.                                   |
| `MACHINE_TYPE`        | `varchar`   | Equipment type/family classification.                                             |
| `MACHINE_KIND`        | `varchar`   | Equipment kind/classification.                                                    |
| `DATE_TIME`           | `datetime2` | Timestamp field; candidate event time, semantics to validate.                     |
| `STATUS1_CODE`        | `varchar`   | First status code; interpret only with validated mapping.                         |
| `STATUS1_NAME`        | `varchar`   | First status name; semantics/role to validate.                                    |
| `STATUS2_CODE`        | `varchar`   | Second status code; interpret only with validated mapping.                        |
| `STATUS2_NAME`        | `varchar`   | Second status name; semantics/role to validate.                                   |
| `PM_CODE`             | `varchar`   | PM-related code.                                                                  |
| `PM_NAME`             | `varchar`   | PM-related name/label.                                                            |
| `REPAIR1_CODE`        | `int`       | Repair-related code slot 1.                                                       |
| `REPAIR1_NAME`        | `int`       | Repair-related name slot 1; schema reports`int`, not text.                      |
| `REPAIR2_CODE`        | `int`       | Repair-related code slot 2.                                                       |
| `REPAIR2_NAME`        | `int`       | Repair-related name slot 2; schema reports`int`, not text.                      |
| `REPAIR3_CODE`        | `int`       | Repair-related code slot 3.                                                       |
| `REPAIR3_NAME`        | `int`       | Repair-related name slot 3; schema reports`int`, not text.                      |
| `IGNORE_RECORD`       | `varchar`   | Ignore-related flag/marker; meaning and values unconfirmed.                       |
| `COMMENTS`            | `varchar`   | Free-text event context, symptoms, notes, or recorded explanation.                |
| `USERNAME`            | `varchar`   | Username associated with the record, if present.                                  |
| `COMMENTTYPE`         | `varchar`   | Comment/event type category; value meanings unconfirmed.                          |
| `LINEORDER`           | `int`       | Possible ordering/context field; meaning unconfirmed.                             |
| `MACHINE_PRIORITY`    | `varchar`   | Priority-like field; meaning and numeric interpretation unconfirmed.              |
| `REPAIRCODE`          | `varchar`   | Repair-related code; meaning and relationship to other repair fields unconfirmed. |
| `MachineId`           | `int`       | Numeric machine identifier; use for disambiguation/grouping where appropriate.    |

---

## 5. Evidence-oriented response structure

For event-history answers, prefer this structure when applicable:

- **Scope:** equipment identifier and time range.
- **Result:** concise answer or calculated metric.
- **Evidence:** source timestamps, status codes/names and record context.
- **Calculation:** formula, interval boundaries, and classification assumptions (for calculated results).
- **Interpretation / pattern:** clearly labeled observations, not asserted root cause.
- **Unknowns:** information that cannot be established from the records or supplied definitions.

Keep the response concise for simple lookups and expand into a chronological timeline when the request requires incident reconstruction.
