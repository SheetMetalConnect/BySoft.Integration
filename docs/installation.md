# Installation and settings

## Requirements

- .NET 10 SDK to build, .NET 10 runtime on the server.
- BySoft CAM with the BySoft CAM API, version 1 (`api/v1`).
- The QuotationFactory agent on a folder that this service can read and write.
- BySoft must be able to open the drawing by the path this service gives it. Run both on one server, or use a path that means the same on both.

## Build and install

This is the guide for a Windows service. For a container, see [Linux with Docker](docker.md).

```powershell
dotnet publish src/QF.BySoft.Integration -c Release -r win-x64 --self-contained false -p:Version=2.0.0 -o artifacts/bysoft-check
```

`-p:Version` is the release number that the log shows at the start.

Copy `artifacts/bysoft-check` to the server, change `appsettings.json` and fill the workbooks in `Data` as described in [mapping workbooks](mapping-workbooks.md).

| Command | What it does |
|---|---|
| `QF.BySoft.Integration.exe --check-settings` | Loads `appsettings.json`, logs the settings and stops. Exit code 0 when they load, 1 when they do not. It does not call BySoft and does not open the workbooks |
| `QF.BySoft.Integration.exe` | Starts the service in the console |

To install it as a Windows service, from an administrator prompt:

```powershell
sc.exe create "QF.BySoft.Integration" binPath= "C:\BySoftCheck\QF.BySoft.Integration.exe" start= auto
sc.exe start "QF.BySoft.Integration"
```

## Settings

All settings are in the `BySoftIntegrationSettings` section of `appsettings.json`. *Value* is the value in the supplied file, or the default in the code for a setting that is not in it.

| Setting | Value | Meaning |
|---|---|---|
| `RootDirectory` | `C:\Agent` | Folder of the agent. The service uses `BySoft Cam\Output` and `BySoft Cam\Input` in it |
| `MachineUnitOfMeasurement` | `mm` | Unit of the thickness in BySoft: `mm` or `inch` |
| `MaterialMappingWithKeywords` | `true` | `true` finds the material by keywords, `false` by article id |
| `BySoftApiServer` | `http://localhost` | Address of the BySoft CAM API |
| `BySoftApiPort` | `56111` | Port of the BySoft CAM API |
| `BySoftApiRootPath` | `api/v1` | Root path of the BySoft CAM API |
| `BySoftApiTimeoutSeconds` | `300` | How long one BySoft call may take, from 1 to 86400 |
| `MessageLanguage` | `En` | Language of the messages: `En` or `Nl` |
| `WarningsAsErrors` | empty | BySoft labels that refuse a part when BySoft reports them. Upper and lower case are equal |
| `SavePartInBySoft` | `false` | `false` deletes the part from BySoft after the check, `true` keeps it |
| `AlwaysImportGeometry` | `false` | `true` deletes and imports the part again on each request. Only a part of the same project and part type is replaced |
| `NumberOfConcurrentTasks` | `1` | How many parts are checked at the same time |
| `DefaultApiSubDirectory` | empty | Folder in BySoft, below `Parts/API` |
| `ApiSubDirectoryConfig` | `Default` | Folders below that one: `Default`, `None`, `BuyingPartyName`, `BuyingPartyOrderNumber`, `BuyingPartyReference`, `BuyingPartyProjectId` or `BuyingCodeProjectId` |
| `DefaultGeometryFileNameFormat` | `{PartTypeId}_{OriginalFileNameWithoutExtension}{OriginalFileNameExtension}` | File name of the drawing. BySoft names the part after it |
| `SavePartWithCombinedFileName` | `false` | Used when the file name format is empty: `true` gives part id and name, `false` the part id |
| `DefaultDescriptionFieldFormat` | `[Default]` | Description of the part in BySoft. `[Default]` gives order number, reference, part name and row number |
| `DefaultInfo1FieldFormat` | empty | Text for `UserInfo1` |
| `DefaultInfo2FieldFormat` | `ProjectId: '{ProjectId}' PartTypeId:'{PartTypeId}'` | Text for `UserInfo2` |
| `RotationAllowancePartWithoutBending` | `1` | Rotation allowance in degrees |
| `RotationAllowancePartWithBending` | `90` | Rotation allowance in degrees |
| `RotationAllowancePartWithSurfaceTreatment` | `180` | Rotation allowance in degrees |
| `KeywordsForPartWithSurfaceTreatment` | list in the code | Material keywords that mean the surface must keep its direction |

`UserInfo3` holds the key of the part (project and part type). The service uses it to recognise its own parts, so do not change it in BySoft.

`SetCuttingTechnology` and `CuttingMachineName` still load from older files and have no effect.

### Refuse a part on a warning

A BySoft warning is shown and does not refuse the part. To refuse on chosen warnings, name their labels as BySoft reports them:

```json
"WarningsAsErrors": ["Contours in entry zone", "Overlapping bend zones"]
```

### Placeholders

| Placeholder | Where |
|---|---|
| `{ProjectId}` `{PartTypeId}` `{OrderNumber}` `{ProjectReference}` `{PartName}` `{RowNumber}` `{BuyingPartyName}` `{BuyingPartyCode}` `{BoMItemActivityCustomName}` | Every format |
| `{OriginalFileNameWithExtension}` `{OriginalFileNameWithoutExtension}` `{OriginalFileNameExtension}` `{PartNameWithExtension}` `{PartNameWithoutExtension}` | `DefaultGeometryFileNameFormat` |

`{BoMItemActivityCustomName}` joins the names of the working steps from `WorkingStepResourceMapping.xlsx` with `+`.
