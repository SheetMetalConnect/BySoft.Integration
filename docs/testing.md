# Testing

The tests need no BySoft and no QuotationFactory. The network is replaced by a stand-in.

```powershell
dotnet build QF.BySoft.Integration.sln
dotnet test QF.BySoft.Integration.sln
```

| Tests | What they check |
|---|---|
| `ManufacturabilityRequestProcessorTests` | The whole check with the supplied workbooks |
| `ManufacturabilityResponseFactoryTests` | Verdict and messages |
| `BySoftManufacturabilityCheckTests` | Which part may be used, changed and deleted |
| `BySoftApiTests` | Calls to BySoft, part lookup and gateway errors |
| `ExcelWorkbookReaderTests` | Workbooks and exact ids |
| `PartMappingServiceTests`, `PartNamingServiceTests` | Fields, thickness, file names and folders |
| `BySoftIntegrationTests`, `AgentOutputFileWatcherServiceTests` | Request and reply files, stop and restart |
