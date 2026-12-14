# Master Plan and Amalgamation Mapping: Analysis

Status: **analysis only**. No JSON or application code has been changed.
Branch `CHIPS-JJ-2`, commit `8e399aa3c`.

## 1. Requirement summary

| Category | LAND_USE | OCC | SUB_OCCUPANCY |
|---|---|---|---|
| MasterPlan | LAND_USE | OCC | SUB_OCCUPANCY |
| Amalgamation | RESIDENTIAL | RESIDENTIAL - (R) | RESIDENCE (A-R) |

This report reads the first row as column headings and the second as the one entry to add, for the **amalgamation** module. The reference does **not say which master plan** it applies to (see section 7).

## 2. Finding in brief

The amalgamation module has one master plan, `BILASPUR DEVELOPMENT PLAN MASTER PLAN`. Assuming the entry is for that plan:

| Value | Already present? | Where |
|---|---|---|
| LAND_USE `RESIDENTIAL` | Yes | `MasterPlanLandUseMapping.json`, `RoadWidthLandUseMapping.json` |
| OCC `RESIDENTIAL- (R)` | Yes | `RoadWidthLandUseMapping.json`, `LandPlotSubUse.json` |
| SUB_OCCUPANCY `RESIDENCE (A-R)` | **No** | Missing from `LandPlotSubUse.json` |

**One line needs to be added, in one file.**

The reference writes `RESIDENTIAL - (R)`, with a space before the hyphen. That spelling appears nowhere under `data/cg/`. The existing value is `RESIDENTIAL- (R)`. Use the existing one, because a new spelling would not match the current records.

## 3. Relevant files

| File | Role | Array | Change? |
|---|---|---|---|
| `data/cg/amalgamation/MasterPlanLandUseMapping.json` | master plan to land use | `MasterPlanLandUseMapping[].landUseZone[]` (`code`, `name`) | No |
| `data/cg/amalgamation/RoadWidthLandUseMapping.json` | land use and road width to occupancy | `RoadWidthLandUseMapping[].landUseMappingData[].landPlotUse[].occupancy[]` (`code`, `name`) | No |
| `data/cg/amalgamation/LandPlotSubUse.json` | occupancy to sub-occupancy | `AmalgamationPlotSubUse[].plotSubUseData[].subUses[]` (strings) | **Yes** |
| `data/cg/amalgamation/LandUseZone.json` | land use list | `LandUseZone[]` | No, `RESIDENTIAL` exists |
| `data/cg/amalgamation/MasterPlan.json` | holds only `WITHIN` and `OUTSIDE` | `MasterPlan[]` | No |
| `data/cg/amalgamation/PlanningArea.json` | planning areas | `PlanningArea[]` | No |

`MasterPlan.json` is not the place for this entry, despite its name: it has no land use, occupancy or sub-occupancy fields.

## 4. Dependencies

The three values form a chain, linked by exact strings within one `masterPlan` block:

```
masterPlan
  -> landUseZone "RESIDENTIAL"           MasterPlanLandUseMapping.json
  -> occupancy.code "RESIDENTIAL- (R)"   RoadWidthLandUseMapping.json (under that landUseZone)
  -> plotSubUseData.code / plotUse       LandPlotSubUse.json
  -> subUses[] "RESIDENCE (A-R)"         LandPlotSubUse.json
```

This chain is inferred from the matching values in the data. The application code that reads it is not in this analysis.

`A-R` is defined in `data/cg/BPA/SubOccupancyType.json` (`name: "Residential"`, `occupancyType: "A"`). `RESIDENCE (A-R)` is already used as a sub-use string in the BPA and layout `LandPlotSubUse.json` files, under `KONDAGAON MASTER PLAN`, `RESIDENTIAL- (R)`.

## 5. Existing structure and proposed change

### `data/cg/amalgamation/MasterPlanLandUseMapping.json` (no change)

```json
{ "masterPlan": ["BILASPUR DEVELOPMENT PLAN MASTER PLAN"],
  "landUseZone": [ { "code": "RESIDENTIAL", "name": "RESIDENTIAL" } ] }
```

### `data/cg/amalgamation/RoadWidthLandUseMapping.json` (no change)

```json
{ "landUseZone": "RESIDENTIAL",
  "landPlotUse": [ { "minWidth": 0, "maxWidth": 99999,
      "occupancy": [ { "code": "RESIDENTIAL- (R)", "name": "RESIDENTIAL- (R)" } ] } ] }
```

### `data/cg/amalgamation/LandPlotSubUse.json` (lines 110 to 121)

Current:

```json
{
  "plotUse": "RESIDENTIAL- (R)",
  "code": "RESIDENTIAL- (R)",
  "subUses": [
    "CRECHE (L-C)",
    "DHARMSHALA (A-DNS)",
    "GROUP_HOUSING (A-AF)",
    "HOSTEL (A-H)",
    "RESIDENTIAL_CUM_WORKPLACE (A-R)",
    "SHELTER_HOME (A-DNS)"
  ]
}
```

Proposed (one string added):

```json
{
  "plotUse": "RESIDENTIAL- (R)",
  "code": "RESIDENTIAL- (R)",
  "subUses": [
    "CRECHE (L-C)",
    "DHARMSHALA (A-DNS)",
    "GROUP_HOUSING (A-AF)",
    "HOSTEL (A-H)",
    "RESIDENCE (A-R)",
    "RESIDENTIAL_CUM_WORKPLACE (A-R)",
    "SHELTER_HOME (A-DNS)"
  ]
}
```

Why: without this string, the Bilaspur residential occupancy does not offer `RESIDENCE (A-R)` in amalgamation. The position in the list follows the roughly alphabetical order already there.

## 6. Module-wise impact

| Module | Current state for Bilaspur `RESIDENTIAL- (R)` | Recommended |
|---|---|---|
| amalgamation | 6 sub-uses, no `RESIDENCE (A-R)` | Add it |
| BPA | 10 sub-uses, no `RESIDENCE (A-R)` | No change unless requested |
| layout | 10 sub-uses, no `RESIDENCE (A-R)` | No change unless requested |
| demolition | has no land use or sub-use mapping files | Not applicable |

BPA and layout are separate files with their own lists. They also differ from amalgamation: they include `INTEGRATED_TOWNSHIP`, `NIGHT_SHELTER`, `RESIDENTIAL_DWELLINGS` and `RESIDENTIAL_ATTACHED_TO_COMMERCIAL`, which amalgamation lacks. The reference names only Amalgamation, so these differences are outside this change.

## 7. Open questions

1. **Which master plan?** This report assumes Bilaspur, the only one in amalgamation. If another plan is meant, it needs a new block in all three mapping files, using that plan's name. For example:

```json
// MasterPlanLandUseMapping.json -> MasterPlanLandUseMapping[]
{ "masterPlan": ["<PLAN NAME>"],
  "landUseZone": [ { "code": "RESIDENTIAL", "name": "RESIDENTIAL" } ] }

// RoadWidthLandUseMapping.json -> RoadWidthLandUseMapping[]
{ "masterPlan": ["<PLAN NAME>"],
  "landUseMappingData": [ { "landUseZone": "RESIDENTIAL",
    "landPlotUse": [ { "minWidth": 0, "maxWidth": 99999,
      "occupancy": [ { "code": "RESIDENTIAL- (R)", "name": "RESIDENTIAL- (R)" } ] } ] } ] }

// LandPlotSubUse.json -> AmalgamationPlotSubUse[]
{ "masterPlan": ["<PLAN NAME>"],
  "plotSubUseData": [ { "plotUse": "RESIDENTIAL- (R)", "code": "RESIDENTIAL- (R)",
    "subUses": ["RESIDENCE (A-R)"] } ] }
```

(The `//` comments mark target files and are not part of the JSON.)

2. **Spelling:** please confirm that `RESIDENTIAL - (R)` in the reference means the existing `RESIDENTIAL- (R)`.
3. **The `MasterPlan` row:** if it is not just the column headings, and also asks for a change in BPA or layout, the reference needs to give the actual values.

## 8. Recommendation and steps

1. Confirm the three questions above.
2. Add `"RESIDENCE (A-R)"` to the `RESIDENTIAL- (R)` list in `data/cg/amalgamation/LandPlotSubUse.json`.
3. Check that the file parses as JSON and that the diff is one added line.
4. Reload the amalgamation master data in the test environment, then confirm that Bilaspur, `RESIDENTIAL`, `RESIDENTIAL- (R)` offers `RESIDENCE (A-R)`.
