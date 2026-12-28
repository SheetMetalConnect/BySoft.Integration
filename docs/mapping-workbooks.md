# Mapping workbooks

The workbooks translate ids of QuotationFactory into names in BySoft. They are in the `Data` folder beside the program. The service reads the first sheet, and reads it again after you save a change. No restart is needed.

| Workbook | Column 1 | Column 2 | Column 3 |
|---|---|---|---|
| `MachineMapping.xlsx` | Resource id | Machine name in BySoft | Not used |
| `MaterialMapping.xlsx`, by article | Article id | Material name in BySoft | Not used |
| `MaterialMapping.xlsx`, by keywords | Material group | Keywords, separated by `,` or `;` | Material name in BySoft |
| `WorkingStepResourceMapping.xlsx` | Working step | Resource id, or empty for every resource | Name to use |
| `FeaturesMapping.xlsx` | Feature path | Text to use | Not used |

`MaterialMappingWithKeywords` chooses between the two forms of `MaterialMapping.xlsx`. The `MaterialMapping_example_*` workbooks show both.

## An id must match as a whole

The id in column 1 must equal the id in the request. Spaces around it and upper or lower case do not matter. Part of an id is never a match.

| Id in the request | Rows in the workbook | Before | Now |
|---|---|---|---|
| `100` | `1000`, `100` | Material of `1000`, the first row that contains `100` | Material of `100` |
| `100` | `1000` | Material of `1000` | Message that `100` is not linked |

A row that worked only because it contained part of the id gives a "not linked" message now. Put the full id in column 1.

## Keywords

The row that shares the most keywords with the material wins. With an equal score the upper row wins. A keyword must match as a whole, and a row counts only when all three columns are filled.

## Working steps

A row with the resource id goes before a row without one.
