# Five document parsing workflows

The [offline citation explorer](index.html) computes offsets and overlapping chunks for synthetic text. It performs no OCR. For real parsing, install the [SDK](../../README.md#install) and check the [provider matrix](../../PROVIDERS.md).

## 1. Keep search results traceable after re-chunking

In the explorer set chunk size to 56 and overlap to 16. Select chunk 3. Its start is 80 UTF-16 units. Reduce overlap to zero and the start becomes 112. Compare the highlighted source blocks. In a search index store each chunk's document identity, offsets and `citationIds`. Rebuild those associations whenever chunk boundaries change.

## 2. Highlight a quotation in the original normalized text

For each citation returned by the gateway, verify that its offsets reproduce the quote. In JavaScript, given a parsed result:

```js
const doc = result.primary
for (const citation of doc.citations) {
  if (doc.text.slice(citation.start, citation.end) !== citation.quote) {
    throw new Error('Quotation offset mismatch')
  }
}
```

Render only the location metadata supplied. A matching quotation locates the text. Independent evidence is required to verify its factual content. For Python, use the [UTF-16 guidance](../../python/README.md).

## 3. Extract a native spreadsheet chart

Install the Node and Python candidate packages. For a trusted synthetic spreadsheet containing a chart, run:

```sh
ocr-gateway parse --file sample.xlsx --local --providers local
```

Inspect the chart blocks and compare the cached series with the [native chart contract](../native-ooxml-charts.md). Flag unverified freshness and missing values. The parser does not recalculate formulas or inspect a rendered chart.

## 4. Separate scanned PDFs from native text

Use the [local Python setup](../../python/README.md) with two controlled fixtures, one containing selectable text and one containing a scan. Inspect results and errors separately. Native extraction requires the relevant PDF dependency. Recognition of image content also requires the configured OCR tooling. Keep unavailable tooling visible instead of reporting an empty document as a successful read.

## 5. Investigate conflicting readings from two providers

Use an authorized backend with two enabled, compatible providers and a non-sensitive fixture. Retain the separate documents under `results`. Compare the disputed token and each document's own citation span. `primary` follows successful routing order. Escalate unresolved discrepancies for human review before storing a final value. Hosted calls may incur charges.
