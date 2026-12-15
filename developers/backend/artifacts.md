---
description: >-
  How Datashare stores per-document artifacts on disk (raw, page, structure,
  thumbnail), the manifest.json that indexes them, and its JSON Schema.
---

# Artifacts

An artifact is a representation derived from a document: its raw (embedded) source, its paginated plain text, a structured rendering, a thumbnail, and whatever comes next. Artifacts are produced once and stored under `--artifactDir`, keyed by the document's content hash, instead of being recomputed on every request.

This page is the storage convention shared by [datashare](https://github.com/ICIJ/datashare) (Java) and [datashare-python](https://github.com/ICIJ/datashare-python). Any task that writes artifacts, in either language, must follow it. To produce artifacts from the CLI, see the [ARTIFACT stage](../../concepts/cli-stages/artifact.md).

## Directory scheme

Every artifact of a document lives under a directory derived from the document id (its SHA-256 digest):

```
<artifactDir>/<project>/<id[0:2]>/<id[2:4]>/<id>/
```

The two-level fan-out keeps directories small. The id is the hash of the **source** document, so identical source bytes map to the same directory. A deterministic extraction (such as Tika) reproduces byte-identical output, a machine-learning one (such as a VLM) may not. This is why the manifest records the task input that produced the current artifact instead of assuming it can be regenerated identically.

## Artifact types

A document directory holds one entry per artifact type, with **one current representation per type**. A new run overwrites both the payload and the manifest entry of its type: the last writer wins, runs are never kept side by side.

| Type | On disk | Content |
| --- | --- | --- |
| `raw` | `raw` | Raw or embedded source bytes |
| `page` | `pages/` | Paginated plain extracted text |
| `structure` | `structure/` | Structured rendering: XHTML and/or Markdown |
| `thumbnail` | `thumbnail/` | Preview image(s), not implemented yet |

## Layout

```
<artifactDir>/<project>/<id[0:2]>/<id[2:4]>/<id>/
├── raw                  # raw or embedded source bytes
├── pages/               # paginated plain text
│   └── content.txt      #   one file split by byte ranges, or page-1.txt, page-2.txt…
├── structure/           # structured rendering
│   ├── page-1.xhtml     #   Tika XHTML, source of truth when present
│   └── page-1.md        #   Markdown, derived from the XHTML
├── thumbnail/           # preview image(s), not implemented yet
│   └── page-1.webp
└── manifest.json        # single index for every artifact type
```

## Naming rules

* **Filesystem pagination** writes one file per page, named `page-%d.<ext>`: 1-based, no zero padding (`page-1.md`, `page-12.md`).
* **Byte-range pagination** writes a single `content.<ext>` and records the offsets of each page in the manifest. There are no `page-*` files.
* **A single document** (no pagination) is written as `content.<ext>`.
* **Page count, filesystem pagination:** the length of the unbroken run of files starting at `page-1`. The first gap ends it, so a consumer never advertises a page that would return a 404.
* **Page count, byte-range pagination:** the number of ranges, which equals `pages.total`.

The extension is fixed by the type and determines the content type. There is no per-document list of formats: the formats available for a document are the files present on disk.

| Type | Extension | Content type |
| --- | --- | --- |
| `page` | `.txt` | `text/plain` |
| `structure` | `.md` | `text/markdown` |
| `structure` | `.xhtml` | `application/xhtml+xml` |
| `thumbnail` | `.webp` | `image/webp` |

## Manifest

A single `manifest.json` per document indexes every artifact type, with one entry per type. Each entry records its status, its pages and the full **task input** of the run that produced it.

The manifest deliberately does not record a "producer" name. A producer is defined by its configuration, not its implementation: Docling with Tesseract OCR behaves much like Tika, while Docling with a VLM behaves like neither. Many tasks also chain several components (preprocessing, inference, postprocessing). The task input already holds the component names and versions, so it is the identity of an artifact.

```json
{
  "raw": {
    "status": "complete",
    "filename": "report.pdf",
    "contentType": "application/pdf",
    "taskId": "index-task-88888888888888",
    "taskInput": { "type": "raw", "version": 1 }
  },
  "page": {
    "status": "complete",
    "pages": {
      "total": 3,
      "pagination": { "type": "byteRanges", "ranges": [[0, 125], [125, 39000], [39000, 48909]] }
    },
    "taskId": "artifact-task-88888888888888",
    "taskInput": { "pipeline": "tika", "version": "3.3.0" }
  },
  "structure": {
    "status": "complete",
    "pages": { "total": 1 },
    "label": "Docling + VLM",
    "taskId": "extract-structure-88888888888888",
    "taskInput": { "pipeline": "docling", "version": "2.3.0", "ocr": "vlm", "tableMode": "accurate" },
    "confidence": 0.93
  }
}
```

### Entry fields

| Field | Required | Description |
| --- | --- | --- |
| `status` | yes | `complete` once the type is finished and servable. See [Status values](#status-values). |
| `taskInput` | yes | Full input of the run that produced the artifact, including component versions. Key for skip-if-current and staleness. |
| `taskId` | no | Id of the task that produced the artifact, for traceability. Not part of the identity: comparing it would regenerate everything on every run. |
| `pages` | paginated types | `total` (number of pages, `1` for a single document) and an optional `pagination`. |
| `filename` | single-file types | Download name sent in `Content-Disposition`, the original document name (e.g. `report.pdf`). Not the on-disk name, which is always `raw`. |
| `contentType` | single-file types | Media type served with the bytes. |
| `label` | no | Display name. |
| `confidence` | no | Number used to detect low-confidence output, for instance to trigger a new OCR pass. |

`pages.pagination` tells how the pages are found on disk:

* `{ "type": "filesystem" }`: one `page-%d.<ext>` file per page.
* `{ "type": "byteRanges", "ranges": [[start, end], …] }`: a single `content.<ext>` split by half-open `[start, end)` byte offsets, one per page, contiguous (`ranges[i][1] == ranges[i+1][0]`). A page is served with one ranged read.
* omitted: the type is a single document, `content.<ext>`, with `pages.total` set to `1`.

### Status values

| Status | Written by | Meaning |
| --- | --- | --- |
| `complete` | Java, Python | Finished. The only servable status. |
| `empty` | Java | Processed, but this document has no payload of that type (for instance a root document served from its original file). Recorded so it is not reprocessed. |
| `partial` | Python | Started but not finished. Not servable. |

A reader treats any status other than `complete`, or a missing entry, as *not found*.

### Concurrency

`manifest.json` is shared by every task, so writes to it **must** be concurrency-safe: a read-modify-write under a file lock, or a read followed by an atomic temporary file + `rename`, retried on conflict. A task **must** only touch the entry of its own type. Payload files are written independently and never contend.

### Completion and crash safety

For each type, a task:

1. writes every page and every format of the type into a staging directory next to the type's directory;
2. swaps the staging directory in place of the type's directory with atomic renames, which drops the previous run's files whole;
3. then updates the type's entry in `manifest.json`, last and atomically, with `status: "complete"`.

This gives:

* **skip-if-current**: the task skips a document whose entry is `complete` with the same `taskInput`.
* **regenerate-if-partial-or-stale**: no complete entry, or a different `taskInput` (new configuration or upgraded component), regenerates the whole type and replaces it. Formats and page counts then come only from the new run, since none of the previous run's files survive the swap.
* readers trust only `complete`, so a crash mid-run never exposes a half-written type, and the payload on disk is always one run whole, never a mix of two.

## Structure formats

`structure` can hold several formats of the **same** run. They are deterministic derivations, so they do not break the "one representation per type" rule:

* **Markdown** (`page-N.md` or `content.md`): always produced.
* **XHTML** (`page-N.xhtml`): optional. Tika's structured output and the source of truth when present.

A task emitting one Markdown document (Docling, MinerU, Marker…) omits `pages.pagination` and writes `structure/content.md`. Tika sets `pages.pagination` to `{ "type": "filesystem" }` and writes `page-N.xhtml` and `page-N.md`.

## Serving

Artifacts are served by `ArtifactResource`:

| Method and path | Returns |
| --- | --- |
| `GET /api/:project/artifacts/raw/:id` | Raw source bytes, with the document's `contentType` |
| `GET /api/:project/artifacts/page/:id` | `{ "pages": N }` |
| `GET /api/:project/artifacts/page/:id/:page` | One page of plain text (`text/plain`) |
| `GET /api/:project/artifacts/structure/:id` | `{ "pages": N, "formats": ["md", "xhtml"] }`, the formats being those present on disk |
| `GET /api/:project/artifacts/structure/:id/:page?format=md` | One page as `text/markdown` (`format=md`, default) or `application/xhtml+xml` (`format=xhtml`) |

Every route accepts `?routing=:routing` for embedded documents.

* **Access control:** a caller without access to the project gets a **403**. An unknown document or an unset `artifactDir` gets a **404**.
* **Availability:** a type whose entry is not `complete` gets a **404**.
* **Pages** are 1-based. An out-of-range, non-numeric or missing page gets a **404**, and so does a format absent from disk. An unsupported `format` value gets a **400**.

## Task contract

A task **must**:

* record the `taskInput` of its run;
* write its pages and formats into a staging directory and swap it in whole, first, then its type's entry in `manifest.json` last, atomically and concurrency-safely, with `status: "complete"`;
* only touch its own type's entry;
* skip work when that entry is already `complete` with the same `taskInput`;
* declare its pagination: `page-%d.<ext>` with 1-based contiguous numbering for `filesystem`, or one `content.<ext>` plus per-page `[start, end)` offsets for `byteRanges`.

A task does not need to be byte-deterministic: the recorded `taskInput` is the provenance of the stored artifact.

A consumer **must** treat a missing or non-`complete` entry as *not found*, and never advertise a page beyond `pages.total`.

## JSON Schema

The schema below validates a `manifest.json`. Two rules cannot be expressed in JSON Schema and must be checked in code: byte ranges are contiguous, and `pages.total` equals the number of ranges.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Datashare artifact manifest",
  "type": "object",
  "properties": {
    "raw": {
      "allOf": [
        { "$ref": "#/$defs/entry" },
        {
          "if": { "properties": { "status": { "const": "complete" } } },
          "then": { "required": ["filename", "contentType"] }
        }
      ]
    }
  },
  "additionalProperties": { "$ref": "#/$defs/entry" },
  "$defs": {
    "entry": {
      "type": "object",
      "required": ["status", "taskInput"],
      "properties": {
        "status": { "enum": ["complete", "empty", "partial"] },
        "taskInput": { "type": "object" },
        "taskId": { "type": "string" },
        "pages": { "$ref": "#/$defs/pages" },
        "filename": { "type": "string" },
        "contentType": { "type": "string" },
        "label": { "type": "string" },
        "confidence": { "type": "number" }
      }
    },
    "pages": {
      "type": "object",
      "required": ["total"],
      "properties": {
        "total": { "type": "integer", "minimum": 0 },
        "pagination": {
          "oneOf": [
            { "$ref": "#/$defs/filesystemPagination" },
            { "$ref": "#/$defs/byteRangesPagination" }
          ]
        }
      },
      "additionalProperties": false
    },
    "filesystemPagination": {
      "type": "object",
      "required": ["type"],
      "properties": {
        "type": { "const": "filesystem" }
      },
      "additionalProperties": false
    },
    "byteRangesPagination": {
      "type": "object",
      "required": ["type", "ranges"],
      "properties": {
        "type": { "const": "byteRanges" },
        "ranges": {
          "type": "array",
          "items": {
            "type": "array",
            "prefixItems": [
              { "type": "integer", "minimum": 0 },
              { "type": "integer", "minimum": 0 }
            ],
            "minItems": 2,
            "maxItems": 2
          }
        }
      },
      "additionalProperties": false
    }
  }
}
```
