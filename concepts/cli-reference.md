---
description: Complete reference of Datashare's command-line interface subcommands and global flags.
---

# CLI reference

Datashare's command-line interface is organized as subcommands. Run `datashare --help` for an overview, or `datashare COMMAND --help` for help on a specific subcommand.

Running `datashare` with no arguments is equivalent to `datashare app start` — it starts the web application in the default mode.

## Subcommands

| Subcommand | Description |
| ---------- | ----------- |
| `app start` | Start the Datashare web application server |
| `stage run` | Run one or more document processing pipeline stages |
| `worker run` | Start an async task worker daemon |
| `plugin list` | List available plugins |
| `plugin install <id>` | Install a plugin by id, URL, or file path |
| `plugin delete <id>` | Remove an installed plugin |
| `extension list` | List available extensions |
| `extension install <id>` | Install an extension by id, URL, or file path |
| `extension delete <id>` | Remove an installed extension |
| `api-key get` | Get the current user's API key |
| `api-key create` | Create an API key |
| `api-key delete` | Delete an API key |
| `entities export` | Export the structured entities of a project |
| `user create` | Create a Datashare user |
| `user delete` | Delete a Datashare user and all their owned data |
| `project create` | Create a Datashare project |
| `project delete` | Delete a Datashare project (DB, ES index, queues, report map, artifacts) |
| `project grant` | Grant a role to a user on a project (replaces any existing role) |
| `project revoke` | Revoke all project roles for a user |

## `app start`

Start the Datashare web application. The default mode is `LOCAL` (single-user, embedded services). Running `datashare` with no arguments is a shorthand for `datashare app start`.

```bash
# Local mode (default)
datashare app start

# Server mode
datashare app start --mode SERVER \
  --elasticsearchAddress http://elasticsearch:9200 \
  --redisAddress redis://redis:6379

# Embedded mode (all services in one JVM)
datashare app start --mode EMBEDDED
```

`--maxHttpBodySize` caps the size of an HTTP request body, in bytes. It defaults to `104857600` (100 MiB), and `0` disables the check.

![Available from Datashare 21.27.0](https://img.shields.io/badge/available%20from-21.27.0-blue) `--allowInsecureAddonUrlInstall` lets the web interface install plugins and extensions from any `https` URL, not only the URLs of the registry. It is off by default and runs unverified code, so only use it with sources you trust. It can only be set at launch, with this flag or with the `DS_DOCKER_ALLOW_INSECURE_ADDON_URL_INSTALL=true` environment variable: it is ignored in the settings file. It does not change the `plugin install` and `extension install` subcommands, which already accept any URL.

## `stage run`

Run one or more document processing [stages](cli-stages/README.md). Requires `--stages`.

```bash
# Scan and index documents
datashare stage run --stages SCAN,INDEX \
  --dataDir /path/to/documents \
  --elasticsearchAddress http://elasticsearch:9200

# Extract named entities
datashare stage run --stages NLP \
  --nlpPipeline CORENLP \
  --elasticsearchAddress http://elasticsearch:9200

# Full pipeline
datashare stage run --stages SCAN,INDEX,NLP \
  --dataDir /path/to/documents \
  --elasticsearchAddress http://elasticsearch:9200
```

The options most often used with this subcommand:

| Flag | Default | Description |
| ---- | ------- | ----------- |
| `--stages` | required | Comma-separated stages to run |
| `--reportName` | none | Report map recording the outcome of each file, required for resumable runs |
| `-o, --ocr` | `true` | Enable OCR on images |
| `--ocrLanguage` | chosen per image | Tesseract languages, for example `eng+fra`. Empty picks one per image from its detected script |
| `--ocrPageSegMode` | `AUTO` | Tesseract page segmentation mode, `AUTO` or an integer from 1 to 13 (except 2) |
| `--ocrStrategy` | `NO_OCR` | PDF OCR strategy (`NO_OCR`, `AUTO`, `OCR_AND_TEXT_EXTRACTION`, `OCR_ONLY`) |
| `--ocrTimeout` | `12h` | Timeout for a single OCR run |
| `--parseTimeout` | `24h` | Timeout for parsing one document, `0` disables it |
| `--parallelism` | CPU cores | Documents extracted concurrently |
| `--maxContentLength` | `20000000` | Maximum extracted text kept per document |
| `--maxEmbedDepth` | `20` | Maximum nesting depth of embedded documents |
| `--qrCodes` | `false` | Decode QR codes in images and add their values to the document text |
| `--nlpPipeline` | `CORENLP` | NER engine (`CORENLP`, `OPENNLP`, `EMAIL`, `SPACY`) |
| `--searchQuery` | none | Restricts `ENQUEUEIDX`, in Datashare query syntax or as a raw Elasticsearch clause |
| `--artifactDir` | none | Directory for the embedded document cache, required by `ARTIFACT` |

The complete list, with the environment variables and settings-file keys that have no flag, is in [Indexing options](../server-mode/indexing/options.md).

## `worker run`

Start an async task worker that processes background tasks (batch searches, batch downloads, indexing, NER extraction).

```bash
datashare worker run \
  --redisAddress redis://redis:6379 \
  --busType REDIS
```

## `entities export`

Export the structured entities of the project set with `-P`, in the native format of their data model (`--model`, default `ftm`). The output goes to stdout unless `--output` names a file.

```bash
datashare -P my-project entities export > my-project.ftm.json
datashare -P my-project entities export --output my-project.ftm.json
```

Only a PostgreSQL data source streams the entities: on an embedded database the whole project is read into memory first. A project that does not exist exports nothing and exits `0`.

## `plugin` and `extension`

```bash
# List available plugins
datashare plugin list

# Install a plugin
datashare plugin install datashare-plugin-ner-corenlp

# Remove a plugin
datashare plugin delete datashare-plugin-ner-corenlp

# List available extensions
datashare extension list

# Install an extension
datashare extension install datashare-extension-nlp-opennlp

# Remove an extension
datashare extension delete datashare-extension-nlp-opennlp
```

## `user`

Create and delete Datashare users. See [Manage users from the CLI](../server-mode/manage-users-from-the-cli.md) for details.

```bash
# Create a user
datashare user create alice --email alice@example.org

# Create a user with a password and project access
datashare user create alice --email alice@example.org --password $PW --groups p1,p2

# Read the password from stdin
printf '%s' "$PW" | datashare user create alice --email alice@example.org --password-stdin

# Delete a user and all their owned data
datashare user delete alice --yes
```

## `project`

Create and delete projects, and manage project permissions. See [Manage projects from the CLI](../server-mode/manage-projects-from-the-cli.md) for details.

```bash
# Create a project
datashare project create my-project --label 'My Project'

# Delete a project (DB, ES index, queues, report map, artifacts)
datashare project delete my-project --yes

# Grant a role to a user (admin, editor, member or visitor)
datashare project grant my-project alice admin

# Revoke all project roles for a user
datashare project revoke my-project alice
```

All `user` and `project` subcommands accept `--json` (machine-readable output), `--no-input` (disable prompts) and idempotency flags (`--if-not-exists` / `--if-exists`) for scripting.

## Global flags

These flags can be placed before any subcommand and apply to all subcommands.

| Flag | Default | Description |
| ---- | ------- | ----------- |
| `-d, --dataDir` | `~/Datashare` | Document source directory |
| `-P, --defaultProject` | `local-datashare` | Default project name, also the Elasticsearch index name |
| `-s, --settings` | `$DATASHARE_HOME/dist/datashare.conf` (set by the launcher) | Path to settings file |
| `--logLevel` | `INFO` | Log level (`DEBUG`, `INFO`, `WARN`, `ERROR`) |
| `--charset` | JVM default | Output encoding for extracted text and metadata |
| `-l, --language` | detected | Force the language of indexed documents instead of detecting it |
| `--digestAlgorithm` | `SHA384` | Hash used to compute document ids |
| `--digestProjectName` | none | Include the project name in the document hash |
| `--elasticsearchAddress` | `http://elasticsearch:9200` | Elasticsearch URL |
| `--redisAddress` | `redis://redis:6379` | Redis URL |
| `--messageBusAddress` | `redis://redis:6379` | Data bus URL |
| `--dataSourceUrl` | local SQLite file | JDBC URL of the database |
| `--busType` | `MEMORY` | Data bus type (`MEMORY`, `REDIS`, `AMQP`) |
| `--queueType` | `MEMORY` | Queue type (`MEMORY`, `REDIS`, `AMQP`) |
| `--queueName` | `extract:queue` | Base queue name, each stage reads `<queueName>:<stage>` |
| `--queueCapacity` | `1000000` | Maximum entries held in an in-memory queue |
| `--no-color` | none | Disable colored output |
| `-h, --help` | none | Show help and exit |
| `-V, --version` | none | Print version and exit |

Global flags are position-independent: they can appear before or after the subcommand name.

## Backward compatibility

The legacy flag-based syntax (`--mode`, `--stage`, `-m CLI`, etc.) is still accepted for backward compatibility. New scripts should use the subcommand syntax.
