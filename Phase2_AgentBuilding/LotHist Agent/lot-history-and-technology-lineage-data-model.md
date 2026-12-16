# Lot History and Technology Lineage Data Model

**Validated working reference | December 10, 2026**\
*Internal technical working reference | Evidence from Polar Fabric QA SQL results supplied by Chet Borg*\
*POLAR SEMICONDUCTOR | FABRIC QA DATA MODEL*

---

## 1. Purpose and scope

Document the source-grounded relationships connecting MES lot records, route dimensions, technology hierarchy, and historical route events. The model separates primary manufacturing classification, current execution route, and historical route activity. It does not claim event-time technology classification without a validated route-state reconstruction.

---

## 2. Logical hierarchy and physical joins

| Relationship | From | To |
| :--- | :--- | :--- |
| **Lot history** | `MES.vw_LotHistory.LOT` | `MES.DimLot.Lot_ID` |
| **Lot status** | `MES.DimLot.Lot_Static_ID` | `MES.FactLotStatus.Lot_Static_ID` |
| **Primary route** | `MES.FactLotStatus.Route_Id` | `MES.DimRouteCodes.Route_ID` |
| **Route description** | `MES.DimRouteCodes.Route_ID` | `MES.DimRouteDescription.Route_ID` |
| **Route family / process** | `MES.DimRouteCodes.Process_ID` | `MES.DimProcessTechnology.Process_ID` |
| **Technology** | `MES.DimProcessTechnology.Technology_ID` | `MES.DimTechnologyCodes.Technology_Id` |
| **Technology family** | `MES.DimTechnologyCodes.Technology_Family_Id` | `MES.DimTechnologyFamilyCodes.Technology_Family_Id` |
| **Lineage** | `MES.DimTechnologyFamilyCodes.Lineage_Id` | `MES.DimLineageCodes.Lineage_ID` |
| **Route class** | `MES.DimRouteDescription.Class_Code` | `MES.DimRouteClass.Class_Code_Name` |
| **Route status** | `MES.DimRouteDescription.Route_Status` | `MES.DimRouteStatusCodes.Route_Status` |

> **Business hierarchy:** `Lineage > Technology Family > Technology > Process > Route Family > Route`. Route Family is represented by `Route_Family_ID` and `Route_Family` in `MES.DimRouteCodes`, not by a separate verified table.

### 2.1 Relationship diagram

The diagram distinguishes key-based joins from parsed historical route text and shows the route-to-technology lineage path, classification branches, and historical coverage boundary.

```mermaid
flowchart TD
    %% Top Row: Lot & History
    LH["<b>MES.vw_LotHistory</b><br/>LOT<br/>DATE_TIME, HISTORDER<br/>HISTCODE, HIST_REC, LotHistId"]
    DL["<b>MES.DimLot</b><br/><b>Lot_ID</b><br/><b>Lot_Static_ID</b>"]
    FLS["<b>MES.FactLotStatus</b><br/><b>Lot_Static_ID</b><br/>Route_Id (primary)<br/>Current_Route_Id"]

    LH -->|"LOT = Lot_ID"| DL
    DL -->|"Lot_Static_ID"| FLS

    %% Middle Row: Route Dimensions
    DRC["<b>MES.DimRouteCodes</b><br/><b>Route_ID</b><br/>Process_ID<br/>Route_Family_ID, Route_Family"]
    DRD["<b>MES.DimRouteDescription</b><br/><b>Route_ID</b><br/><b>Route (name)</b><br/>Class_Code, Route_Status"]

    FLS -->|"Route_Id = Route_ID"| DRC
    FLS -->|"Current_Route_Id = Route_ID"| DRD
    LH -.->|"HIST_REC 'ROUTE:<name>'<br/>parse to Route"| DRD
    DRC -->|"Route_ID<br/>(Route Family is an attribute of DimRouteCodes;<br/>no separate verified route-family table)"| DRD

    %% Classification Branches
    DRCL["<b>MES.DimRouteClass</b><br/><b>Class_Code_Name</b>"]
    DRSC["<b>MES.DimRouteStatusCodes</b><br/><b>Route_Status</b>"]

    DRD -->|"Class_Code"| DRCL
    DRD -->|"Route_Status"| DRSC

    %% Technology Lineage Hierarchy
    DPT["<b>MES.DimProcessTechnology</b><br/><b>Process_ID</b><br/>Technology_ID"]
    DTC["<b>MES.DimTechnologyCodes</b><br/><b>Technology_Id</b><br/>Technology_Family_Id"]
    DTFC["<b>MES.DimTechnologyFamilyCodes</b><br/><b>Technology_Family_Id</b><br/>Lineage_Id"]
    DLC["<b>MES.DimLineageCodes</b><br/><b>Lineage_ID -> Lineage</b>"]

    DRC -->|"Process_ID"| DPT
    DPT -->|"Technology_ID"| DTC
    DTC -->|"Technology_Family_Id"| DTFC
    DTFC -->|"Lineage_Id"| DLC
```

*Figure 1. Core relationship paths. Solid arrows denote key-based joins; the dashed orange/dotted arrow denotes parsed historical route text. Route Family remains an attribute of `MES.DimRouteCodes`.*

> **Coverage rule:** When a route has no `DimRouteCodes` mapping, return **Technology Lineage unavailable**; do not infer a technology from the route name.

---

## 3. Validated examples

* **Hierarchy example:** `Route Q1N1-01A (2817) > Q1N1 (399) > Q1N (262) > SuperQ G1 MOS3 (202) > Q1 (140) > iDEAL SuperQ (112)`.
* **Lot 5019A001A (`Lot_Static_ID` 2768768):** Primary route `Q1T1-01A` (`2704`), current route `RWKFE1` (`408`), technology `SuperQ1 MOS650V`, family `Q1`, lineage `iDEAL SuperQ`. Lot history join returned matching lineage on sampled events.
* **Additional lot samples:**
  * `5502A1L6 > D6-04BZ > Allegro LV analog`
  * `6514A4A5A > SGZ2-01FZ > Sanken Group`
* *Note:* These validate sample joins, not warehouse-wide cardinality.

---

## 4. Route classification: authoritative definitions

| Class | Meaning | Reference |
| :--- | :--- | :--- |
| **A** | Production | `MES.DimRouteClass` |
| **B** | Pre-Launch | `MES.DimRouteClass` |
| **C** | Prototype | `MES.DimRouteClass` |
| **T** | Temporary/STO | `MES.DimRouteClass` |

| Status | Meaning |
| :--- | :--- |
| **DV** | Development |
| **MF** | Manufacturing |
| **MP** | Monitored Production |
| **PP** | Partially Process Wf |
| **PR** | Production |
| **RW** | Raw Material |
| **TR** | Transfer |
| **TW** | Test Wafers |

> **Classification Rules:** Class and status are independent. `TW` identifies Test Wafers even when class varies. `MP` does not mean rework, and `RW` means Raw Material. Preserve `NULL` values as unclassified. Do not infer class, status, or rework purpose from route prefixes.

---

## 5. Current lot classification SQL

```sql
SELECT D.Lot_ID, D.Lot_Static_ID, F.Route_Id AS Primary_Route_ID, RD.Route AS Primary_Route,
       F.Current_Route_Id, CR.Route AS Current_Route,
       RC.Route_Family_ID, RC.Route_Family, PT.Process_Name,
       TC.Technology, TF.Technology_Family, LC.Lineage,
       RD.Class_Code, CLS.Classcode_Description, RD.Route_Status,
       ST.Route_Status_Description
FROM MES.DimLot D
JOIN MES.FactLotStatus F ON D.Lot_Static_ID = F.Lot_Static_ID
LEFT JOIN MES.DimRouteCodes RC ON F.Route_Id = RC.Route_ID
LEFT JOIN MES.DimRouteDescription RD ON F.Route_Id = RD.Route_ID
LEFT JOIN MES.DimRouteDescription CR ON F.Current_Route_Id = CR.Route_ID
LEFT JOIN MES.DimProcessTechnology PT ON RC.Process_ID = PT.Process_ID
LEFT JOIN MES.DimTechnologyCodes TC ON PT.Technology_ID = TC.Technology_Id
LEFT JOIN MES.DimTechnologyFamilyCodes TF ON TC.Technology_Family_Id = TF.Technology_Family_Id
LEFT JOIN MES.DimLineageCodes LC ON TF.Lineage_Id = LC.Lineage_ID
LEFT JOIN MES.DimRouteClass CLS ON RD.Class_Code = CLS.Class_Code_Name
LEFT JOIN MES.DimRouteStatusCodes ST ON RD.Route_Status = ST.Route_Status
WHERE D.Lot_ID = '5019A001A';
```

---

## 6. Historical route lookup and limitations

* `MES.vw_LotHistory.LOT` joins to `DimLot.Lot_ID`.
* History has `DATE_TIME`, `HISTORDER`, `LotHistId`, `COMMAND`, `HISTCODE`, and `HIST_REC`, **but no route foreign key**.
* For `HISTCODE = 'RT'` with `HIST_REC` beginning `ROUTE:`, parse the value after `ROUTE:` and join to `DimRouteDescription.Route`.
  * *Example:* Lot `5019A001A` has a creation route record `ROUTE:Q1T1-01A` on `2025-09-19`.
* **`TWKT` records:** Records for test wafer kits can show many distinct `TW`-status routes and must not be interpreted as repeated primary production route changes.
* **Other route-event formats:** Including split-related old/new route values, need separate command-specific parsing and validation.
* **State & Temporal Accuracy:** A route named in history is not proof that it remained active until the next record. Current dimension attributes may not reflect those at historical event time.
* **Ordering & Tie-Breaking:** Preserve raw `HIST_REC`, timestamp (`DATE_TIME`), `COMMAND`, `HISTORDER`, and `LotHistId`. Use `LotHistId` as a tie-breaker for display, subject to uniqueness verification.

---

## 7. Route integrity results and coverage boundary

* `DimRouteDescription` non-null `Route_ID` duplicates: **0**; route-name duplicates: **0**.
* `DimRouteCodes` non-null `Route_ID` duplicates: **0**.
* `DimRouteCodes` IDs missing from `DimRouteDescription`: **0**.
* `NULL` `Route_ID` values in either table: **0**.
* `DimRouteDescription` IDs absent from `DimRouteCodes`: **481**.

> **Coverage Boundary Rule:** The 481 unmatched descriptions are a lineage-coverage limitation, not proven corruption. Some tables were introduced after older records and may not have been backfilled. A route may have a valid name, class, and status without a lineage mapping. **Return lineage unavailable, never fabricate one.**

---

## 8. Production-readiness boundaries

* **Verified:** Sampled lot-to-route-to-lineage joins; authoritative class/status reference definitions; route ID/name uniqueness and one-way reference coverage.
* **Pending:** Uniqueness of lot keys and all upstream dimension IDs; all reference-table join cardinalities; complete historical parser inventory; effective-dated attribute availability; current-lot impact of the 481 unmatched route descriptions.
* **Operational guidance:** Classify primary technology from `FactLotStatus.Route_Id`, show `Current_Route_Id` independently, and label history enrichment as **current-dimension classification** unless historical state is proven.

---

---

## Document Summary & Architectural Takeaways (For LotHistory Agent Enhancement)

### 1. Required Database Objects (`MES` Schema)

To execute queries under this data model, read access is required for 11 objects:

* **Fact & History:** `MES.vw_LotHistory`, `MES.DimLot`, `MES.FactLotStatus`
* **Route Dimensions:** `MES.DimRouteCodes`, `MES.DimRouteDescription`, `MES.DimRouteClass`, `MES.DimRouteStatusCodes`
* **Technology Lineage Dimensions:** `MES.DimProcessTechnology`, `MES.DimTechnologyCodes`, `MES.DimTechnologyFamilyCodes`, `MES.DimLineageCodes`

### 2. Core Design Principles for the Agent

1. **Separation of Route Contexts:**
   * **Primary Route (`FactLotStatus.Route_Id`):** Determines the lot's primary manufacturing classification and technology lineage.
   * **Current Route (`FactLotStatus.Current_Route_Id`):** Tracks immediate execution (e.g., temporary rework routes) and must be displayed independently.
   * **Historical Route (`MES.vw_LotHistory`):** Tracks past route events via text parsing rather than foreign keys.
2. **Text Parsing for Historical Events:**
   * Because `MES.vw_LotHistory` lacks a `Route_ID` foreign key, historical routes must be extracted by filtering `HISTCODE = 'RT'` and parsing the route string after `ROUTE:` in `HIST_REC`, then joining to `MES.DimRouteDescription.Route`.
3. **Strict Anti-Hallucination & Guardrail Rules:**
   * **Missing Lineage (`481` Unmatched Routes):** If a valid route in `DimRouteDescription` has no matching `Route_ID` in `DimRouteCodes`, the agent must explicitly state **"Technology Lineage unavailable"** and never infer lineage from route prefixes.
   * **Authoritative Classifications Only:** Always rely on `DimRouteClass` and `DimRouteStatusCodes` (`MP` = Monitored Production, `RW` = Raw Material, `TW` = Test Wafers). Never infer rework or class from route naming conventions.
   * **Temporal Labeling:** Since historical route lookups join against current dimension tables, any enriched metadata on past events must be labeled as a **current-dimension classification**.
   * **Test Wafer Kits (`TWKT`):** Frequent `TW` route transitions on `TWKT` lots are normal kit behavior and must not be flagged as abnormal production route changes.
