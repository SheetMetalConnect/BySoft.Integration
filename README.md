<p align="center">
  <img src="docs/assets/banner.svg" alt="BySoft.Integration" width="100%">
</p>

<h1 align="center">BySoft.Integration</h1>

Checks sheet-metal parts from QuotationFactory in Bystronic BySoft CAM and sends the verdict back, with the cause and the action in plain English or Dutch.

**Credit:** [Quotation Factory B.V.](https://github.com/QuotationFactory) wrote the original integration and published it as [QuotationFactory/BySoft.Integration](https://github.com/QuotationFactory/BySoft.Integration). This fork builds on that work under the same [BSD 3-Clause licence](LICENSE).

| Repository | Responsibility |
|---|---|
| BySoft.Integration · you are here | Fork by Sheet Metal Connect with full BySoft feedback and exact workbook matching |
| [QuotationFactory/BySoft.Integration](https://github.com/QuotationFactory/BySoft.Integration) | The original by Quotation Factory B.V. |

## How it works

```mermaid
flowchart LR
    agent["QuotationFactory agent"] -->|"request"| processor["Request processor"]
    processor -->|"material and machine ids"| mapping["Mapping workbooks"]
    mapping -->|"BySoft names"| bysoft["BySoft CAM API"]
    bysoft -->|"status and details"| verdict["Verdict and message"]
    verdict -->|"reply"| agent
```

The calls for one part, in order:

```mermaid
sequenceDiagram
    participant QF as QuotationFactory agent
    participant C as This service
    participant B as BySoft CAM API
    QF->>C: Request file in Output
    C->>C: Look up material and machines in the workbooks
    C->>B: Find or import the part, set material and machines
    C->>B: SetBendingTechnology, SetCuttingTechnology, CheckPart
    B-->>C: Status, message and details of each call
    C-->>QF: Verdict and messages in Input
```

**Why this fork exists.** A part could pass the check while BySoft had already said it could not be bent or cut. When a check failed, the estimator often saw a technical error instead of what to change.

| Problem | What this fork does |
|---|---|
| Errors and warnings of the bending and cutting calculation were dropped | An error refuses the part, a warning is shown, both with the reason BySoft gives |
| A part could pass with an `ErrorFound` detail in the check | Any `ErrorFound` refuses the part |
| Article `100` could take the material of article `1000` | The id in a mapping workbook must match as a whole |
| Messages were BySoft labels or exception text | Each message says what is wrong and what to do |
| A stopped or slow BySoft looked like a fault in the part | The message says that BySoft cannot be reached or did not answer in time |
| Two requests for one part could import it twice | One part is checked once at a time, and each request file is answered once |

**Before and after.** The part names are examples. [All messages](docs/messages.md) are listed per BySoft label.

| Part | Before | After |
|---|---|---|
| Bracket-01, bending gives a warning | *Nothing shown* | ⚠️ BySoft has a remark about the bending of this part: 'Unable to create the bending sequence'. Check this in BySoft CAM. |
| Plate-02, hole near a bend | Contours in entry zone. Status: WarningFound | ⚠️ A hole or cutout is too close to a bend. Move it away from the bend line. (BySoft: Contours in entry zone) |
| Housing-03, material not in the workbook | Error. Material mapping not found in data/MaterialMapping.xlsx for material-id: steel-x. | ❌ Material 'steel-x' is not linked to a BySoft material. Add it to MaterialMapping.xlsx and check again. |
| Cover-04, good part | *No message* | ✅ BySoft check OK: part Cover-04 can be made. |

## Use

| Guide | Contents |
|---|---|
| [Windows service](docs/installation.md) or [Linux with Docker](docs/docker.md) | Install and configure |
| [Changelog](CHANGELOG.md) | Components and changelogs |
| [Testing](docs/testing.md) | Reproducible checks |
| [Operation](docs/operation.md) | Operate and recover |

Fill the [mapping workbooks](docs/mapping-workbooks.md), then check the settings before the first start:

```powershell
.\QF.BySoft.Integration.exe --check-settings
```

## Disclaimer

Shared as an open-source contribution under the [BSD 3-Clause licence](LICENSE), as is and without warranty of any kind. Things can change without notice. Bystronic, BySoft, QuotationFactory and other product names are trademarks of their respective owners; naming them implies no affiliation or endorsement. Everything here is generic and contains no customer-specific information.

For customer-specific requests, contact [Sheet Metal Connect](https://sheetmetalconnect.com/contact).
