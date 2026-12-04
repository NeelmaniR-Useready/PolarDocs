# POLAR SEMICONDUCTOR | NETVISION EQUIPMENT HISTORY COPILOT

# TECHNICAL ALIGNMENT BRIEF

## NetVision Equipment History Copilot

**Correlated findings for EQUIPHIS4, equipment status, repair codes, and preventive maintenance**

| Document information | Detail |
| --- | --- |
| Prepared for | UseReady technical review and implementation alignment |
| Prepared by | Polar Semiconductor |
| Date | 1 December 2026 |
| Document status | Vendor review working paper - confirmed findings separated from open decisions |
| Primary objective | Provide one correlated, implementation-ready view of the information established to date |

> **Core principle:** Use NetVision-maintained reference data and recorded metrics. Do not hardcode status classifications, status relationships, repair-code meanings, PM outcomes, or metric formulas in the Copilot prompt or application logic.

Working basis: supplied EQUIPHIS4 SQL, dbo.EQUIPST1 / dbo.EQUIPST2 / dbo.EQUIPST_LINK findings, dbo.EQUIPREPAIRCODES extract, dbo.EQUIPHIS_PM schema and sample records, and prior vendor-review documents. No live database execution was performed for this brief.

---

## Contents

1. Executive summary and decisions reached
2. Scope, evidence, and confidence model
3. Correlated source architecture and data lineage
4. EQUIPHIS4 view anatomy and event-row semantics
5. STATUS1 classifications and STATUS2 relationships
6. Repair-code findings and historical linkage
7. Preventive-maintenance findings from EQUIPHIS_PM
8. Copilot semantic-model and calculation requirements
9. Data-quality controls, open decisions, and risks
10. UseReady deliverables and acceptance tests

Appendices: field-level correlation, mappings, and validation SQL

---

## 1. Executive summary and decisions reached

The evidence now supports a much clearer implementation boundary. EQUIPHIS4 is a unioned presentation view combining equipment-history status rows with equipment-comment rows. It is not safe to treat every row as a state transition. The Copilot model must identify row type, preserve event ordering, and use maintained lookup tables for interpretation.

| Area | Current status | Correlated conclusion |
| --- | --- | --- |
| EQUIPHIS4 row model | Confirmed | Status/event rows originate in dbo.EQUIPHIS; commentary rows originate in dbo.EQUIPHIS_COMMENTS. The two branches populate different fields. |
| Primary state classification | Confirmed | dbo.EQUIPST1 is the authoritative maintained source for availability, production, and SEMI E10 flags. |
| Secondary status meaning | Confirmed | dbo.EQUIPST2 provides activity/reason descriptions; it does not independently determine Up/Down. |
| STATUS1/STATUS2 pairing | Confirmed | dbo.EQUIPST_LINK defines configured pairs through Status1CodeId and Status2CodeId; the supplied EQUIPHIS4 SQL does not join this table. |
| Repair-code definitions | Confirmed | dbo.EQUIPREPAIRCODES contains equipment-specific classifications; dbo.EQUIPHIS.RepairCodeId links history to the lookup in EQUIPHIS4. |
| Repair-code history table | Confirmed absent | There is no separate repair-code history table in the supplied design; repair selection is carried on the history record. |
| Preventive-maintenance analytics | Confirmed source | dbo.EQUIPHIS_PM contains PM scheduling, execution, duration, 48-hour survival, next-scheduled survival, qualification, and score fields. |
| Availability / MTTR / MTBF formulas | Open | Approved failure, recovery, denominator, NOOP, and historical-definition rules still require SME/vendor confirmation. |

> **Implementation consequence:** UseReady should build governed joins and semantic measures over the source tables, with explicit exception handling. Static prompt mappings or CASE statements should be treated as noncompliant unless they are generated from and refreshed against the maintained sources.

### Top five vendor actions

1. Demonstrate the exact row-type logic for EQUIPHIS4 and prove that comment rows cannot create false status transitions.
2. Demonstrate refreshable joins to EQUIPST1, EQUIPST2, EQUIPST_LINK, EQUIPREPAIRCODES, and EQUIPHIS_PM without hardcoded classifications.
3. Reconcile the stated 28-column scope with the supplied EQUIPHIS4 definition, which lists 27 named output columns.
4. Validate event-interval, PM-downtime, availability, and reliability calculations against known NetVision outputs, including existing WINSQL_A16H and WINSQL_A16R logic where applicable.
5. Close the remaining business rules: NOOP, IGNORE_RECORD, simultaneous events, inactive/current versus historical definitions, PM scoring, survival failure criteria, and MTTR/MTBF event definitions.

---

## 2. Scope, evidence, and confidence model

UseReady clarified that the EquipHist work includes review of the EquipHist view, field definitions, timestamps, equipment identifiers, and available event commentary, with each column understood in business context and assessed for relevance to agent questions. This brief organizes the completed discovery around that scope.

| Evidence class | What was reviewed | Confidence / limitation |
| --- | --- | --- |
| Direct database-structure evidence | Supplied SQL definition for dbo.EQUIPHIS4; supplied schemas for dbo.EQUIPST_LINK, dbo.EQUIPREPAIRCODES, and dbo.EQUIPHIS_PM. | High for the supplied versions; deployment/version must still be confirmed. |
| Direct record evidence | 60 supplied STATUS1/STATUS2 links, 1,319 repair-code rows, and 20 EQUIPHIS_PM sample rows. | High for observed values; not proof of all production behavior. |
| Prior vendor-review documents | STATUS1/E10, STATUS2 mapping, PM schema, and PM sample findings. | Useful synthesis; superseded where newer SQL provides stronger evidence. |
| Existing reporting logic | Supplied SQL also exposes WINSQL_A16H and WINSQL_A16R. | Reference implementations to compare; not yet independently validated. |
| Unverified areas | Live constraints, current row counts, effective dating, enforcement at entry time, production report formulas, and vendor ETL. | Open until demonstrated in the target environment. |

### Evidence rules used in this brief

- **Confirmed** means directly supported by a supplied schema, query result, sample record, or SQL definition.
- **Observed** means visible in supplied samples but not yet proven as a complete business rule.
- **Required** means an implementation control needed to preserve correctness or historical interpretation.
- **Open** means UseReady or the NetVision SME must provide a rule, formula, or system demonstration before production acceptance.

### Important scope correction

> **Column count discrepancy:** The external project note referred to 28 EQUIPHIS4 columns. The supplied CREATE VIEW statement names 27 output columns. UseReady should reconcile the missing or differently counted field before finalizing the data dictionary and test suite.

---

## 3. Correlated source architecture and data lineage

**Figure 1. Correlated NetVision source model.** EQUIPHIS4 combines history and comment rows; EQUIPHIS_PM remains a separate PM analytic source.

*Figure content (text rendering of the embedded diagram, titled "NetVision Equipment History - Correlated Source Model"; subtitle: "Confirmed table roles from supplied schemas, records, and SQL; open business rules remain vendor-validation items."):*

- **Boxes (history/view sources, blue):**
  - dbo.EQUIPHIS: Status/event rows, RepairCodeId + IGNORE_RECORD
  - dbo.EQUIPHIS_COMMENTS: Comment rows, COMMENTTYPE + LINEORDER
  - dbo.EQUIP + lookups: Description, group, type, kind current equipment attributes
- **Boxes (maintained lookups, teal):**
  - dbo.EQUIPST1: Primary state + availability/E10 flags
  - dbo.EQUIPST2: Secondary activity/reason description
  - dbo.EQUIPSTP: PM code description in EQUIPHIS4
  - dbo.EQUIPREPAIRCODES: Equipment-specific repair classification
- **Box (relationship validation, orange):** dbo.EQUIPST_LINK: Configured STATUS1/STATUS2 pairs (linked by internal IDs)
- **Box (view):** dbo.EQUIPHIS4: Unioned presentation view, status rows + comment rows
- **Box (PM analytics, green):** dbo.EQUIPHIS_PM: Separate PM analytic records, schedule, execution, survival, score
- **Box (target):** Copilot semantic model: Event intervals + governed lookups, PM episode model + quality flags
- **Flows:** EQUIPHIS, EQUIPHIS_COMMENTS, EQUIPST1, EQUIPST2, EQUIPSTP, EQUIPREPAIRCODES, and EQUIP + lookups each feed into EQUIPHIS4. EQUIPST1 and EQUIPST2 also connect to EQUIPST_LINK, and EQUIPST_LINK connects to the Copilot semantic model, labelled "validation context". EQUIPHIS4 feeds the Copilot semantic model. EQUIPHIS_PM feeds the Copilot semantic model directly.
- **Key:** blue = history/view sources | teal = maintained lookups | orange = relationship validation | green = PM analytics

| Source | Role | How it participates |
| --- | --- | --- |
| dbo.EQUIPHIS | Historical status/event records | Feeds status branch of EQUIPHIS4; carries codes, timestamps, IGNORE_RECORD, username, and RepairCodeId. |
| dbo.EQUIPHIS_COMMENTS | Event commentary | Feeds comment branch; carries comment text, COMMENTTYPE, LINEORDER, username, machine, and timestamp. |
| dbo.EQUIPST1 | Primary status dimension | Authoritative availability, production, hard-down, and E10 classification flags. |
| dbo.EQUIPST2 | Secondary status dimension | Secondary activity/reason description; interpret only with STATUS1 context. |
| dbo.EQUIPST_LINK | Configured relationship table | Valid/configured STATUS1/STATUS2 pairs by internal IDs; use for validation, not destructive filtering. |
| dbo.EQUIPSTP | PM-code lookup in EQUIPHIS4 | Provides PM_NAME for history rows; separate from the analytic PM records in EQUIPHIS_PM. |
| dbo.EQUIPREPAIRCODES | Repair-code dimension | Equipment-type/kind-specific classification; directly joined from EQUIPHIS.RepairCodeId. |
| dbo.EQUIP + code tables | Equipment identity and hierarchy | Description, group, type, and kind used on both view branches. |
| dbo.EQUIPSTS | Equipment status settings | Supplies DOWN_PRIORITY as MACHINE_PRIORITY in the view. |
| dbo.EQUIPHIS_PM | PM analytic fact | Separate PM episodes and calculated scheduling, duration, survival, qualification, and score values. |

### Existing reference logic worth preserving

- **WINSQL_A16H** is an existing status-hours view over EQUIPHIS_STATUSHRS that joins equipment attributes and EQUIPST1 classification flags. It is a useful comparison point for availability and E10 hour totals.
- **WINSQL_A16R(@YYYYWW)** is an existing repair-code reporting function. The supplied SQL filters IGNORE_RECORD <> Y, requires RepairCodeId <> -1, carries a prior repair-code record into the reporting window, and derives prior-up / first-maintenance-down context.
- These objects should be treated as reference implementations, not automatically copied. UseReady should reconcile their results and edge-case behavior with the new semantic model.

---

## 4. EQUIPHIS4 view anatomy and event-row semantics

The supplied CREATE VIEW definition establishes two different row types through UNION ALL. Correct row typing is the prerequisite for every downstream duration, state-transition, comment, and repair-code answer.

| Row type | Origin | Defining behavior |
| --- | --- | --- |
| Status / event row | dbo.EQUIPHIS | STATUS1/2 and PM populated; COMMENTS is blank; COMMENTTYPE is constant CS; LINEORDER is 1; IGNORE_RECORD is populated; REPAIRCODE may be populated. |
| Comment row | dbo.EQUIPHIS_COMMENTS | Status, PM, repair, EMPID, and IGNORE_RECORD fields are NULL; COMMENTS, USERNAME, COMMENTTYPE, and LINEORDER come from the comments table. |

### 4.1 Required row-type logic

- Treat a row as a state transition only when the history/status branch is identified; never infer a transition from comment text or COMMENTTYPE alone.
- Retain comment rows as explanatory context attached by MACHINE, DATE_TIME, and LINEORDER, subject to confirmed tie-breaking rules.
- Apply IGNORE_RECORD filtering only to history rows. Comment rows carry NULL in that field and need a separately defined inclusion rule.
- Use both DATE_TIME and DATE_TIME_RUN according to their documented purpose. In the status branch they come from different history columns; in the comment branch both are sourced from the comment timestamp.
- Define deterministic ordering for same-machine / same-time rows using row type, LINEORDER, source key, or another approved tie-breaker.

### 4.2 Join behavior and data-loss risk

The supplied status branch uses INNER JOIN to EQUIPST1, EQUIPST2, EQUIPSTP, EQUIP, and EQUIPSTS, while equipment hierarchy lookups and repair codes use LEFT JOIN. Missing or NULL values in an inner-joined lookup can remove a base EQUIPHIS row from the view. UseReady should quantify that risk rather than assume the view is lossless.

| View behavior | Potential consequence | Required control |
| --- | --- | --- |
| EQUIPST1 / EQUIPST2 / EQUIPSTP inner joins | A missing, NULL, or retired code can suppress the history row. | Reconcile base EQUIPHIS counts to EQUIPHIS4 status rows by reason; preserve exceptions in a quarantine dataset. |
| EQUIP / EQUIPSTS inner joins | Missing equipment master/status configuration can suppress both history or comment rows. | Report unmatched machines and determine the approved fallback. |
| Current equipment lookups | Description/type/group/kind and priority are resolved at query time. | Confirm whether historical reports should use current attributes or an effective-dated snapshot. |
| EQUIPREPAIRCODES left join | History remains but label can be NULL when RepairCodeId is unknown. | Expose RepairCodeId and unmatched-code flag in the semantic model. |

### 4.3 Fields that should not drive logic

- REPAIR1_CODE / REPAIR1_NAME / REPAIR2_CODE / REPAIR2_NAME / REPAIR3_CODE / REPAIR3_NAME are NULL in both branches of the supplied view definition.
- STATUS1_NAME, STATUS2_NAME, PM_NAME, and REPAIRCODE are presentation labels; retain their keys/codes for stable joins and historical interpretation.
- MACHINE_PRIORITY is supplied from EQUIPSTS.DOWN_PRIORITY but its analytic meaning still requires confirmation.

---

## 5. STATUS1 classifications and STATUS2 relationships

### 5.1 STATUS1 is the classification authority

dbo.EQUIPST1 must remain the maintained source for primary equipment-state interpretation. It separates general availability from production and SEMI E10 classifications; these are related but not interchangeable.

| Field group | Representative fields | Use |
| --- | --- | --- |
| Identity / lifecycle | STATUS1_CODE, STATUS1_NAME, Status1CodeId, ACTIVE | Stable lookup identity; inactive definitions remain relevant to history. |
| General state | AVAILABILITY, HARD_DOWN | UP / DOWN / NOOP and hard-down semantics. |
| Production | PRODUCTION_UP, PRODUCTION_DOWN | Production-specific state; do not conflate with general or E10 state. |
| E10 primary | E10_UP, E10_DOWN, E10_NONSCHED | SEMI E10 classification dimensions. |
| E10 detail | E10_UPENG, E10_UPMFG, E10_UPPROD, E10_UPSTNDBY, E10_DOWNSCHED, E10_DOWNUNSCH | Subcategories may overlap or roll up; vendor must validate reconciliation. |
| Operational permissions | ALLOW_LOTMVIN, ALLOW_AUTOMATION, ALLOW_AUTOMATION_CMP, ALLOW_DISPATCH | Operational controls, not duration measures. |
| Workflow / display | NEXT_STATUS1_NAME, COLOR_CODE, OrderPlace | Potential workflow/UI fields; not automatically metric authority. |

### 5.2 Observed classification examples

| Status | Availability | Observed E10 flags | Interpretation |
| --- | --- | --- | --- |
| PROD_UP | UP | E10_UP; E10_UPPROD | Production uptime. |
| MAINT_UP | UP | E10_UP; E10_UPENG | Engineering/maintenance uptime. |
| PROD_DOWN / MAINT_DOWN | DOWN | E10_DOWN; E10_DOWNUNSCH | Observed as unscheduled E10 downtime. |
| PM / PM_DOWN | DOWN | E10_DOWN; E10_DOWNSCHED | Observed as scheduled E10 downtime. |
| SCHED_QUAL | DOWN | E10_DOWN; E10_DOWNSCHED | Scheduled qualification downtime. |
| UNSCHED_QUAL | DOWN | E10_DOWN; E10_DOWNUNSCH | Unscheduled qualification downtime. |
| STANDBY | DOWN | E10_NONSCHED | General DOWN but E10 nonscheduled. |
| STNDBY | UP | E10_UP; E10_UPSTNDBY | Standby uptime. |
| INSTL_DOWN | NOOP | E10_NONSCHED | NOOP with an E10 category. |
| TRNG_DOWN / STNDBY_DOWN / LT_IDLE | NOOP | No supplied E10 flag | Requires explicit treatment. |

### 5.3 STATUS2 and configured relationships

dbo.EQUIPST2 supplies the secondary activity or reason label. dbo.EQUIPST_LINK is the junction table that connects Status1CodeId to Status2CodeId. The supplied working query returned 60 configured links across 16 STATUS1 values and 40 distinct STATUS2 labels. All 60 linked STATUS2 rows were active; PROD_QUAL was the one inactive STATUS1 represented, across three links.

- The same STATUS2 label can appear under multiple primary states; for example, TSTWFR_DELAY, QUAL_BEGIN, and FACIL_DELAY are context dependent.
- Use EQUIPST_LINK to validate configured combinations, but do not INNER JOIN it into historical extraction in a way that drops NULL, inactive, or no-longer-configured combinations.
- The supplied EQUIPHIS4 SQL joins EQUIPST1 and EQUIPST2 directly by codes and does not use EQUIPST_LINK. Therefore a row can appear in EQUIPHIS4 even if its pair is not present in the current link table.
- Preserve inactive definitions and record whether a historical pair is currently configured; do not rewrite the historical event.

### 5.4 Remaining STATUS decisions

| Decision | Required clarification |
| --- | --- |
| STATUS2 code 0 | Define blank code 0 and distinguish it from NULL. |
| BEGIN / CONT / DELAY | Confirm whether these are formal workflow transitions or descriptive activity labels. |
| Enforcement | Confirm whether NetVision enforces EQUIPST_LINK during data entry and how exceptions are recorded. |
| History | Determine whether EQUIPST1 flags or link relationships changed historically and whether effective dating exists. |
| NOOP | Define whether NOOP preserves prior state, excludes time, or forms a distinct interval by code. |

---

## 6. Repair-code findings and historical linkage

Repair-code discovery is now substantially resolved. dbo.EQUIPREPAIRCODES is the maintained definition source, and the supplied EQUIPHIS4 SQL shows the historical join directly: RC.RepairCodeId = HIS.RepairCodeId. There is no separate repair-code history table in the supplied design.

### 6.1 Confirmed structure and extract profile

| Profile item | Observed value | Interpretation |
| --- | --- | --- |
| Rows reviewed | 1,319 | Supplied lookup extract. |
| Active / inactive | 1,087 active; 232 inactive | Inactive definitions remain necessary for historical interpretation. |
| Machine types | 49 distinct MACHINE_TYPE values | Repair-code labels are equipment specific. |
| Distinct labels | 677 case-insensitive labels | Labels are not globally unique identifiers. |
| Labels reused across types | 211 labels appear in more than one machine type | For example Automation, Facilities, Particles, and PM. |
| Machine kinds | 1,318 FAB; 1 ALL | The meaning of ALL requires confirmation; do not assume wildcard behavior. |
| Sequence quality | 11 NULL REPAIRCODESEQ values; 149 duplicate sequence groups within a machine type/kind | REPAIRCODESEQ is display order, not identity. |

### 6.2 Repair-code semantics

The REPAIRCODE values are heterogeneous. They include components, symptoms, maintenance activities, software/automation events, and administrative outcomes. The agent should call them recorded repair classifications unless separate evidence establishes root cause.

| Category | Examples from the extract | Agent wording |
| --- | --- | --- |
| Components | Pump; Valve; Motor; RF Generator | May identify affected subsystem, not cause. |
| Symptoms | Vacuum Leak; High Particles; Over Temperature | Observed symptom or condition. |
| Activities | PM; Cleaning; Adjustment | Work performed or maintenance classification. |
| Software / automation | Software Reset; FabGuard; Automation | Control-system or automation context. |
| Administrative | No Issues Found; Did Not Investigate | Outcome or documentation status. |

### 6.3 Required repair-code model

- Use RepairCodeId as the record identifier; keep the human label as an attribute.
- Resolve applicability using MachineTypeId and, when present, MachineKindId. Do not assume the same label means the same thing for every machine type.
- Use ACTIVE to control current selection lists, not to exclude historical events.
- Expose unmatched RepairCodeId and inactive-definition indicators as data-quality attributes.
- Retain the base event timestamp, machine, status context, and user/comment context when answering repair-code questions.
- Validate semantic results against WINSQL_A16R behavior, including IGNORE_RECORD and RepairCodeId = -1 handling.

### 6.4 Remaining repair-code decisions

1. Confirm whether MachineKindId = ALL is a true wildcard and how it should be combined with FAB-specific definitions.
2. Confirm whether repair-code classifications are intended as symptom, component, corrective action, root cause, or general user-selected category in approved reporting.
3. Confirm whether repair-code definitions or machine applicability changed historically and whether snapshots exist.

---

## 7. Preventive-maintenance findings from EQUIPHIS_PM

dbo.EQUIPHIS_PM is the authoritative source identified for recorded PM analytic results. It is separate from EQUIPHIS4 and contains both event timestamps and precomputed measures. UseReady should preserve this distinction: PM activity records are not identical to unique equipment-downtime intervals.

### 7.1 Field groups

| Field group | Fields | Interpretation |
| --- | --- | --- |
| Identity / schedule | EquipHisPmId, MACHINE, PM_NAME, PM_DATE_ORIGINAL, PM_DATE_PUSHMAX, PM_ADD_DAYS, PM_DATE_NextScheduled, PM_Planned | PM episode identity and scheduling context. |
| Execution | PM_DATE_PMDOWN, PM_DATE_PMBEGIN, PM_DATE_PRODUP, PM_BeginDelayHrs, PM_DurationHrs, ExpectedDurationHrs, PM_CompleteOnTime | Separates waiting/start delay from PM work and return to production. |
| 48-hour reliability | PM_Survival48HrDurationHrs, PM_Survival48Hr, PM_Survival48HrFailStatus, PM_Survival48HrFailComments | Stored post-PM reliability result. |
| Next-scheduled reliability | PM_NextScheduledDurationHrs, PM_SurvivalNextScheduledDurationHrs, PM_SurvivalNextScheduled, failure status/comments | Survival through next scheduled PM. |
| Qualification / score | QualCount, PScore, PScorePotential | Formulas remain open. |

### 7.2 Findings supported by the 20 supplied sample rows

| Finding | Example | Interpretation |
| --- | --- | --- |
| Start delay | MRL325.1 | PM Down 13:54:46; PM Begin 17:20:34; recorded delay 3.43 hours. Sample supports PM_BeginDelayHrs = PM Begin - PM Down, subject to rounding/exception rules. |
| PM duration | MRL325.1 | PM Begin 17:20:34; Production Up 23:54:17; recorded duration 6.57 hours. PM_DurationHrs excludes the 3.43-hour pre-start delay. |
| Shared interval | KLASEM302 | MONTHLY and WEEKLY records share the same timestamps and 0.73-hour duration. Two PM records, one observed downtime interval. |
| Shared interval | WB85 | ANNUAL and QUARTERLY records share the same PM Down / Begin / Production Up timestamps. Activity counts and downtime totals must be separate. |
| 48-hour failure | WB85; LINK-16; TENCOR6420 | Observed survival durations 1.82, 12.27, and 0.07 hours with N flags. |
| 48-hour success | ELIPS311 | Observed 48-hour duration with Y flag. |
| Incomplete records | Multiple samples | Some rows have Production Up with NULL PM Begin; others have missing timestamps. Do not convert to zero-duration PMs. |

### 7.3 PM modeling rules

- Use stored PM measures for NetVision-consistent reporting, but label them as recorded measures until calculation logic is validated.
- Do not sum PM_DurationHrs across records to obtain equipment downtime. Union or deduplicate overlapping machine intervals using an approved episode key.
- Keep planned status, completion-on-time, expected duration, and actual duration as distinct concepts.
- Use the stored 48-hour measure rather than silently replacing it with a 24-hour window. A separate 24-hour analysis must be explicitly named.
- Preserve NULL values and surface incomplete or exceptional records.
- Use EQUIPST1 for E10 state classification; PM metrics and E10 downtime answer different questions.

### 7.4 Remaining PM decisions

| Decision | Required definition |
| --- | --- |
| Duration formulas | Confirm rounding and handling when PM Begin or Production Up is NULL. |
| On-time completion | Define PM_CompleteOnTime using original date, push maximum, added days, expected duration, or another rule. |
| 48-hour survival | Confirm window start and which subsequent status transitions count as failure. |
| Next-scheduled survival | Define success, failure, and NULL semantics. |
| PScore / potential | Provide approved formula and permitted range, including negative values observed in samples. |
| QualCount | Define qualifying event and relationship to PM completion. |
| Episode key | Approve the method that groups multiple PM records into one physical downtime interval. |

---

## 8. Copilot semantic-model and calculation requirements

### 8.1 Recommended semantic layers

| Layer | Purpose | Non-negotiable control |
| --- | --- | --- |
| Raw evidence | Preserve source rows and keys from EQUIPHIS, EQUIPHIS_COMMENTS, lookups, EQUIPHIS_PM, and reference reporting objects. | No inferred state changes; retain NULL/inactive/unmatched values. |
| Typed event stream | Classify status rows versus comment rows; order deterministically by machine and event time. | Comment-only rows cannot change equipment state. |
| Governed dimensions | Refresh EQUIPST1, EQUIPST2, EQUIPST_LINK, EQUIPREPAIRCODES, EQUIPSTP, and equipment hierarchy. | No prompt/static mappings; retain active and inactive definitions. |
| Status intervals | Create clipped machine intervals from valid status transitions, with explicit open-interval and correction rules. | One continuous Down episode can contain multiple Down-to-Down status changes. |
| PM episodes | Separate PM activity records from unique machine downtime intervals; attach stored survival and score fields. | Avoid duplicate downtime when multiple PM types share timestamps. |
| Measures / answers | Availability, E10, downtime, PM performance, repair classification, MTTR, and MTBF with source-field explanations. | Every answer states whether it is recorded or derived and lists exceptions. |

### 8.2 Status-interval algorithm

1. Start with nonignored, typed status rows for the requested equipment and analysis window, including the last valid status before the window when needed.
2. Sort using an approved deterministic key. Document how corrected, duplicate, and simultaneous timestamps are handled.
3. For each valid transition, end the interval at the next valid transition or reporting-window boundary; clip intervals to the query window.
4. Join the interval to the applicable EQUIPST1 definition. If only current lookup values are available, flag the historical-classification limitation.
5. Aggregate general availability, production availability, and E10 categories independently. Do not assume all categories are mutually exclusive.
6. Count a downtime episode using the approved failure/recovery rule; do not increment failure count for every Down-to-Down category change.
7. Attach comments and repair classifications as context without allowing them to create state transitions.

### 8.3 Metric guardrails

| Metric | Primary evidence | Guardrail |
| --- | --- | --- |
| General availability | EQUIPST1.AVAILABILITY | Define NOOP and denominator. Do not substitute E10 flags. |
| Production availability | PRODUCTION_UP / PRODUCTION_DOWN | Confirm planned-time exclusions and denominator. |
| E10 availability | E10_UP / E10_DOWN / E10_NONSCHED and detail flags | Validate rollups and overlapping subcategories. |
| Scheduled / unscheduled downtime | E10_DOWNSCHED / E10_DOWNUNSCH | Classification of time; not automatically a failure or repair event. |
| PM duration | EQUIPHIS_PM stored fields | Separate pre-start delay, maintenance duration, and total PM-down interval. |
| Post-PM reliability | Stored 48-hour and next-scheduled fields | Confirm failure-state and window rules before inference. |
| MTTR / MTBF | Derived only after approved event definitions | Require failure start, recovery state, operating-time denominator, exclusions, and censoring rules. |

### 8.4 Answer transparency requirement

> **Agent behavior:** Each analytic answer should disclose the source table/field, whether the value is recorded or derived, the time window and filters, the classification basis, and any unmatched, inactive, NULL, incomplete, or overlapping records that could affect interpretation.

---

## 9. Data-quality controls, open decisions, and risks

| Risk | Failure mode | Impact | Required control |
| --- | --- | --- | --- |
| Row-type contamination | Comment rows treated as transitions | False durations and status sequences | Type rows before sequencing; test known comment-only timestamps. |
| Inner-join loss | Missing lookup row suppresses history | Silent undercount | Base-to-view count reconciliation and unmatched-code dataset. |
| Current lookup drift | Old event interpreted with current flags/attributes | Nonreproducible history | Effective-date or snapshot decision; disclose limitation. |
| Unconfigured status pair | Historical pair absent from current EQUIPST_LINK | Event dropped or labeled invalid | Keep event; flag current-configuration mismatch. |
| Inactive definition filtering | Inactive status/repair code excluded | Historical meaning lost | Retain inactive definitions for history; ACTIVE only controls current selection. |
| Shared PM downtime | Multiple PM rows share timestamps | Double-counted downtime | Episode-level union/deduplication. |
| NULL / incomplete PM | Missing PM Begin or Production Up | False zero or completion | Preserve NULL; classify completeness. |
| Duplicate timestamps | Nondeterministic transition order | Unstable intervals | Approved tie-break key and regression tests. |
| NOOP ambiguity | Unknown denominator treatment | Availability distortion | Per-code business rule and worked examples. |
| Repair-label ambiguity | Label treated as root cause | Misleading answers | Use recorded classification wording unless causal evidence exists. |

### Decision register for UseReady / NetVision SME

| ID | Decision | Owner | Gate |
| --- | --- | --- | --- |
| D1 | EQUIPHIS4 column count and deployed SQL version | UseReady + Polar DBA | Before data-dictionary sign-off |
| D2 | IGNORE_RECORD and comment-row inclusion | NetVision SME | Before interval calculations |
| D3 | DATE_TIME vs DATE_TIME_RUN and tie-breaking | NetVision SME + UseReady | Before event sequencing |
| D4 | NOOP and availability denominators | Business owner + NetVision SME | Before availability acceptance |
| D5 | Historical lookup / effective dating | Polar data owner | Before historical certification |
| D6 | STATUS2 0/NULL, workflow semantics, link enforcement | NetVision SME | Before status-context sign-off |
| D7 | Repair-code semantics and MachineKindId = ALL | Maintenance SME | Before causal repair analysis |
| D8 | PM on-time, survival, score, qualification, episode key | Maintenance SME + UseReady | Before PM analytics acceptance |
| D9 | MTTR/MTBF failure and recovery definitions | Reliability owner | Before reliability metric release |

---

## 10. UseReady deliverables and acceptance tests

### 10.1 Required deliverables

| Deliverable | Minimum content |
| --- | --- |
| Data dictionary | All deployed EQUIPHIS4 fields plus source branch, type, business meaning, key status, NULL behavior, and example. |
| Lineage map | Base-table and join lineage for EQUIPHIS4, status relationships, repair codes, and EQUIPHIS_PM. |
| Semantic model specification | Row typing, event sequencing, interval derivation, lookup refresh, PM episode logic, and quality flags. |
| Metric catalog | Approved formulas and denominators for availability, E10, PM performance, downtime, MTTR, and MTBF. |
| Exception report | Unmatched lookups, inactive definitions, unconfigured pairs, NULL/incomplete PM rows, duplicate timestamps, and overlapping PM records. |
| Regression test pack | Known machine histories and expected outputs, including current NetVision report comparisons. |
| Operational runbook | Refresh, monitoring, reconciliation, definition-change handling, rollback, and ownership. |

### 10.2 Acceptance test matrix

| Test | Method | Pass criterion |
| --- | --- | --- |
| A1 - Dynamic lookup | Change a nonproduction EQUIPST1 classification, refresh, and show changed agent output without prompt/code deployment. | Revised value appears; production configuration is not modified. |
| A2 - Row typing | Use a timestamp containing status and comment rows. | Only the status row changes state; comments remain context in LINEORDER. |
| A3 - View completeness | Reconcile EQUIPHIS base rows to EQUIPHIS4 status rows by join outcome. | Every missing row has an explainable lookup/master-data reason. |
| A4 - Inactive history | Query a historical PROD_QUAL or inactive repair-code event. | Event remains interpretable and is labeled inactive/current-state appropriately. |
| A5 - Status pair validation | Use a historical pair absent from current EQUIPST_LINK. | Event is retained and flagged, not discarded. |
| A6 - PM overlap | Use KLASEM302 and WB85 sample patterns. | Activity counts remain separate while equipment downtime is counted once. |
| A7 - PM formula | Reproduce MRL325.1 start delay and PM duration. | Approximately 3.43 and 6.57 hours, with documented rounding. |
| A8 - PM survival | Reproduce one Y and one N 48-hour sample. | Stored result and failure context are returned without substituting a 24-hour rule. |
| A9 - Repair code | Resolve the same label on different machine types. | Correct RepairCodeId/type context; no global-label assumption. |
| A10 - Existing reports | Compare a representative period to WINSQL_A16H / WINSQL_A16R and approved reports. | Differences are explained and accepted by the data owner. |
| A11 - Edge cases | Exercise NULL, unknown, duplicate timestamp, open interval, zero duration, and IGNORE_RECORD rows. | Deterministic documented handling; no silent coercion. |

### 10.3 Recommended review sequence

1. Confirm the deployed EQUIPHIS4 SQL and sign the field-level data dictionary.
2. Approve row typing, event ordering, and exception retention before building time measures.
3. Approve status and NOOP metric rules, then validate intervals and availability.
4. Approve repair-code and PM episode semantics, then validate repair and PM analytics.
5. Approve failure/recovery rules last, then release MTTR/MTBF.
6. Run the full regression pack and obtain Polar data-owner sign-off before production use.

---

## Appendix A. EQUIPHIS4 field-level correlation

The following table is derived from the supplied CREATE VIEW statement. It shows how each named output behaves in the two UNION ALL branches. The supplied definition contains 27 named columns; reconcile this with the 28-column project statement.

| Field | Status branch | Comment branch | Implementation note |
| --- | --- | --- | --- |
| DATE_TIME_RUN | HIS.DATE_TIME_RUN | EQC.DATE_TIME | Load/run timestamp for history; equals comment time on comment rows. |
| EMPID | HIS.EMPID | NULL | Employee identifier only on history rows. |
| MACHINE | HIS.MACHINE | EQC.MACHINE | Primary equipment identifier. |
| MACHINE_DESCRIPTION | EQP.DESCRIPTION | EQP.DESCRIPTION | Current equipment-master description. |
| MACHINE_GROUP | MG.MACHINE_GROUP | MG.MACHINE_GROUP | Equipment hierarchy lookup. |
| MACHINE_TYPE | MT.MACHINE_TYPE | MT.MACHINE_TYPE | Equipment hierarchy lookup; relevant to repair-code applicability. |
| MACHINE_KIND | MK.MACHINE_KIND | MK.MACHINE_KIND | Equipment hierarchy lookup; ALL semantics remain open. |
| DATE_TIME | HIS.DATE_TIME | EQC.DATE_TIME | Event/comment time used for correlation and sequencing. |
| STATUS1_CODE | HIS.STATUS1_CODE | NULL | Primary state code. |
| STATUS1_NAME | ST1.STATUS1_NAME | NULL | Primary state label from EQUIPST1. |
| STATUS2_CODE | HIS.STATUS2_CODE | NULL | Secondary context code. |
| STATUS2_NAME | ST2.STATUS2_NAME | NULL | Secondary label from EQUIPST2. |
| PM_CODE | HIS.PM_CODE | NULL | PM code on history row. |
| PM_NAME | STP.PM_NAME | NULL | PM description from EQUIPSTP. |
| REPAIR1_CODE | NULL | NULL | Unused in supplied definition. |
| REPAIR1_NAME | NULL | NULL | Unused in supplied definition. |
| REPAIR2_CODE | NULL | NULL | Unused in supplied definition. |
| REPAIR2_NAME | NULL | NULL | Unused in supplied definition. |
| REPAIR3_CODE | NULL | NULL | Unused in supplied definition. |
| REPAIR3_NAME | NULL | NULL | Unused in supplied definition. |
| IGNORE_RECORD | HIS.IGNORE_RECORD | NULL | History-row exclusion indicator; comment handling needs separate rule. |
| COMMENTS | '' (blank) | EQC.COMMENTS | Comment text appears only on comment rows. |
| USERNAME | HIS.USERNAME | EQC.USERNAME | User recorded on each source branch. |
| COMMENTTYPE | 'CS' | EQC.COMMENTTYPE | Constant CS on status rows; source type on comments. |
| LINEORDER | 1 | EQC.LINEORDER | Constant 1 on status rows; source order on comments. |
| MACHINE_PRIORITY | STS.DOWN_PRIORITY | STS.DOWN_PRIORITY | Current equipment priority from EQUIPSTS. |
| REPAIRCODE | RC.REPAIRCODE | NULL | Repair label via HIS.RepairCodeId; keep the ID in semantic ingestion. |

---

## Appendix B. Configured STATUS1 / STATUS2 mappings

The supplied working query returned the following 60 configured relationships. The table summarizes secondary descriptions by primary state; it does not prove historical enforcement or effective dating.

| STATUS1 | Configured STATUS2 descriptions |
| --- | --- |
| SETUP_DOWN | PROCYON_COAT; SETUP_DELAY; TUNING; BAFFLE_CHANGE |
| MAINT_DOWN | VENDOR_DELAY; VENDOR_WORK; MAINT_DELAY; MAINT_BEGIN; MAINT_CONT; TSTWFR_DELAY |
| PROD_QUAL (inactive) | QUAL_BEGIN; QUAL_CONT; QUAL_DELAY |
| DELAY_DOWN | TOOLTIME_DELAY; TSTWFR_DELAY |
| MACHINE_QUAL | QUAL_BEGIN; QUAL_CONT; QUAL_DELAY |
| SUBFAB_DOWN | FACIL_BEGIN; FACIL_CONT; FACIL_DELAY |
| FACIL_WORK | FACIL_BEGIN; FACIL_CONT; FACIL_DELAY |
| ENG_DOWN | ENG_SPEC; ENG_QUAL; ENG_SPC; ENG_FG; ENG_BEGIN; ENG_CONT; ENG_DELAY |
| QUAL_REVIEW | REVIEW_BEGIN; REVIEW_CONT; REVIEW_DELAY |
| SUPPLY_DOWN | CONTRACT_PART; E_REQ; CRIB_PART; MAINT_PART; LIQUID_GAS |
| SCHED_QUAL | REQUAL_BADWAFER; QUAL_BEGIN; QUAL_CONT; QUAL_DELAY |
| EQUIPREP_DOWN | VENDOR_DELAY; VENDOR_WORK |
| SUST_DOWN | SUST_BEGIN; SUST_CONT; SUST_DELAY |
| PM_DOWN | PM_BEGIN; PM_CONT; TSTWFR_DELAY; PM_DELAY; PM_PUSH |
| UNSCHED_QUAL | REQUAL_BADWAFER; QUAL_BEGIN; QUAL_CONT; QUAL_DELAY |
| FACIL_DOWN | FACIL_BEGIN; FACIL_CONT; FACIL_DELAY |

---

## Appendix C. Vendor verification SQL for status relationships

```sql
SELECT
    S1.STATUS1_CODE,
    S1.STATUS1_NAME,
    S2.STATUS2_CODE,
    S2.STATUS2_NAME,
    S1.ACTIVE AS STATUS1_ACTIVE,
    S2.ACTIVE AS STATUS2_ACTIVE
FROM dbo.EQUIPST_LINK L
INNER JOIN dbo.EQUIPST1 S1
    ON L.Status1CodeId = S1.Status1CodeId
INNER JOIN dbo.EQUIPST2 S2
    ON L.Status2CodeId = S2.Status2CodeId
ORDER BY
    S1.STATUS1_CODE,
    S2.STATUS2_CODE;
```

---

## Appendix D. Evidence inventory and version notes

| Evidence | Used for |
| --- | --- |
| NetVision_EQUIPHIS4_Vendor_Review_With_STATUS2.docx | STATUS1/E10 design, STATUS2 lookup, configured relationship findings, vendor questions. |
| NetVision_EQUIPHIS4_Vendor_Review_With_PM_Findings.docx | STATUS2 findings plus EQUIPHIS_PM schema and sample-record observations. |
| Supplied dbo.EQUIPHIS4 SQL | Two-branch view lineage; direct repair-code join; lookup and equipment joins; existing WINSQL_A16H and WINSQL_A16R logic. |
| dbo.EQUIPST_LINK schema and working-query output | Three-column junction table and 60 configured relationships. |
| dbo.EQUIPREPAIRCODES schema and 1,319-row extract | Equipment-specific repair classification profile, activity state, and ordering behavior. |
| dbo.EQUIPHIS_PM schema and 20 samples dated 27 November 2026 | Scheduling, delay, duration, shared intervals, survival, incomplete records, and scoring fields. |
| UseReady project clarification | Review view fields, timestamps, equipment identifiers, and event commentary in business context. |

> **Validation status:** This brief correlates the evidence supplied to date. It does not certify the production database, deployed view version, business formulas, or UseReady implementation. Those items are acceptance-test gates in Section 10.

---

*UseReady Technical Alignment Brief | Page 1*
