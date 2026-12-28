# Changelog

Changes of this fork, compared with [QuotationFactory/BySoft.Integration](https://github.com/QuotationFactory/BySoft.Integration) at commit `eeba569`. Earlier changes by Quotation Factory B.V. are in [publish/changes.txt](publish/changes.txt).

## 2.0.0 (2026-12-28)

Tag `v2.0.0`. A major version, because parts and workbook rows that passed before can now be refused. This fork has its own numbering, apart from the date versions of Quotation Factory, such as `2026.10.01.24738`.

### Check these before you upgrade

- **Workbooks:** an id must match as a whole. A row that worked because it contained part of the id gives a "not linked" message.
- **Verdict:** a part that passed before can be refused, because errors of the bending and cutting calculation, `ErrorFound` details and unknown check results now count.
- **Folder in BySoft:** each request imports into its own folder below the configured one.
- **Existing parts:** `AlwaysImportGeometry` replaces only a part of the same project and part type. Before, it deleted any part it found by name.
- **Same name twice:** when BySoft has two parts with the same name in the folder of the check, the check stops. Before, it took the first one.
- **File name format:** `{OriginalFileNameWithExtension}` now includes the extension. Remove an extension you added after it, or the file becomes `drawing.step.step`.
- **Waiting time:** one BySoft call may take 300 seconds. The limit was 100 seconds. Change it with `BySoftApiTimeoutSeconds`.
- **Error reply:** empty fields are no longer in the JSON of an error reply.

The other settings keep their meaning and value. `WarningsAsErrors` is empty by default, so a warning does not refuse a part.

### Added

- Status and message of `SetBendingTechnology` and `SetCuttingTechnology` in the reply.
- Messages with a cause and an action, in English or Dutch (`MessageLanguage`).
- `ExternalKey` in the reply, with the name of the part in BySoft.
- `--check-settings`, which loads the settings and stops.
- One log line for each BySoft call.
- Guides for a Windows service and for Linux with Docker.

### Fixed

- Article `100` no longer finds the row of article `1000`.
- A part with an `ErrorFound` detail is refused, whatever the state of the part as a whole.
- HTTP 502 and 503 are reported as BySoft not available, and 504 as BySoft too slow.
- A new part that BySoft refuses to update is removed again, so it does not block the next check.
- Within one service, two requests for one part no longer import it twice, and a file that is reported twice is answered once.
- A reply no longer overwrites one that the agent has not read, and survives a restart.
- A failed archive step no longer turns a sent approval into a refusal.
- A request file name that occurs a third time no longer stops the service.
- A part in a folder whose name only contains the configured name is no longer used.
- The thickness is compared in inches on an inch machine.
- A failed download of the drawing is reported, and its signed address is not logged.
- A deburring step without features no longer stops the check.

### Changed

- Request handling, naming, mapping, verdict and messages are separate classes. `ManufacturabilityRequestProcessor` knows nothing of files, so another transport can use it.
- Material and machines are looked up before the import, so an invalid request creates no part in BySoft.
- `dotnet test` finds the tests.
