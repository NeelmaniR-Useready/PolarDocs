# Production-to-Fabric Data Validation Findings Report
**Source:** `Polar_Lakehouse_POC.VisionProd` (source objects in `TrainingVision`)  
**Target:** Fabric `MES.{table}` objects  
**Evidence:** User-supplied validation transcript (`Pasted text.txt`)  
**Prepared:** 21 December 2026

## 1. Executive summary
The validation covers 10 Fabric MES objects and their stated VisionProd/TrainingVision source objects. The six small reference/dimension tables (Route Class, Route Status, Lineage, Technology Family, Technology, and Route Codes) show matching row counts in the detailed results. `DimProcessTechnology` has matching row counts but a substantial column-count/shape difference (32 target columns versus 10 source columns in the reported outputs). `DimRouteDescription`, `FactLotStatus`, and `DimLot` have measurable row-count or distinct-count differences and require reconciliation before being treated as validated.

**Overall conclusion:** results support partial validation, not a blanket pass. Count checks and distinct-count checks are profiling evidence; they do not prove row-by-row equality, correct joins, referential integrity, or semantic equivalence.

## 2. Dataset orientation and scope
- Target: Fabric objects named `MES.{table}`.
- Source: `VisionProd` objects in the `Polar_Lakehouse_POC` lakehouse; source SQL reconstruction is executed against `TrainingVision` tables on ADZE where shown.
- Validation evidence includes table row counts, per-column distinct counts, and source-side reconstructions using joins for composite target objects.
- No common extraction timestamp, snapshot identifier, or transaction-consistent cutoff is stated in the supplied evidence.

## 3. Table-level reconciliation
| Target object | Source object(s) | Target rows | Source rows (detailed result) | Difference (source − target) | Assessment |
|---|---|---:|---:|---:|---|
| `MES.DimRouteClass` | `VisionProd.dbo.RTECLASSCODES` | 4 | 4 | +0 | Match |
| `MES.DimRouteStatusCodes` | `VisionProd.dbo.RTESTATUSCODES` | 8 | 8 | +0 | Match |
| `MES.DimLineageCodes` | `VisionProd.dboPrc.LineageCodes` | 21 | 21 | +0 | Match |
| `MES.DimTechnologyFamilyCodes` | `VisionProd.dboPrc.TechnologyFamilyCodes` | 52 | 52 | +0 | Match with field-level difference |
| `MES.DimTechnologyCodes` | `VisionProd.dboPrc.TechnologyCodes` | 103 | 103 | +0 | Match with field-level difference |
| `MES.DimProcessTechnology` | `VisionProd.dboPrc.ProcessCodes` | 167 | 167 | +0 | Structural mismatch |
| `MES.DimRouteCodes` | `VisionProd.dboPrc.RouteCodes (+ RouteFamilyCodes join)` | 2,225 | 2,225 | +0 | Row-count match |
| `MES.DimRouteDescription` | `VisionProd.dbo.RTEINFO` | 2,706 | 2,703 | -3 | Mismatch |
| `MES.FactLotStatus` | `VisionProd.dbo.LOTSTATIC + LOTSTATUS` | 3,153,640 | 3,158,282 | +4,642 | Mismatch / reconciliation required |
| `MES.DimLot` | `VisionProd.dbo.LOTSTATIC (+ reference lookups in reconstruction)` | 3,156,567 | 3,158,282 | +1,715 | Mismatch / reconciliation required |

### Important inventory-versus-detail inconsistency
The opening inventory in the supplied file reports `DimLot` = 3,152,942 target / 3,154,607 source and `FactLotStatus` = 3,150,022 target / 3,154,607 source. Later detailed queries report different target counts and reconstructed source counts (shown above). The report preserves the detailed query results separately and flags the discrepancy. These values must be re-run against a common snapshot before sign-off.

## 4. Column-level comparison
The following mappings are based on target output aliases and the source-side field names/expressions shown in the validation scripts. Distinct counts are shown as `target / source`. Matching counts are supportive evidence only; differences are investigation leads. A blank mapping is not inferred where the supplied script does not establish a direct mapping.

### MES.DimRouteClass
**Source:** `VisionProd.dbo.RTECLASSCODES`  
**Finding:** 4 source rows and 4 target rows. Four columns on each side; distinct counts align by apparent business meaning.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Route_Class_Code_ID` | `RteClassCodeId` | 4 | 4 | +0 |
| `Class_Code_Name` | `CLASSCODE` | 4 | 4 | +0 |
| `Is_Active` | `ACTIVE` | 1 | 1 | +0 |
| `Classcode_Description` | `CLASSCODE_DESC` | 4 | 4 | +0 |

### MES.DimRouteStatusCodes
**Source:** `VisionProd.dbo.RTESTATUSCODES`  
**Finding:** 8 rows on both sides. Five columns on both sides; distinct counts align by apparent business meaning.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Route_Status_ID` | `RteStatusId` | 8 | 8 | +0 |
| `Route_Status` | `RTESTATUS` | 8 | 8 | +0 |
| `Is_Active` | `ACTIVE` | 1 | 1 | +0 |
| `Route_Status_Description` | `RTESTATUS_DESC` | 8 | 8 | +0 |
| `Default_Owner_Code` | `DEFAULT_OWNERCODE` | 8 | 8 | +0 |

### MES.DimLineageCodes
**Source:** `VisionProd.dboPrc.LineageCodes`  
**Finding:** 21 rows on both sides. Five columns; distinct counts align by apparent business meaning.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Lineage_ID` | `LineageId` | 21 | 21 | +0 |
| `Lineage` | `LINEAGE` | 21 | 21 | +0 |
| `Is_Active` | `ACTIVE` | 1 | 1 | +0 |
| `Base_Technology_IP` | `BaseTechIP` | 17 | 17 | +0 |
| `Applications` | `Applications` | 9 | 9 | +0 |

### MES.DimTechnologyFamilyCodes
**Source:** `VisionProd.dboPrc.TechnologyFamilyCodes`  
**Finding:** 52 rows on both sides. Most comparable distinct counts align; Active is 2 in target and source; Lineage_Id is 20 in target and source. Column naming differs.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Technology_Family_Id` | `TechnologyFamilyId` | 52 | 52 | +0 |
| `Technology_Family` | `TECHNOLOGYFAMILY` | 52 | 52 | +0 |
| `Active` | `ACTIVE` | 2 | 2 | +0 |
| `Lineage_Id` | `LineageId` | 20 | 20 | +0 |
| `BEOL_Node` | `BEOLnode` | 14 | 14 | +0 |
| `FEOL_Node` | `FEOLnode` | 12 | 12 | +0 |

### MES.DimTechnologyCodes
**Source:** `VisionProd.dboPrc.TechnologyCodes`  
**Finding:** 103 rows on both sides and 18 columns on both sides. All displayed comparable distinct counts match, including technology family id 51.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Technology_Id` | `TechnologyId` | 103 | 103 | +0 |
| `Technology` | `TECHNOLOGY` | 103 | 103 | +0 |
| `Active` | `ACTIVE` | 2 | 2 | +0 |
| `Technology_Family_Id` | `TechnologyFamilyId` | 51 | 51 | +0 |
| `Epi_Res` | `EpiRes` | 20 | 20 | +0 |
| `Surface_Iso` | `SurfaceIso` | 7 | 7 | +0 |
| `Tub_Iso` | `TubIso` | 9 | 9 | +0 |
| `Substrate_Iso` | `SubstrateIso` | 7 | 7 | +0 |
| `Gox_Thick_Logic` | `GoxThickLogic` | 23 | 23 | +0 |
| `Zone1_End_Mask_Lvl` | `ZONE1_END_MASK_LVL` | 10 | 10 | +0 |
| `Zone2A_End_Mask_Lvl` | `ZONE2A_END_MASK_LVL` | 7 | 7 | +0 |
| `Zone2B_End_Mask_Lvl` | `ZONE2B_END_MASK_LVL` | 13 | 13 | +0 |
| `Zone2C_End_Mask_Lvl` | `ZONE2C_END_MASK_LVL` | 4 | 4 | +0 |
| `Zone3A_Start_Mask_Lvl` | `ZONE3A_START_MASK_LVL` | 9 | 9 | +0 |
| `Zone3B_Start_Mask_Lvl` | `ZONE3B_START_MASK_LVL` | 4 | 4 | +0 |
| `Zone3C_Start_Mask_Lvl` | `ZONE3C_START_MASK_LVL` | 4 | 4 | +0 |
| `Zone3D_Start_Mask_Lvl` | `ZONE3D_START_MASK_LVL` | 19 | 19 | +0 |
| `Dispatch_Pipe` | `DispatchPipe` | 6 | 6 | +0 |

### MES.DimProcessTechnology
**Source:** `VisionProd.dboPrc.ProcessCodes`  
**Finding:** 167 rows on both sides, but target reports 32 columns while source reports 10. Target has many zero-distinct columns; source result does not expose corresponding fields. This needs schema/mapping investigation, not a pass.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Process_ID` | `ProcessId` | 167 | 167 | +0 |
| `Process_Name` | `PROCESS` | 167 | 167 | +0 |
| `Is_Process_Active` | `ACTIVE` | 2 | 2 | +0 |
| `Technology_ID` | `TechnologyId` | 98 | 98 | +0 |
| `Enforce_Machine_OCAP` | `EnforceMachineOCAP` | 2 | 2 | +0 |
| `Ignore_EDC_Min_Lot_Run_Limit` | `IgnoreEdcMinimumLotRunLimit` | 2 | 2 | +0 |
| `Metal_Layer_Count` | `MetalLayerCount` | 8 | 8 | +0 |
| `Top_Metal_Layer` | `TopMetal` | 7 | 7 | +0 |
| `Param_1_Flag` | `Param1Flag` | 2 | 2 | +0 |
| `Enforce_Restricted_Aligner` | `EnforceRestrictedAligner` | 2 | 2 | +0 |

**Additional schema observation:** target distinct-count output lists 32 columns, including multiple columns with zero distinct values; source output lists 10 columns. The source result has 167 rows. Confirm whether the target includes additional derived/enriched fields, whether source projection is incomplete, or whether the intended source mapping is different.

### MES.DimRouteCodes
**Source:** `VisionProd.dboPrc.RouteCodes (+ RouteFamilyCodes join)`  
**Finding:** The source validation reconstructs the target shape using a LEFT JOIN to RouteFamilyCodes and reports 2,225 rows. The target/source distinct counts shown for the 13 output fields agree in the separately repeated ADZE validation.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Route_Code_ID` | `RouteCodeId` | 2,225 | 2,225 | +0 |
| `Route_Family_ID` | `RouteFamilyId` | 259 | 259 | +0 |
| `Route_ID` | `RouteId` | 2,225 | 2,225 | +0 |
| `Obsolete_ROUTE` | `Obsolete_ROUTE` | 2,150 | 2,150 | +0 |
| `Dispatch_Pipe` | `DispatchPipe` | 38 | 38 | +0 |
| `Customer_ID` | `CustomerId` | 16 | 16 | +0 |
| `Route_Family` | `ROUTEFAMILY` | 259 | 259 | +0 |
| `Active` | `ACTIVE` | 2 | 2 | +0 |
| `Process_ID` | `ProcessId` | 148 | 148 | +0 |
| `EEPROM` | `EEPROM` | 2 | 2 | +0 |
| `HCV` | `HCV` | 2 | 2 | +0 |
| `nLink` | `nLink` | 2 | 2 | +0 |
| `MIM` | `MIM` | 2 | 2 | +0 |

### MES.DimRouteDescription
**Source:** `VisionProd.dbo.RTEINFO`  
**Finding:** Target count is 2,706; source Spark count is 2,703 (3 fewer). Target lists 38 columns and source lists 38 columns, but some distinct counts differ and Route/RouteId distinct values differ (2,706 vs 2,703).

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Route` | `ROUTE` | 2,706 | 2,703 | -3 |
| `Route_ID` | `RouteId` | 2,706 | 2,703 | -3 |
| `Route_Description` | `ROUTEDESC` | 1,910 | 1,914 | +4 |
| `Date_Changed` | `DATE_CHANGED` | 2,653 | 2,650 | -3 |
| `Route_Group_2` | `RTEGRP2` | 24 | 25 | +1 |
| `Route_Revision` | `RouteRevision` | 2 | 0 | -2 |
| `Aligner_Type` | `ALIGNERTYPE` | 5 | 6 | +1 |
| `Alignments_Count` | `ALIGNSCOUNT` | 37 | 37 | +0 |
| `Material_Type` | `MATERIAL` | 83 | 86 | +3 |
| `Control_Plan_Number` | `CONTROLPLANNUMBER` | 958 | 957 | -1 |
| `Marketing_Name` | `MARKETINGNAME` | 439 | 440 | +1 |
| `Rollup_Cost` | `ROLLUP_COST` | 1,687 | 1,682 | -5 |
| `Rollup_Hours` | `ROLLUP_HOURS` | 2,544 | 2,539 | -5 |
| `Rollup_Software` | `ROLLUP_SOFT` | 2,542 | 2,537 | -5 |
| `Rollup_Structure` | `ROLLUP_STRUCTURE` | 2,520 | 2,515 | -5 |
| `Rollup_Yield` | `ROLLUP_YIELD` | 2,541 | 2,536 | -5 |
| `Route_Description_Suffix` | `ROUTEDESCSUFFIX` | 983 | 986 | +3 |
| `Route_Status` | `RTESTATUS` | 9 | 10 | +1 |

**Additional schema observation:** the target result lists 38 columns. The source result lists 38 columns and a total row count of 2,703. Differences include route identifiers, route description, date changed, route group, revision, material, rollup metrics, and route status. `RouteRevision` is reported as 0 distinct on source while target `Route_Revision` is 2; confirm null handling and source field mapping.

### MES.FactLotStatus
**Source:** `VisionProd.dbo.LOTSTATIC + LOTSTATUS`  
**Finding:** Detailed target count query reports 3,153,640, while the reconstructed source LEFT JOIN reports 3,158,282 (4,642 more). The initial inventory summary separately lists 3,150,022 for target and 3,154,607 for source; these are conflicting snapshots and must not be merged as one result.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Lot_ID` | `LOT` | 3,153,640 | 3,158,282 | +4,642 |
| `Lot_Static_ID` | `LotStaticId` | 3,153,640 | 3,158,282 | +4,642 |
| `Due_Date` | `DUEDATE` | 1,902,855 | 1,907,383 | +4,528 |
| `Actual_Program_Name` | `ACTUAL_PROGRAMNAME` | 414 | 340 | -74 |
| `Critical_Sequence_Count` | `CRITICALSEQCNT` | 8 | 9 | +1 |
| `Critical_Sequence_Due` | `CRITICALSEQDUE` | 3,087 | 1,125 | -1,962 |
| `Critical_Sequence_Name` | `CRITICALSEQNAME` | 23 | 17 | -6 |
| `Critical_Sequence_Start` | `CRITICALSEQSTART` | 3,099 | 1,126 | -1,973 |
| `Current_Disposition_Area` | `CUR_DISP_AREA` | 123 | 118 | -5 |
| `Current_Machine_ID` | `CUR_MACHINE` | 112 | 102 | -10 |
| `Current_Recipe_ID` | `CUR_RECIPE_ID` | 501 | 294 | -207 |
| `Current_Route_Id` | `CurrentRouteId` | 602 | 516 | -86 |
| `Current_Shot` | `CUR_SHOT` | 949 | 551 | -398 |
| `End_Process_Time` | `END_PROCESS_TIME` | 610 | 383 | -227 |
| `Fab_Priority` | `FABPRIO` | 114 | 98 | -16 |
| `Hold_Code` | `HOLDCODE` | 50 | 47 | -3 |
| `Last_Modified` | `LAST_MODIFIED` | 10,942 | 7,520 | -3,422 |
| `MoveIn_Employee_ID` | `MOVEIN_EMPID` | 232 | 176 | -56 |
| `Operation_Code` | `OPER` | 718 | 689 | -29 |
| `Operation_Description` | `OPERDESC` | 260 | 238 | -22 |
| `Project_Output_Code` | `PROJOUT` | 3,697 | 2,187 | -1,510 |
| `Project_Output_XF` | `PROJOUTXF` | 2,486 | 1,910 | -576 |
| `Rack_Shelf_ID` | `RackShelfID` | 1,505 | 1,339 | -166 |
| `Recipe_Key_ID` | `RecipeKeyId` | 904 | 647 | -257 |
| `Run_Card_ID` | `RUNCARD` | 983 | 871 | -112 |
| `Start_Disp_Time` | `START_DISP_TIME` | 2,816 | 1,872 | -944 |
| `Start_Hold_Time` | `START_HOLD_TIME` | 7,268 | 4,329 | -2,939 |
| `Start_Process_Time` | `START_PROCESS_TIME` | 1,049 | 625 | -424 |
| `Start_Queue_Time` | `START_QUEUE_TIME` | 10,363 | 7,009 | -3,354 |
| `Target_Machine` | `TARGET_MACHINE` | 255 | 184 | -71 |
| `Target_Operation` | `TARGET_OPERATION` | 71 | 62 | -9 |
| `Target_Recipe_Key_Id` | `TargetRecipeKeyId` | 344 | 218 | -126 |

**Interpretation caution:** source-side reconstructed row totals are larger than target detailed counts. Both reconstructions use LEFT JOINs. A one-to-many lookup relationship can multiply rows; a join can also introduce nulls or alter distinct counts. Check join cardinality, key uniqueness, unmatched keys, duplicate keys, filters, and refresh timing before attributing the difference to missing/extra target records.

### MES.DimLot
**Source:** `VisionProd.dbo.LOTSTATIC (+ reference lookups in reconstruction)`  
**Finding:** Detailed target count is 3,156,567; reconstructed source query returns 3,158,282 (1,715 more). The initial inventory summary lists target 3,152,942 and source LOTSTATIC 3,154,607, conflicting with the detailed counts. Source reconstruction includes multiple LEFT JOIN lookups.

| Target column | Source column/expression | Distinct target | Distinct source | Difference |
|---|---|---:|---:|---:|
| `Lot_ID` | `LOT` | 3,156,567 | 3,158,282 | +1,715 |
| `Lot_Static_ID` | `LotStaticId` | 3,156,567 | 3,158,282 | +1,715 |
| `Completion_Date` | `DATE_COMPLETED` | 2,389,506 | 2,394,809 | +5,303 |
| `Custom_Lot` | `CUSTLOT` | 118,243 | 118,250 | +7 |
| `Customer_Code` | `CUSTOMER` | 60 | 60 | +0 |
| `Customer_ID` | `CustomerId` | 59 | 59 | +0 |
| `Customer_Notify_Number` | `CUSTOMERNOTIFYNO` | 2,336 | 2,338 | +2 |
| `Customer_Waiver_Number` | `CUSTOMERWAIVERNO` | 1,796 | 1,797 | +1 |
| `Die_Code` | `DIE_CODE` | 5,641 | 5,641 | +0 |
| `ERP_Flag_FG_Transfer` | `ERPFLAG_FGTRANSFER` | 4 | 3 | -1 |
| `Fab_Area_ID` | `FabAreaId` | 121 | 118 | -3 |
| `Hold_Code` | `HOLDCODE` | 48 | 46 | -2 |
| `Hold_Description` | `HOLDDESC` | 48 | 46 | -2 |
| `Hot_Flag_ID` | `HotFlagId` | 5 | 5 | +0 |
| `Kit_Date` | `DATE_KITTED` | 2,059,233 | 2,060,909 | +1,676 |
| `Move_Status` | `MOVESTATUS` | 8 | 8 | +0 |
| `Original_Due_Date` | `DUEDATE_ORIG` | 1,944,221 | 1,945,877 | +1,656 |
| `Original_OwnerCode` | `OWNERCODE_ORIG` | 48 | 48 | +0 |
| `Parent_Area_Code` | `PARENT_AREA` | 46 | 47 | +1 |
| `Part_Number` | `PART` | 5,713 | 5,713 | +0 |
| `Part_Revision` | `PRTREVISION` | 32 | 31 | -1 |
| `Project_Number` | `PROJNO` | 178 | 177 | -1 |
| `Requested_Engineer` | `REQ_ENGINEER` | 3,522 | 2,587 | -935 |
| `Sales_Order` | `SALESORDER` | 103,092 | 103,094 | +2 |
| `Start_Date` | `DATE_STARTED` | 2,029,049 | 2,031,144 | +2,095 |
| `Target_Part_Number` | `TARGET_PRT` | 5,314 | 5,314 | +0 |
| `Wafer_Scribe_ID` | `WAFERSCRIBE` | 3,107,665 | 3,109,361 | +1,696 |
| `Work_Request` | `WORKREQUEST` | 17,555 | 17,484 | -71 |

**Interpretation caution:** source-side reconstructed row totals are larger than target detailed counts. Both reconstructions use LEFT JOINs. A one-to-many lookup relationship can multiply rows; a join can also introduce nulls or alter distinct counts. Check join cardinality, key uniqueness, unmatched keys, duplicate keys, filters, and refresh timing before attributing the difference to missing/extra target records.

## 5. Validation methods used
1. **Table row-count validation:** `SELECT COUNT(*)` on target tables; source Spark `df.count()` or SQL reconstructed `COUNT_BIG(*)` where present.
2. **Column-wise distinct-count profiling:** target SQL dynamically builds `COUNT_BIG(DISTINCT [column])` expressions from `sys.columns`, then UNPIVOTs the results. Source PySpark builds `countDistinct` expressions for every dataframe column and collects the result.
3. **Source reconstruction:** composite targets are recreated with explicit SELECT aliases and LEFT JOINs, then profiled using the same distinct-count approach.
4. **Column mapping review:** compare target aliases to source field names/expressions and assess distinct-count parity.
5. **Repeat verification:** `DimRouteCodes` source reconstruction was additionally verified on the ADZE SQL Server; the transcript reports the same 2,225 rows and per-column distinct counts.

## 6. Business interpretation and risks
- **Reference/master data reliability:** matching row and distinct counts for the small code tables is encouraging for route classifications, route statuses, lineage, technology family, technology, and route code lookups. Exact value-level comparison is still required for full assurance.
- **Route catalogue consistency:** `DimRouteDescription` differs by three rows, and several descriptive, revision, status, and rollup attributes have distinct-count differences. This can affect route identification, reporting labels, process routing analysis, and downstream joins.
- **Lot operational coverage:** `DimLot` and `FactLotStatus` are high-volume operational datasets. Their row-count differences and field-level distinct-count differences may affect WIP visibility, lot status reporting, dispatch, due-date prioritization, route tracking, and operational metrics.
- **Technology/process model completeness:** `DimProcessTechnology` has a reported target/source column-shape mismatch. Downstream process/technology classification may be incomplete or differently modeled until the mapping is confirmed.
- **Refresh/snapshot comparability:** the conflicting counts within the same transcript mean that business users cannot yet distinguish transformation defects from refresh timing or different query snapshots.

## 7. Root-cause hypotheses to test (not confirmed findings)
1. Different refresh times or non-transaction-consistent extracts.
2. One-to-many joins in source reconstruction, particularly reference-code joins, multiplying source rows.
3. Null/blank handling or datatype conversion affecting distinct counts.
4. Filters, active/inactive record treatment, or business-rule logic differing between source and target.
5. Incomplete or incorrect source-to-target mapping, especially for `DimProcessTechnology` and `DimRouteDescription`.
6. Data changes occurring between source and target query execution.

## 8. Recommended next validation steps
1. Re-run source and target row counts in a controlled, documented common snapshot/window; capture execution timestamps and refresh watermark.
2. Compare key-level sets in both directions (`source EXCEPT target` and `target EXCEPT source`) after applying the exact target transformation logic.
3. For each table, validate primary/business key uniqueness and duplicate counts.
4. For joined objects, measure row counts before and after every join; report matched, unmatched, and multiply matched keys per lookup.
5. Compare null counts, blank counts, min/max for dates/numerics, and value frequencies for critical business fields.
6. For every mapped column, compare normalized values and produce mismatch counts plus representative examples; distinct-count parity alone is insufficient.
7. Confirm the intended 32-to-10 column relationship for `DimProcessTechnology` and the `RouteRevision` source mapping for `DimRouteDescription`.
8. Resolve the opening inventory versus detailed query discrepancies for `DimLot` and `FactLotStatus` before publishing a pass/fail status.

## 9. Final conclusion
The validation has established a useful baseline and shows strong count-level alignment across several reference tables. However, the evidence also identifies material exceptions in the route description, process technology, lot, and lot-status datasets. The large operational tables require key-level reconciliation and join-cardinality checks; the current counts do not establish whether the differences are caused by transformation logic, lookup fan-out, snapshot timing, or data loss. The appropriate business status is **Partially validated — remediation and deeper reconciliation required**.

## 10. Evidence limitations
- The supplied file does not contain a consistent run timestamp or common snapshot identifier.
- Some opening inventory counts conflict with later detailed query outputs.
- The transcript does not show full row-level anti-join results, duplicate-key reports, null profiling, or a full value-by-value comparison.
- The column mappings above reflect the SQL aliases and source expressions supplied; they are not an independent semantic approval of the business definitions.
- The original validation transcript, including scripts and result outputs, is included verbatim as an appendix in the Word report.
