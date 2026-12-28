# Run on Linux with Docker

The program also builds and publishes for Linux (`linux-x64`). The container setup below has not been tested with a live BySoft. BySoft CAM and the QuotationFactory agent stay on Windows. For Windows only, follow the [installation guide](installation.md): it needs fewer parts.

## What you need around the container

The container reads and writes local folders and calls BySoft over HTTP. This repository does not contain the two links below. Without them, use the Windows service.

| Link | Why |
|---|---|
| A file transfer between the agent folder and the folder of the container | A Windows share gives no reliable signal for a new file on Linux. Move requests into `Output` and replies out of `Input` on a local disk. A reply that stays in `Input` blocks the next one for that part |
| An HTTP gateway in front of the BySoft CAM API | `ImportPart` sends the path of the drawing, and BySoft opens that path itself. BySoft cannot open a path inside a container |

For `ImportPart` the gateway does three things:

1. Copy the drawing from `Output/Step` to a folder that the BySoft server can open.
2. Replace `path` in the call with the path of that copy, as the BySoft server sees it.
3. Replace `/` with `\` in `subdirectory`.

It passes every other call on unchanged. When BySoft is off, it answers 502 or 503. When BySoft is too slow, it answers 504. The service turns these into a [clear message](messages.md). Give the gateway a time limit below `BySoftApiTimeoutSeconds`.

## Build the image

Save this as `Dockerfile` in the root of a clean clone:

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish src/QF.BySoft.Integration -c Release -r linux-x64 --self-contained -p:Version=2.0.0 -o /out

FROM mcr.microsoft.com/dotnet/runtime-deps:10.0
WORKDIR /app
COPY --from=build /out .
RUN mkdir logs && chown 1000:1000 logs
USER 1000:1000
ENTRYPOINT ["/app/QF.BySoft.Integration"]
```

Start the program itself, as above, and not with `dotnet QF.BySoft.Integration.dll`. It looks for `Data` and `appsettings.json` beside the program that was started.

```bash
docker build -t bysoft-check .
```

## Prepare the folders

```bash
mkdir -p exchange data
cp src/QF.BySoft.Integration/Data/*.xlsx data/
sudo chown -R 1000:1000 exchange
```

Fill the workbooks in `data` as described in [mapping workbooks](mapping-workbooks.md). The service sees a saved change without a restart.

## Check the settings and start

Each [setting](installation.md#settings) can be an environment variable: `BySoftIntegrationSettings__` followed by its name. A list takes a number per item, such as `BySoftIntegrationSettings__WarningsAsErrors__0`.

Save this as `compose.yaml` and set the address of your gateway:

```yaml
services:
  bysoft-check:
    image: bysoft-check
    restart: unless-stopped
    stop_grace_period: 40s
    environment:
      BySoftIntegrationSettings__RootDirectory: /exchange
      BySoftIntegrationSettings__BySoftApiServer: http://bysoft-gateway
      BySoftIntegrationSettings__BySoftApiPort: "8080"
      BySoftIntegrationSettings__MessageLanguage: En
    volumes:
      - ./exchange:/exchange
      - ./data:/app/Data:ro
```

```bash
docker compose run --rm bysoft-check --check-settings
docker compose up -d
docker compose logs -f bysoft-check
```

The first command ends with `The settings are valid`. It does not call BySoft and does not open the workbooks.

- Keep `exchange` as one volume. A reply is moved from `.staging` to `Input` in one step, and that only works on one disk.
- `stop_grace_period` gives a started check time to finish. A check that does not finish is done again after the next start.
- Start one container per exchange folder.
