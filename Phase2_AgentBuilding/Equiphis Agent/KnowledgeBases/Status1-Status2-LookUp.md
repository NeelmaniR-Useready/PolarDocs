# EQUIPHIS4 Status Semantics and View-Only SQL

## 1. Agent contract: classify in knowledge, filter in SQL

**This document replaces any earlier example that queries or joins the NetVision source tables.** The agent queries only its configured EQUIPHIS4 object. The source lookup snapshots are knowledge, not SQL tables the agent can access.

| Source | Role | What the agent may do |
| --- | --- | --- |
| `dbo.EQUIPST1` snapshot | Authority for primary state: availability, hard-down, production and SEMI E10 classifications | Resolve the requested meaning to exact `STATUS1_CODE` values before generating SQL. |
| `dbo.EQUIPST2` snapshot | Secondary activity or reason labels | Resolve a requested reason to exact `STATUS2_CODE` values when verified. Never use it to classify primary availability. |
| `dbo.EQUIPST_LINK` | Currently configured primary/secondary combinations | Use only as reference when configuration evidence is available. Do not join or restrict history to configured pairs. |
| Configured EQUIPHIS4 object | Queryable history with the 28 columns in Section 6 | Use only its configured name and exposed columns. |

**Object name:** Examples use `[MES_Analytics].[vw_EQUIPHIS4]` as the view name. Use the exact object configured in the agent's SQL action. The linked metadata identifies `[MES_Analytics].[TrainingVision_EQUIPHIS4]` as a Fabric **table**, not the view. Do not switch to that table unless it is the configured object. The 28-column contract here is the schema supplied for this task.

## 2. Decision procedure for every status request

1. Identify the user's intent: status records, a specific status, a reason/activity, an episode, a duration, or recovery. Keep equipment and date constraints separate from status classification.
2. Select the semantic dimension. Unqualified **down events** means general `AVAILABILITY = DOWN` in the knowledge snapshot. Hard down, production down and E10 down are different requests. Do not translate them into general DOWN unless the user asks for both.
3. Resolve **every** matching code in the verified snapshot. Use `STATUS1_CODE IN (...)` in SQL; display `STATUS1_NAME` for readability. Use `STATUS1_NAME` as an exact fallback only if the approved mapping establishes the name and no verified code is available. Do not require both code and name to match, or use `LIKE '%DOWN%'`.
4. Generate read-only SQL against the configured EQUIPHIS4 object. Never reference `AVAILABILITY`, `HARD_DOWN`, `ACTIVE`, `PRODUCTION_*`, `E10_*`, `Status1CodeId`, `Status2CodeId`, `NEXT_STATUS1_NAME` or permissions as SQL columns. Do not join the source tables. An explicit literal in a result, such as `'DOWN' AS KB_AVAILABILITY`, is allowed if labeled as a knowledge-derived classification, not a stored field.
5. For mapped event queries, the exact code predicate excludes NULL/blank and other unmapped values. The linked metadata shows sample comment rows with NULL STATUS1; it does not establish a universal row-type rule. Apply an additional status-row discriminator only if verified by `Equiphistory_StatusEvent.md` or the deployed view definition. Do not guess from `COMMENTS`, `COMMENTTYPE`, or `LINEORDER`.
6. Do not exclude inactive definitions from history. Do not apply an `IGNORE_RECORD` filter unless the approved rule specifies it. If a date window is requested, use the timestamp approved for that purpose; apply `>=` start and `<` end. Do not assume `DATE_TIME` and `DATE_TIME_RUN` are interchangeable.
7. Return one row per matching history record, with machine, approved timestamp, primary code/name and secondary code/name as separate columns. A count of DOWN-classified rows is not a count of distinct outages. If lookup coverage is incomplete, report that limitation rather than assigning a state to unknown codes. If no rows match, say no matching status records were found in the queried object and scope, not that no downtime occurred.

## 3. Verified general classification filters

| User intent | Knowledge rule | Predicate on the view |
| --- | --- | --- |
| Down events | `AVAILABILITY = DOWN` | `STATUS1_CODE IN ('D', 'E', '2', '4', '5', '6', '7', '8', '9', 'A', 'C', 'F', 'H', 'J', 'K', 'L', 'M', 'R', 'S', 'W', 'X', 'Y', 'Z', '0', 'AB', 'AC', 'AG', 'AR')` |
| Up events | `AVAILABILITY = UP` | `STATUS1_CODE IN ('1', '3', 'B', 'G', 'I', 'P', 'Q', 'T', 'O', 'AA', 'AD', 'AE', 'AF', 'AH', 'AI', 'AJ', 'AK', 'AL', 'AM', 'AN', 'AO', 'AQ')` |
| NOOP events | `AVAILABILITY = NOOP` | `STATUS1_CODE IN ('N', 'U', 'V', 'AP')` |
| Hard-down events | `HARD_DOWN = Y` | `STATUS1_CODE IN ('2', '4', '7', '8', '9', 'C', 'F', 'H', 'J', 'L', 'M', 'N', 'S', 'V', 'W', 'X', 'Z', '0', 'AG', 'AP', 'AR')` |
| General DOWN and hard down | Both conditions | `STATUS1_CODE IN ('2', '4', '7', '8', '9', 'C', 'F', 'H', 'J', 'L', 'M', 'S', 'W', 'X', 'Z', '0', 'AG', 'AR')` |
| General DOWN but not hard down | `AVAILABILITY = DOWN` and `HARD_DOWN = N` | `STATUS1_CODE IN ('D', 'E', '5', '6', 'A', 'K', 'R', 'Y', 'AB', 'AC')` |
| Specific status, e.g. PROD_DOWN | Exact primary status | `STATUS1_CODE = '2'` |
| DOWN events with MAINT_DELAY | General DOWN and secondary reason | General DOWN code set **and** `STATUS2_CODE = '4'` |

**Checks:** `PM` (`5`), `QUAL` (`6`), `ENG` (`7`), and `STANDBY` (`9`) qualify as general DOWN. `INSTL_DOWN` (`N`), `TRNG_DOWN` (`U`), and `STNDBY_DOWN` (`V`) do not: they are NOOP. `STNDBY` (`AN`) is UP and is not `STANDBY` (`9`). `PM_PENDING` (`AQ`) is UP and is not `PM_DOWN` (`X`). Primary code `'0'` means `SETUP_DOWN`; it is not the same field or meaning as secondary code `'0'`. Codes are strings, including digits and punctuation. Preserve exact values.

### View-only SQL example: all general DOWN records

```sql
SELECT
    v.MachineId,
    v.MACHINE,
    v.DATE_TIME,
    v.DATE_TIME_RUN,
    v.STATUS1_CODE,
    v.STATUS1_NAME,
    v.STATUS2_CODE,
    v.STATUS2_NAME
FROM [MES_Analytics].[vw_EQUIPHIS4] AS v
WHERE v.STATUS1_CODE IN (
    'D', 'E', '2', '4', '5', '6', '7', '8', '9', 'A',
    'C', 'F', 'H', 'J', 'K', 'L', 'M', 'R', 'S', 'W',
    'X', 'Y', 'Z', '0', 'AB', 'AC', 'AG', 'AR'
);
```

This is the classification core. Add a parameterized `v.MACHINE = @Machine` or `v.MachineId = @MachineId` when scoped to one machine, and parameterized date bounds on the approved timestamp when requested. Bind parameters through the SQL action's supported mechanism. Add chronological ordering only on the approved timestamp; use a tie-breaker only if approved. If the user asks for a count, use the same predicates with `COUNT_BIG(*)` and label it a count of matching status records. Never silently cap an "all" request.

## 4. Other status semantics and confidence boundaries

- **Production:** Resolve `PRODUCTION_UP` or `PRODUCTION_DOWN` to a complete, verified code set before querying. An exact label such as `PROD_DOWN` is a specific code, not necessarily every production-down status. Do not infer the full set from the label or general availability.
- **SEMI E10:** Resolve the requested `E10_UP`, `E10_DOWN`, `E10_NONSCHED`, `E10_UPENG`, `E10_UPMFG`, `E10_UPPROD`, `E10_UPSTNDBY`, `E10_DOWNSCHED` or `E10_DOWNUNSCH` flag to verified codes. The examples below are **not exhaustive**. If the agent has no complete, column-aligned mapping, do not claim a complete E10 or production result or silently substitute a different dimension. Explain what mapping is missing. Do not sum potentially overlapping detail flags without approved reconciliation rules.
- **Recorded reason:** Use `STATUS2_CODE` and `STATUS2_NAME` as recorded context. Keep DOWN rows with NULL/unmapped secondary status unless the user specifically filters for a reason. `BEGIN`, `CONT`, and `DELAY` are not proven interval boundaries. A recorded reason is not a proven root cause.
- **Workflow and permissions:** `NEXT_STATUS1_NAME`, `COLOR_CODE`, `OrderPlace` and `ALLOW_*` are source configuration, not observed transitions, permissions exercised, or duration measures.
- **Configured combinations:** The supplied `EQUIPST_LINK` extract reported 60 links across 16 primary states and 40 secondary labels. All linked secondary rows were active; inactive `PROD_QUAL` had three links. Labels such as `TSTWFR_DELAY`, `QUAL_BEGIN`, and `FACIL_DELAY` can occur under multiple primary states. The supplied EQUIPHIS4 definition joins status lookups by code without using the link table. Do not reject historical pairs because they are inactive, missing, or no longer configured. Do not claim a pair is currently configured without configuration evidence.
- **Duration, episode count and recovery:** Apply approved rules from `Equiphistory_StatusEvent.md` where available. Retrieve the relevant full status timeline, not just DOWN rows, when sequencing transitions. Do not treat every DOWN row as an outage or the next row as recovery. Confirm timestamp, ties, ignored rows, NOOP treatment, boundary events outside the requested window, open intervals, and the recovery criterion. General UP is not necessarily production recovery. If required rules are missing, provide supported event results and identify the specific gap rather than inventing a metric.
- **History and blanks:** Confirm effective dating before claiming a current snapshot reproduces past definitions. STATUS2 code `0`, blank-looking code/name, and SQL NULL are distinct until verified. Do not coalesce them into one code. Confirm whether NetVision enforces configured pairs at entry and how exceptions are recorded.

### Observed E10 examples, not exhaustive code lists

| Primary status | General availability | Observed E10 flags |
| --- | --- | --- |
| `PROD_UP` (`1`) | UP | `E10_UP`, `E10_UPPROD` |
| `MAINT_UP` (`3`) | UP | `E10_UP`, `E10_UPENG` |
| `PROD_DOWN` (`2`), `MAINT_DOWN` (`4`) | DOWN | `E10_DOWN`, `E10_DOWNUNSCH` |
| `PM` (`5`), `PM_DOWN` (`X`), `SCHED_QUAL` (`R`) | DOWN | `E10_DOWN`, `E10_DOWNSCHED` |
| `UNSCHED_QUAL` (`Y`) | DOWN | `E10_DOWN`, `E10_DOWNUNSCH` |
| `STANDBY` (`9`) | DOWN | `E10_NONSCHED` |
| `STNDBY` (`AN`) | UP | `E10_UP`, `E10_UPSTNDBY` |
| `INSTL_DOWN` (`N`) | NOOP | `E10_NONSCHED` |
| `TRNG_DOWN` (`U`), `STNDBY_DOWN` (`V`), `LT_IDLE` (`AP`) | NOOP | No supplied E10 flag |

## 5. Source lookup snapshots for reasoning only

### EQUIPST1: complete supplied general classification mapping

| STATUS1_CODE | STATUS1_NAME | AVAILABILITY | HARD_DOWN | ACTIVE |
| --- | --- | --- | --- | ---: |
| `D` | `QUALREVIEW` | `DOWN` | `N` | `0` |
| `E` | `ENG_QUAL` | `DOWN` | `N` | `0` |
| `1` | `PROD_UP` | `UP` | `N` | `1` |
| `2` | `PROD_DOWN` | `DOWN` | `Y` | `1` |
| `3` | `MAINT_UP` | `UP` | `N` | `1` |
| `4` | `MAINT_DOWN` | `DOWN` | `Y` | `1` |
| `5` | `PM` | `DOWN` | `N` | `0` |
| `6` | `QUAL` | `DOWN` | `N` | `0` |
| `7` | `ENG` | `DOWN` | `Y` | `0` |
| `8` | `FACIL` | `DOWN` | `Y` | `0` |
| `9` | `STANDBY` | `DOWN` | `Y` | `0` |
| `A` | `SUSTAINING` | `DOWN` | `N` | `0` |
| `B` | `ENG_UP` | `UP` | `N` | `1` |
| `C` | `ENG_DOWN` | `DOWN` | `Y` | `1` |
| `F` | `MAJOR_DOWN` | `DOWN` | `Y` | `1` |
| `G` | `MFG_UP` | `UP` | `N` | `1` |
| `H` | `MFG_DOWN` | `DOWN` | `Y` | `0` |
| `I` | `DEV_UP` | `UP` | `N` | `1` |
| `J` | `DEV_DOWN` | `DOWN` | `Y` | `0` |
| `P` | `MAINT_PENDING` | `UP` | `N` | `1` |
| `K` | `QUAL_REVIEW` | `DOWN` | `N` | `1` |
| `L` | `SUPPLY_DOWN` | `DOWN` | `Y` | `1` |
| `M` | `AUTOMTN_DOWN` | `DOWN` | `Y` | `1` |
| `N` | `INSTL_DOWN` | `NOOP` | `Y` | `1` |
| `Q` | `THIRD_PARTY` | `UP` | `N` | `1` |
| `R` | `SCHED_QUAL` | `DOWN` | `N` | `1` |
| `S` | `EQUIPREP_DOWN` | `DOWN` | `Y` | `1` |
| `T` | `SUST_PENDING` | `UP` | `N` | `1` |
| `U` | `TRNG_DOWN` | `NOOP` | `N` | `1` |
| `V` | `STNDBY_DOWN` | `NOOP` | `Y` | `0` |
| `W` | `SUST_DOWN` | `DOWN` | `Y` | `1` |
| `X` | `PM_DOWN` | `DOWN` | `Y` | `1` |
| `Y` | `UNSCHED_QUAL` | `DOWN` | `N` | `1` |
| `Z` | `FACIL_DOWN` | `DOWN` | `Y` | `1` |
| `O` | `REWORK` | `UP` | `N` | `1` |
| `0` | `SETUP_DOWN` | `DOWN` | `Y` | `1` |
| `AA` | `PROD_QUAL` | `UP` | `N` | `0` |
| `AB` | `DELAY_DOWN` | `DOWN` | `N` | `1` |
| `AC` | `MACHINE_QUAL` | `DOWN` | `N` | `1` |
| `AD` | `ENG_PENDING` | `UP` | `N` | `1` |
| `AE` | `PENDING` | `UP` | `N` | `1` |
| `AF` | `SCHED_PEND` | `UP` | `N` | `1` |
| `AG` | `SUBFAB_DOWN` | `DOWN` | `Y` | `1` |
| `AH` | `SUBFAB_PENDING` | `UP` | `N` | `1` |
| `AI` | `NO_OPER` | `UP` | `N` | `1` |
| `AJ` | `NO_WIP` | `UP` | `N` | `1` |
| `AK` | `NO_SUPPORT` | `UP` | `N` | `1` |
| `AL` | `NO_QUAL_RESULT` | `UP` | `N` | `1` |
| `AM` | `STNDBY_PENDING` | `UP` | `N` | `1` |
| `AN` | `STNDBY` | `UP` | `N` | `1` |
| `AO` | `SCHED_WAIT` | `UP` | `N` | `1` |
| `AP` | `LT_IDLE` | `NOOP` | `Y` | `1` |
| `AQ` | `PM_PENDING` | `UP` | `N` | `1` |
| `AR` | `FACIL_WORK` | `DOWN` | `Y` | `1` |

### EQUIPST2: complete supplied reason mapping

| STATUS2_CODE | STATUS2_NAME | Status2CodeId | ACTIVE |
| --- | --- | ---: | ---: |
| `0` | `[name not visible]` | 1 | 1 |
| `1` | `VENDOR_DELAY` | 2 | 1 |
| `2` | `VENDOR_WORK` | 3 | 1 |
| `3` | `TOOLTIME_DELAY` | 4 | 1 |
| `4` | `MAINT_DELAY` | 5 | 1 |
| `5` | `PM_BEGIN` | 6 | 1 |
| `6` | `PM_CONT` | 7 | 1 |
| `7` | `MAINT_BEGIN` | 8 | 1 |
| `8` | `MAINT_CONT` | 9 | 1 |
| `A` | `TSTWFR_DELAY` | 34 | 1 |
| `B` | `REQUAL_BADWAFER` | 35 | 1 |
| `C` | `QUAL_BEGIN` | 36 | 1 |
| `D` | `QUAL_CONT` | 37 | 1 |
| `E` | `CRIB_PART` | 38 | 1 |
| `F` | `MAINT_PART` | 39 | 1 |
| `G` | `LIQUID_GAS` | 40 | 1 |
| `H` | `ENG_BEGIN` | 41 | 1 |
| `J` | `ENG_CONT` | 42 | 1 |
| `K` | `CRIB_DELAY` | 43 | 0 |
| `L` | `ENG_DELAY` | 44 | 1 |
| `M` | `FACIL_BEGIN` | 45 | 1 |
| `N` | `FACIL_CONT` | 46 | 1 |
| `P` | `SUST_BEGIN` | 47 | 1 |
| `Q` | `SUST_CONT` | 48 | 1 |
| `R` | `BAFFLE_CHANGE` | 49 | 1 |
| `S` | `FACIL_DELAY` | 50 | 1 |
| `T` | `PM_DELAY` | 51 | 1 |
| `U` | `PM_PUSH` | 52 | 1 |
| `V` | `QUAL_DELAY` | 53 | 1 |
| `W` | `REVIEW_BEGIN` | 54 | 1 |
| `X` | `REVIEW_CONT` | 55 | 1 |
| `Y` | `REVIEW_DELAY` | 56 | 1 |
| `Z` | `SUST_DELAY` | 57 | 1 |
| `9` | `PROCYON_COAT` | 58 | 1 |
| `I` | `SETUP_DELAY` | 59 | 1 |
| `O` | `TUNING` | 60 | 1 |
| `/` | `CONTRACT_PART` | 61 | 1 |
| `\` | `E_REQ` | 62 | 1 |
| `\|` | `ENG_FG` | 63 | 1 |
| `^` | `ENG_SPC` | 64 | 1 |
| `<` | `ENG_SPEC` | 65 | 1 |
| `[code not visible]` | `ENG_QUAL` | 66 | 1 |

Bracketed markers indicate values not visible in the pasted data, not literal database strings. The pipe and backslash entries are literal single-character codes.

## 6. EQUIPHIS4 queryable column contract

All 28 columns are nullable. The `REPAIR*_NAME` columns are `int` as supplied, despite their names. Do not add any source-only column to generated SQL.

| Ordinal | Column | SQL type |
| ---: | --- | --- |
| 1 | `DATE_TIME_RUN` | `datetime2(6)` |
| 2 | `EMPID` | `varchar(8000)` |
| 3 | `MACHINE` | `varchar(8000)` |
| 4 | `MACHINE_DESCRIPTION` | `varchar(8000)` |
| 5 | `MACHINE_GROUP` | `varchar(8000)` |
| 6 | `MACHINE_TYPE` | `varchar(8000)` |
| 7 | `MACHINE_KIND` | `varchar(8000)` |
| 8 | `DATE_TIME` | `datetime2(6)` |
| 9 | `STATUS1_CODE` | `varchar(8000)` |
| 10 | `STATUS1_NAME` | `varchar(8000)` |
| 11 | `STATUS2_CODE` | `varchar(8000)` |
| 12 | `STATUS2_NAME` | `varchar(8000)` |
| 13 | `PM_CODE` | `varchar(8000)` |
| 14 | `PM_NAME` | `varchar(8000)` |
| 15 | `REPAIR1_CODE` | `int` |
| 16 | `REPAIR1_NAME` | `int` |
| 17 | `REPAIR2_CODE` | `int` |
| 18 | `REPAIR2_NAME` | `int` |
| 19 | `REPAIR3_CODE` | `int` |
| 20 | `REPAIR3_NAME` | `int` |
| 21 | `IGNORE_RECORD` | `varchar(8000)` |
| 22 | `COMMENTS` | `varchar(8000)` |
| 23 | `USERNAME` | `varchar(8000)` |
| 24 | `COMMENTTYPE` | `varchar(8000)` |
| 25 | `LINEORDER` | `int` |
| 26 | `MACHINE_PRIORITY` | `varchar(8000)` |
| 27 | `REPAIRCODE` | `varchar(8000)` |
| 28 | `MachineId` | `int` |

## 7. References and snapshot fidelity

- [EQUIPHIS4 column metadata](https://github.com/NeelmaniR-Useready/PolarDocs/blob/main/Phase2_AgentBuilding/Equiphis%20Agent/KnowledgeBases/EQUIPHIS4_metadata.md#2-column-metadata)
- [Technical alignment: status classification, examples, configured relationships and remaining decisions](https://github.com/NeelmaniR-Useready/PolarDocs/blob/main/Phase2_AgentBuilding/Equiphis%20Agent/KnowledgeBases/Technical_Alignment_Equiphis.md#51-status1-is-the-classification-authority)
- `Equiphistory_StatusEvent.md`: use the approved event rules for timing and interval interpretation; do not infer them from lookup flags.

The pasted source data is sufficient to map general availability and hard-down flags. It is not a verified column-aligned export for every production/E10 flag. Use a verified export with explicit empty fields before adding exhaustive production/E10 predicates. When the maintained lookup changes, refresh the knowledge mapping and regenerate the code predicates together.

## Appendix: supplied STATUS1 tokens for traceability only

Do not use the unaligned tokens below to derive production or E10 predicates.

Header order:```text
STATUS1_CODE STATUS1_NAME AVAILABILITY HARD_DOWN COLOR_CODE Status1CodeId OrderPlace ACTIVE NEXT_STATUS1_NAME ALLOW_LOTMVIN ALLOW_AUTOMATION PRODUCTION_UP PRODUCTION_DOWN E10_UP E10_UPENG E10_UPMFG E10_DOWN E10_DOWNSCHED E10_DOWNUNSCH E10_NONSCHED ALLOW_AUTOMATION_CMP ALLOW_DISPATCH E10_UPPROD E10_UPSTNDBY
```

```text
D QUALREVIEW DOWN N -16711681 1 12 0 0 0 0 1 1 1 0 0 0 0 0 1 0 0 0
E ENG_QUAL DOWN N -16711681 2 3 0 0 0 0 1 1 1 0 0 0 0 0 1 0 0 0
1 PROD_UP UP N -7278960 3 10 1 1 1 1 0 1 0 1 0 0 0 0 0 1 1 0
2 PROD_DOWN DOWN Y -360334 4 9 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
3 MAINT_UP UP N -4497920 5 7 1 1 1 0 1 1 1 0 0 0 0 0 0 1 0 0
4 MAINT_DOWN DOWN Y -360334 6 6 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
5 PM DOWN N -16711681 7 8 0 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
6 QUAL DOWN N -16711681 8 11 0 0 0 0 1 1 1 0 0 0 0 0 1 0 0 0
7 ENG DOWN Y -360334 9 1 0 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
8 FACIL DOWN Y -360334 10 5 0 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
9 STANDBY DOWN Y -360334 11 42 0 0 0 0 1 0 0 0 0 0 0 1 0 0 0 0
A SUSTAINING DOWN N -16711681 12 14 0 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
B ENG_UP UP N -4497920 13 4 1 1 1 0 1 1 1 0 0 0 0 0 0 1 0 0
C ENG_DOWN DOWN Y -360334 14 2 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
F MAJOR_DOWN DOWN Y -360334 15 99 1 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
G MFG_UP UP N -4497920 16 15 1 1 1 0 1 1 1 0 0 0 0 0 0 1 0 0
H MFG_DOWN DOWN Y -360334 17 16 0 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
I DEV_UP UP N -4497920 18 17 1 1 1 0 1 1 1 0 0 0 0 0 0 1 0 0
J DEV_DOWN DOWN Y -360334 19 18 0 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
P MAINT_PENDING UP N -4497920 20 16 1 MAINT_DOWN 0 1 1 0 1 0 1 0 0 0 0 0 0 1 0
K QUAL_REVIEW DOWN N -16711681 29 21 1 0 1 0 1 0 0 0 1 0 1 0 1 0 0 0
L SUPPLY_DOWN DOWN Y -360334 30 21 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
M AUTOMTN_DOWN DOWN Y -16711681 31 30 1 0 1 0 1 0 0 0 1 0 1 0 0 0 0 0
N INSTL_DOWN NOOP Y -32513 32 41 1 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0
Q THIRD_PARTY UP N -4497920 33 22 1 0 1 0 1 1 0 1 0 0 0 0 0 1 1 0
R SCHED_QUAL DOWN N -16711681 34 18 1 0 1 0 1 0 0 0 1 1 0 0 1 1 0 0
S EQUIPREP_DOWN DOWN Y -360334 35 23 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
T SUST_PENDING UP N -4497920 36 23 1 SUST_DOWN 0 1 1 0 1 0 1 0 0 0 0 0 1 1 0
U TRNG_DOWN NOOP N -32513 37 43 1 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0
V STNDBY_DOWN NOOP Y -32513 38 42 0 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0
W SUST_DOWN DOWN Y -16711681 39 21 1 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
X PM_DOWN DOWN Y -360334 40 21 1 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
Y UNSCHED_QUAL DOWN N -16711681 41 21 1 0 1 0 1 0 0 0 1 0 1 0 1 1 0 0
Z FACIL_DOWN DOWN Y -360334 42 21 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
O REWORK UP N -4497920 43 24 1 1 1 0 1 1 0 1 0 0 0 0 0 1 1 0
0 SETUP_DOWN DOWN Y -16711681 44 31 1 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
AA PROD_QUAL UP N -4497920 45 55 0 0 1 0 1 1 0 1 0 0 0 0 0 0 0 0
AB DELAY_DOWN DOWN N -16711681 46 21 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
AC MACHINE_QUAL DOWN N -16711681 47 21 1 UNSCHED_QUAL 0 1 0 1 0 0 0 1 0 1 0 1 0 0 0
AD ENG_PENDING UP N -4497920 48 2 1 ENG_DOWN 0 1 1 0 1 0 1 0 0 0 0 0 1 1 0
AE PENDING UP N -4497920 49 55 1 0 1 1 0 1 0 1 0 0 0 0 0 1 1 0
AF SCHED_PEND UP N -4497920 51 18 1 SCHED_QUAL 0 1 1 0 1 0 1 0 0 0 0 0 1 1 0
AG SUBFAB_DOWN DOWN Y -65536 52 21 1 0 0 0 1 0 0 0 1 0 1 0 0 0 0 0
AH SUBFAB_PENDING UP N -4497920 53 22 1 SUBFAB_DOWN 0 1 1 0 1 0 1 0 0 0 0 0 0 1 0
AI NO_OPER UP N -16711936 54 54 1 0 0 1 0 1 0 1 0 0 0 0 0 0 0 1
AJ NO_WIP UP N -16711936 55 55 1 0 0 1 0 1 0 1 0 0 0 0 0 0 0 1
AK NO_SUPPORT UP N -16711936 56 56 1 0 0 1 0 1 0 1 0 0 0 0 0 0 0 1
AL NO_QUAL_RESULT UP N -16711936 57 57 1 0 0 1 0 1 0 1 0 0 0 0 0 0 0 1
AM STNDBY_PENDING UP N -8323328 58 58 1 STNDBY 0 0 1 0 1 0 1 0 0 0 0 0 0 1 0
AN STNDBY UP N -16711936 59 59 1 0 0 1 0 1 0 1 0 0 0 0 0 0 0 1
AO SCHED_WAIT UP N -4144960 60 60 1 0 0 1 0 1 0 1 0 0 0 0 0 0 0 1
AP LT_IDLE NOOP Y -32513 61 42 1 0 0 0 0 0 0 0 0 0 0 1 0 0 0 0
AQ PM_PENDING UP N -4497920 62 16 1 PM_DOWN 0 1 1 0 1 0 1 0 0 0 0 0 0 1 0
AR FACIL_WORK DOWN Y -360334 64 21 1 0 0 0 1 0 0 0 1 1 0 0 0 0 0 0
```
