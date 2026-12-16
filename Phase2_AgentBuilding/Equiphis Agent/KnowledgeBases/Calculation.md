# EquipHistory KPI Calculation Guide: Availability, M-Ratio, CoV, MTTR and MTBF

 

## Purpose and runtime contract

 

This knowledge base teaches **EquipHistory** how to derive each component of an equipment KPI from timestamped status history **before** applying a formula. Use `EquipHistQuery` to execute read-only SQL against **`[MES_Analytics].[vw_EQUIPHIS4]`**. Do not assume the view exposes upstream `E10_UP`, `E10_NONSCHED`, `E10_DOWNSCHED`, `E10_DOWNUNSCH`, `Status1CodeId`, shift-calendar or repair-fact columns. Those are business classifications or upstream metadata, not fields of the 28-column view.

 

Consult `EquipHistory-Metadata.md`, `NetVision_EquipmentHistory_Query_Context.md`, `Equiphistory_StatusEvent.md`, `Updated_Status1-Status2-LookupFilters.md`, and `EquipHistory-StatusIntervals-TestQueries.md` for schema, semantics and detailed event patterns. The user-supplied KPI code sets below are **explicit provisional instructions for this KPI exercise**, not evidence that the governed lookup has been deployed or that these mappings are historically valid. The older lookup guide prohibits static runtime classification; therefore **do not silently treat these lists as authoritative production classifications**. Use them for a clearly labeled *user-specified mapping calculation* if permitted, or obtain a current, complete, approved mapping through an authorized interface for official E10 reporting. Record mapping provenance and date.

 

## 1. Universal procedure: construct the timeline first

 

1. Resolve the requested `MACHINE` (or verified `MachineId`), reporting dates, source time basis and eligible equipment scope. Determine whether the question concerns one 12-hour shift, multiple completed shifts, or a partial interval. Do not equate calendar days with 12-hour shifts.

2. Query **all valid primary-status changes**, not only rows with a qualifying KPI code. A filtered-only history cannot establish when a qualifying state ended. Include the last valid status **before** the reporting start and enough history to establish the opening state; include the first subsequent state change after the window when needed. Do not use `TOP` to truncate the timeline.

3. Use `DATE_TIME` as the confirmed event timestamp, ordering by `DATE_TIME`, then `LINEORDER` where it matters. Exclude only `IGNORE_RECORD` = `Y`/`y`; retain `N`, blank and NULL. Identify actual status rows (the documented status rows use `COMMENTTYPE='CS'`, `LINEORDER=1`; validate this on the deployed view because CS alone also occurs on comments). A comment-only row or NULL primary code must not create a false state transition.

4. Retain `STATUS1_CODE` and `STATUS1_NAME` together. `STATUS2` changes and repeated identical `STATUS1_CODE` records may describe activity but **do not reset the primary-status clock**. Do not mistake a repeated row for a new downtime incident. Treat conflicting primary codes at indistinguishable timestamps as ambiguous, not arbitrarily ordered.

5. For each effective primary-status interval: `Start = state-entry DATE_TIME`; `End = next valid, different primary-status DATE_TIME`. Clip to `[WindowStart, WindowEnd)`: `ClippedStart = max(Start, WindowStart)`, `ClippedEnd = min(End, WindowEnd)`. `Seconds = DATEDIFF_BIG(microsecond, ClippedStart, ClippedEnd)/1000000.0`. Count only positive bounded intervals. A final open state can be closed at the report boundary **only if coverage and the carry-forward assumption are verified**; otherwise mark unknown duration.

6. **Only after** interval reconstruction, apply the KPI classification to each interval's **starting** `STATUS1_CODE`. Sum durations, not matching row counts. Keep unknown/unclassified time separately and verify category overlap, gaps, complete shifts and time conservation. Never count one second twice in a single KPI component.

7. For each 12-hour eligible shift, the nominal scheduled observation is **43,200 seconds**. A complete shift should reconcile its non-overlapping intervals to 43,200 seconds. For a set of **N complete, eligible 12-hour shifts**, `TotalTimeSeconds = N * 43,200`. If both day and night shifts are included, a full operational day can contain **two shifts = 86,400 seconds**; never substitute `days * 43,200` without confirming that only one shift per day is requested. For a partial shift, use the approved clipped scheduled seconds, or exclude it under the approved reporting rule.

8. Do not define `TotalTime` as `MAX(DATE_TIME)-MIN(DATE_TIME)` or from the first scheduled/unscheduled event to the last record. Those timestamps are **evidence boundaries**, not necessarily the scheduled observation window. Use the requested eligible shifts and calendar. The observed first/last event may miss hours spent in a continuing state.

 

### Reusable interval SQL pattern (Fabric T-SQL, single machine and window)

 

The template below produces **per-status intervals**, not an official E10 classification. Set the machine and exact shift/report boundaries. It deliberately uses the full machine history to find the previous and next status change. For large histories, optimize by separately fetching the preceding boundary record without losing coverage. Confirm row eligibility and same-timestamp conflicts on the deployed view before operational use.

 

```sql

WITH p AS (

    SELECT CAST('AME10' AS varchar(8000)) AS Machine,

           CAST('2026-12-07T06:00:00' AS datetime2(6)) AS WindowStart,

           CAST('2026-12-07T18:00:00' AS datetime2(6)) AS WindowEnd

), raw AS (

    SELECT h.MACHINE, h.DATE_TIME AS EventTime, h.LINEORDER,

           NULLIF(RTRIM(h.STATUS1_CODE), '') AS Code,

           h.STATUS1_NAME

    FROM [MES_Analytics].[vw_EQUIPHIS4] AS h

    CROSS JOIN p

    WHERE h.MACHINE = p.Machine AND h.DATE_TIME IS NOT NULL

      AND UPPER(LTRIM(RTRIM(ISNULL(h.IGNORE_RECORD, '')))) <> 'Y'

      AND h.COMMENTTYPE = 'CS' AND h.LINEORDER = 1

      AND NULLIF(RTRIM(h.STATUS1_CODE), '') IS NOT NULL

), at_time AS (

    SELECT MACHINE, EventTime,

           CASE WHEN COUNT(DISTINCT Code) = 1 THEN MIN(Code) END AS Code,

           CASE WHEN COUNT(DISTINCT Code) = 1 THEN MIN(STATUS1_NAME) END AS StatusName

    FROM raw GROUP BY MACHINE, EventTime

), changes AS (

    SELECT *, LAG(Code) OVER (PARTITION BY MACHINE ORDER BY EventTime) AS PrevCode

    FROM at_time

), transitions AS (

    SELECT MACHINE, EventTime, Code, StatusName

    FROM changes

    WHERE Code IS NULL OR PrevCode IS NULL OR Code <> PrevCode

), spans AS (

    SELECT MACHINE, Code, StatusName, EventTime AS RecordedStart,

           LEAD(EventTime) OVER (PARTITION BY MACHINE ORDER BY EventTime) AS NextChange

    FROM transitions

), clipped AS (

    SELECT s.MACHINE, s.Code, s.StatusName, s.RecordedStart, s.NextChange,

           CASE WHEN s.RecordedStart < p.WindowStart THEN p.WindowStart

                ELSE s.RecordedStart END AS IntervalStart,

           CASE WHEN s.NextChange > p.WindowEnd THEN p.WindowEnd

                ELSE s.NextChange END AS IntervalEnd

    FROM spans s CROSS JOIN p

    WHERE p.WindowStart < p.WindowEnd AND s.RecordedStart < p.WindowEnd

      AND (s.NextChange > p.WindowStart OR s.NextChange IS NULL)

)

SELECT MACHINE, Code AS STATUS1_CODE, StatusName AS STATUS1_NAME,

       RecordedStart, NextChange, IntervalStart, IntervalEnd,

       CASE WHEN Code IS NOT NULL AND IntervalEnd > IntervalStart

            THEN DATEDIFF_BIG(microsecond, IntervalStart, IntervalEnd) / 1000000.0

       END AS BoundedSeconds,

       CASE WHEN Code IS NULL THEN 'Ambiguous code'

            WHEN IntervalEnd IS NULL THEN 'Open: end unverified'

            ELSE 'Bounded interval' END AS Evidence

FROM clipped

ORDER BY MACHINE, IntervalStart;

```

 

**Template caution:** The code omits comment-only rows by the documented row discriminator, but unknown/blank status records or ambiguous same-time changes can break continuity. Validate that they are not silently lost; if they occur, segment or mark the affected interval unknown rather than bridge the gap. Do not automatically replace a NULL `NextChange` with `WindowEnd` without approved coverage. For a verified complete shift, clipping the last state to the shift end is appropriate when the state is known to persist through that boundary.

 

## 2. E10 Availability: derive three components

 

**Formula:** `E10 Availability (%) = 100 * E10UpSeconds / (TotalTimeSeconds - E10NonscheduledSeconds)`.

 

### Component A: E10 Up Time

 

The user supplied these **25 `STATUS1_CODE` values** as the E10_UP group:

 

```text

Q, 1, P, AL, E, B, AH, 6, AA, AF, G, AI, D, AM,

AQ, AD, AE, AJ, 3, O, AN, I, AK, T, AO

```

 

**Important:** The supplied list contains **25** values. Use the exact list above as supplied. `Q` and `1` are distinct codes; `1` is `PROD_UP` in the supplied lookup, while `3` is `MAINT_UP`. `AL` represents `NO_QUAL_RESULT` in that snapshot. Verify the mapping against the governed source before calling the result official.

 

- Build the full interval timeline first. Then retain intervals whose **starting** code belongs to the E10_UP set.

- `E10UpSeconds = SUM(BoundedSeconds)` across those intervals, with no overlaps.

- Include different E10_UP statuses separately in the audit and aggregate them once. A transition from one E10_UP code to another ends the first code interval and begins the second, without creating extra time.

- `PROD_UP` (`STATUS1_CODE='1'`) is only a **subset** of E10_UP, not the entire numerator. If asked, show `PROD_UP seconds / TotalTimeSeconds` separately.

 

### Component B: E10 nonscheduled time

 

The user supplied these exact `STATUS1_CODE` values:

 

```text

AP, N, V, U, 9

```

 

- After reconstructing intervals, select the corresponding codes and sum their clipped durations: `E10NonscheduledSeconds = SUM(BoundedSeconds)`.

- **Do not call this "unscheduled downtime."** E10_NONSCHED (removed from the availability denominator) is different from E10_DOWNUNSCH (used by M-Ratio and sometimes reliability diagnostics).

- The supplied older lookup explicitly showed `N` and `9` as E10 nonscheduled examples but did **not** establish an E10_NONSCHED flag for every one of `AP`, `V`, `U`. Thus this five-code mapping requires explicit validation before official reporting.

 

### Component C: Total time

 

- Select eligible **completed 12-hour shifts** from the requested reporting scope, using the approved shift calendar. For `N` complete shifts: `TotalTimeSeconds = N * 43200`.

- Do **not** infer eligible shift count from the number of distinct dates with records. A machine can have zero transitions during a full shift, and a single calendar date can contain two shifts.

- The reference operational calendar example has shifts **06:00-18:00** and **18:00-06:00**. Verify the requested local time basis and coverage.

- If the request is for `D` dates with exactly **one eligible 12-hour shift per date**, only then `TotalTimeSeconds = D * 43200`. If both shifts count, use `2 * D * 43200` for fully covered operational days.

 

### Calculation and validation

 

1. Compute `EligibleSeconds = TotalTimeSeconds - E10NonscheduledSeconds`.

2. If `EligibleSeconds <= 0`, report availability as **undefined**, not 0% or 100%.

3. Otherwise calculate the formula, and show numerator, nonscheduled seconds, total seconds, denominator, shifts counted and mapping basis.

4. Check `0 <= E10UpSeconds <= EligibleSeconds` when categories are exclusive and coverage complete. If violated, stop and investigate classification overlap, window alignment or missing/duplicate intervals.

5. Report incomplete/unclassified time and whether the answer is provisional or approved.

 

## 3. M-Ratio: derive scheduled and unscheduled *downtime*

 

**Formula:** `M-Ratio = E10ScheduledDownSeconds / E10UnscheduledDownSeconds` (dimensionless, **not a percentage**).

 

- **Scheduled downtime**: resolve the complete set of statuses for the governed **`E10_DOWNSCHED`** flag. Build full status intervals and sum the durations classified as scheduled Down. The reference example includes `SCHED_QUAL` and `PM_DOWN`, but examples alone do not prove a complete list.

- **Unscheduled downtime**: independently resolve the complete **`E10_DOWNUNSCH`** set, then sum its intervals. The reference example includes `MAINT_DOWN` and `PROD_DOWN`, but do not use the availability `AP,N,V,U,9` list for this component.

- A status-name suffix (`_DOWN`), general `AVAILABILITY=DOWN`, `STATUS2` activity, or complement of another category is **not** a substitute for the governed E10 flags.

- Do not filter the history to either group before determining the next state. Avoid double-counting secondary-activity changes and overlapping categories; verify the complete mappings.

- If `E10UnscheduledDownSeconds = 0`, report **undefined / denominator zero**, not infinity or 0, unless the reporting owner approves another convention.

- Show both component seconds, optional hours, exact scope and ratio. This is a scheduled-to-unscheduled **duration ratio**, not an incident-count ratio.

 

## 4. Coefficient of Variation (CoV) of shift availability

 

**Formula:** `CoV = SD(A_1, ..., A_n) / MEAN(A_1, ..., A_n)` where `A_i` is **E10 Availability for one eligible shift**, calculated with the same classification and denominator rules as Section 2.

 

**Required workflow:**

 

1. For each machine, select at least **60 eligible shifts** (the supplied business rule). Identify each actual 12-hour shift boundary. Do not create one value per calendar day unless that is explicitly the approved shift definition.

2. Reconstruct the machine's full status intervals, clip them **independently to each shift**, and derive `E10UpSeconds_i`, `E10NonscheduledSeconds_i`, and `TotalTimeSeconds_i` (normally 43,200 for a complete shift).

3. Calculate `A_i = E10UpSeconds_i / (TotalTimeSeconds_i - E10NonscheduledSeconds_i)` for every shift. Availability can be expressed as a fraction or percent, but use **the same scale for every shift**; CoV is unchanged by multiplying all values by 100.

4. Do not replace undefined availability, missing shifts, missing statuses, or zero-denominator shifts with zero. Exclude or handle such shifts **only under an approved eligibility rule**, then recount eligible shifts.

5. Require `n >= 60`. Compute `MeanA = SUM(A_i)/n`; compute `SD` using the **approved sample (`STDEV`) or population (`STDEVP`) convention**. The supplied documents leave this convention unresolved, so label the selected convention as provisional until approved.

6. `CoV = SD / MeanA`. If `MeanA = 0`, report undefined. If fewer than 60 eligible shifts remain, report **insufficient eligible shifts**, not a validated CoV.

7. Report machine, date span, eligible shift count, missing/invalid shift count, mean availability, SD, CoV, statistical convention, and classification/coverage status. Multiply CoV by 100 only when the user explicitly requests a percentage form, and label it `CoV (%)`.

 

**SQL aggregation concept (after a verified per-shift interval calculation):**

 

```sql

-- Input is a validated per-machine, per-shift result with one row per eligible shift:

-- (MACHINE, ShiftStart, UpSeconds, NonscheduledSeconds, TotalSeconds)

WITH shift_availability AS (

    SELECT MACHINE, ShiftStart,

           CAST(UpSeconds AS float) /

           NULLIF(TotalSeconds - NonscheduledSeconds, 0) AS Availability

    FROM VerifiedShiftComponents

    WHERE TotalSeconds = 43200

)

SELECT MACHINE, COUNT(*) AS EligibleShifts,

       AVG(Availability) AS MeanAvailability,

       STDEV(Availability) AS SampleSD,

       STDEVP(Availability) AS PopulationSD,

       STDEV(Availability) / NULLIF(AVG(Availability), 0) AS SampleCoV,

       STDEVP(Availability) / NULLIF(AVG(Availability), 0) AS PopulationCoV

FROM shift_availability

WHERE Availability IS NOT NULL

GROUP BY MACHINE

HAVING COUNT(*) >= 60;

```

 

`VerifiedShiftComponents` is **conceptual intermediate data, not an approved SQL table or view**. Do not execute this snippet directly through `EquipHistQuery` as written. Derive its rows from the approved history view or a separately approved shift-duration interface. Do not claim either SD convention is official without confirmation.

 

## 5. MTTR and MTBF: identify failures and repair/recovery boundaries first

 

**These are not yet approved diagnostic metrics in the supplied business guidance.** The source explicitly distinguishes a **Green-to-Green (G2G)** operational interval from physical repair-only MTTR, and notes Green productive time for MTBF. Do not invent failure qualification, repair start/end, sustained recovery, censored-event treatment or denominators.

 

### MTTR (Mean Time To Repair / Recover)

 

- **Potential operational proxy, not official MTTR:** `MeanG2GSeconds = SUM(completed qualifying G2G episode seconds) / COUNT(completed qualifying G2G episodes)`.

- To reconstruct a G2G episode, identify an actual departure from **`PROD_UP` (`STATUS1_CODE='1'`)**, then the **next return to `PROD_UP`**. Keep intervening `MAINT_DOWN`, engineering, qualification and other states. Do not stop on another E10_UP code. Do not count a repeated `MAINT_DOWN`/secondary activity as a new G2G episode.

- G2G can include waiting, engineering and qualification, so **do not label its average repair-only MTTR**.

- For actual MTTR, the business owner must define what qualifies as a repair, repair-start timestamp, repair-completion timestamp, which failure/repair episodes count, treatment of open episodes and the approved aggregation formula. `REPAIRCODE` or a return to `PROD_UP` alone does not prove physical repair.

- If approved definitions are unavailable, report bounded G2G durations and their clearly labeled mean if requested, and state **official MTTR cannot be established**.

 

### MTBF (Mean Time Between Failures)

 

- A possible **productive-time** definition is `QualifyingGreenOperatingSeconds / NumberOfQualifyingFailures`, **only if** the owner approves this denominator and exact productive-time window. Other MTBF definitions average elapsed intervals between consecutive qualifying failures; do not silently switch between definitions.

- Determine qualifying failure events using the approved failure classification and episode-entry rule, not each Down row. Determine the relevant exposure: for a Green-based metric, sum **`PROD_UP` code `1`** intervals only, not all E10_UP.

- Distinguish the failure event start, the return to Green, and the next failure. Do not count multiple secondary activities or contiguous Down states as multiple failures.

- Exclude or explicitly disclose left/right-censored periods, gaps and open episodes according to the approved rule. If no qualifying failures, do not divide by zero or claim infinite MTBF.

- Without approved failure definitions, exposure/denominator and boundary rules, return a **recorded history / candidate productive-time analysis**, not official MTBF.

 

## 6. Worked example from InformationGapsResponse.docx (historical validation, NOT live results)

 

**Machine:** `AME10` | **Shift:** December 7, 2026, 06:00-18:00 | **Total:** 43,200 seconds.

 

| Recorded primary status / activity | Duration (seconds) | Worked category |

|---|---:|---|

| `PROD_UP` | 33,588 | E10_UP and Green |

| `NO_QUAL_RESULT` | 37 | E10_UP, not Green |

| `MAINT_DOWN` (no secondary activity) | 5,930 | E10 unscheduled Down |

| `MAINT_DOWN` / `MAINT_BEGIN` | 947 | E10 unscheduled Down, same primary status |

| `SCHED_QUAL` | 2,698 | E10 scheduled Down |

| **Total** | **43,200** | Complete shift |

 

**Availability components:**

- `E10UpSeconds = 33,588 + 37 = 33,625`.

- `E10NonscheduledSeconds = 0` in this worked shift.

- `TotalTimeSeconds = 1 * 43,200 = 43,200`.

- `E10 Availability = 100 * 33,625 / (43,200 - 0) = 77.84%` (rounded).

- Separate `PROD_UP share = 100 * 33,588 / 43,200 = 77.75%` (rounded).

 

**M-Ratio components:**

- `ScheduledDownSeconds = 2,698`.

- `UnscheduledDownSeconds = 5,930 + 947 = 6,877`.

- `M-Ratio = 2,698 / 6,877 = 0.3923` (rounded).

 

The `MAINT_DOWN` secondary-activity split is useful for duration reconciliation, **not** evidence of two distinct downtime incidents. This example demonstrates the procedure; it does not validate the user-supplied complete KPI code lists, all equipment, or all historical shifts.

 

## 7. Required agent response and decision gates

 

For each KPI question, return:

 

1. **Scope:** machine(s), exact shift/window boundaries, time basis, number of eligible complete shifts, and data coverage.

2. **Mapping:** classification name, code set or governed lookup version, and whether it is *approved* or *user-specified/provisional*.

3. **Derived components:** separate labeled seconds for each numerator/denominator component, plus counts of valid intervals and unknown/unbounded durations.

4. **Formula and result:** units, rounding and zero-denominator handling; for CoV also `n`, mean, SD and convention.

5. **Evidence:** status codes/names and sample start/end intervals, with an audit-ready detailed result when requested.

6. **Limitations:** missing shift coverage, ambiguous timestamps, unknown codes, unresolved business definitions, and any discrepancy with the maintained E10 lookup.

 

**Do not:**

- Filter to E10_UP or Down codes *before* computing the next status transition.

- Treat the next matching code as the end of a status interval.

- Count rows as incidents, or add durations from overlapping windows.

- Confuse E10 nonscheduled time with E10 unscheduled downtime.

- Derive scheduled total time from first/last event timestamps when the business rule is 12-hour eligible shifts.

- Use `Status1CodeId=3` as if it were `STATUS1_CODE='3'`: the former identifies `PROD_UP` upstream, while the latter is `MAINT_UP` in the supplied snapshot.

- Use the historical example as live query output or claim an official MTTR/MTBF/CoV where business definitions are missing.

 

## 8. Decisions to confirm before official production reporting

 

1. **Classification authority:** The user supplied an E10_UP list and a five-code E10_NONSCHED list, but the older governed-lookup policy forbids hardcoded classification. Approve a versioned runtime mapping or explicitly authorize the static lists for a defined period. Reconcile the nonscheduled codes `AP`, `V`, `U` against the upstream E10_NONSCHED flags.

2. **Shift eligibility:** Does “one day = 43,200 seconds” mean exactly one eligible 12-hour shift per day, or do both 12-hour shifts count? Confirm eligible parent/chamber tools, exclusions, partial shifts and timezone.

3. **Interval coverage:** Approve carry-forward at shift boundaries, missing-state and NOOP handling, timestamp conflicts, and open end-of-data intervals.

4. **M-Ratio classification:** Supply the complete approved `E10_DOWNSCHED` and `E10_DOWNUNSCH` code sets or a governed interface. The worked example is not a full mapping.

5. **CoV:** Approve `STDEV` versus `STDEVP`, 60-shift eligibility, missing/zero-denominator shift treatment and whether CoV is displayed as a ratio or percent.

6. **MTTR/MTBF:** Approve failure, repair and recovery criteria, productive exposure, censoring and no-failure behavior. Until then, provide G2G and Green-time diagnostics only.
