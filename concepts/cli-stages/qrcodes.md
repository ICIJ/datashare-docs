---
description: >-
  The QRCODES stage decodes the QR codes of images already indexed and adds
  their values to the document text, without a reindex.
---

# QRCODES

QRCODES pops document ids from its queue, decodes the QR codes, Data Matrix, Aztec and PDF417 codes found in each image document, and adds their values to the document's text. It is meant for projects indexed without `--qrCodes`: you get the values without indexing the whole corpus again.

```bash
datashare stage run \
  --stages ENQUEUEIDX,QRCODES \
  --defaultProject my-project \
  --searchQuery 'contentType:image* AND NOT _exists_:metadata.tika_metadata_qr_codes' \
  --elasticsearchAddress http://elasticsearch:9200 \
  --queueType REDIS \
  --redisAddress redis://redis:6379
```

This stage is available from Datashare 21.29.0.

## Input and output

| | |
| --- | --- |
| Reads | `<queueName>:qrcodes`, documents from Elasticsearch, and the image files from disk or from the artifact cache |
| Writes | the `content` and `metadata.tika_metadata_qr_codes` fields of each image, in Elasticsearch |
| Distributable | **Yes.** Several machines can drain the same queue |

## What it adds to a document

For each value found in an image, one line is appended to the document's text:

```
QR code: https://example.org/invoice/1234
```

The values are also stored as a list in `metadata.tika_metadata_qr_codes`. Both are searchable. The field also has a `keyword` subfield for exact matches.

```
"QR code: https://example.org"
metadata.tika_metadata_qr_codes:"example.org"
```

An image without any code gets an empty list, so the next run knows it was already decoded.

## Options that affect it

| Option | Default | Effect |
| ------ | ------- | ------ |
| `-P, --defaultProject` | `local-datashare` | The index to read and update. The stage refuses to start when the project has no index. |
| `--searchQuery` | none | Restricts what `ENQUEUEIDX` enqueues. Without it, every document of the index is enqueued. |
| `--artifactDir` | none | When set, attachments are read from the [artifact](artifact.md) cache, and cached there when they are not yet. |
| `--parallelism` | **1** | Number of workers. As for ARTIFACT, the default is not the core count. |

## Execution details

* **Only images are decoded.** A document whose content type does not start with `image/` is left unchanged, so enqueuing the whole index works, it is only slower. The search query above keeps the queue to the images still to decode.
* **Reruns are cheap.** An image that already has the `metadata.tika_metadata_qr_codes` field is skipped, whether it had codes or not. The same line is never added twice.
* **Older indexes are updated.** At start, the stage adds the `tika_metadata_qr_codes` mapping to an index created before Datashare 21.29.0. When that fails, for instance on a read-only index, it logs a warning and keeps the existing mapping.
* **Files on disk are read again.** An image found on disk is read from the path recorded at indexing, so the files must still be there. An image attached to another file (an email, an archive) is read from the artifact cache when `--artifactDir` holds it. Otherwise its parent file is parsed until the image is found.
* **A missing file is a failure, not an empty result.** An image that cannot be read is not marked as decoded, so a rerun tries it again.

## Decoding QR codes during indexing instead

The INDEX stage decodes the codes as it parses when you pass `--qrCodes true`:

```bash
datashare stage run --stages SCAN,INDEX \
  --qrCodes true \
  ...
```

It is off by default. It also reads the codes in images embedded in PDFs, even with `--ocr false`, and adds their values to the text of the PDF itself. With a `--ocrStrategy` that renders PDF pages, the codes are read on the rendered pages: every page with `OCR_AND_TEXT_EXTRACTION` and `OCR_ONLY`, only the pages it renders with `AUTO`.

The QRCODES stage only decodes image documents. It does not read the images inside a PDF.

## See also

* [Scenario 10: backfills on an existing index](../../server-mode/indexing/scenarios.md#scenario-10-backfills-on-an-existing-index)
* [ENQUEUEIDX](enqueueidx.md), which feeds this stage.
* [INDEX](index.md), to decode the codes while indexing.
