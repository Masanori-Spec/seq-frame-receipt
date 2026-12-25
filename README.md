# SeqFrameReceipt v1.0

[配布ZIPをダウンロード](./SeqFrameReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Free, offline, dependency-free review and recovery CLI for bounded RFC 7464 JSON text sequences. It does not guess missing data or silently reinterpret a damaged record. The original stays untouched.

## Why this exists

An append-only warehouse export, equipment log or batch handoff may contain a partial write. A consumer might continue after damage, output multiple values from one record separator interval, or change data while decoding. Merely obtaining valid JSON or a zero exit status is not proof that the original physical record mapping survived.

RFC 7464 defines a UTF-8 RS-delimited parser framing profile and a stricter RS + JSON text + LF encoder framing. Its section 2.4 requires dropping potentially truncated top-level numbers, true, false and null when they lack trailing whitespace; a closed object/array/string is self-delimiting. Section 3 discusses divergent incremental parsing. We do not conclude that an otherwise valid frame was historically complete.

jq 1.7's documented --seq option is a useful recovering parser. Our actual synthetic probes show that it emits two values from one RS interval containing a quoted string followed by another JSON number, replaces invalid UTF-8 inside a string, collapses a duplicate key, and ignores prefixes/extra RS in the tested cases. Those were warning-free. It warns/drops the undelimited number. In the tested build, at EOF without trailing whitespace it silently emits true, false and null, whereas an RS immediately after these literals causes a truncation warning. The pinned parser source distinguishes the final numeric test from the RS-boundary check. Our policy holds these EOF literals too. Even an empty sequence (which the encoder format permits) gives a warning in this jq build. This is not a claim about every jq version or all competing tools.

SeqFrameReceipt adds an explicit, digest-bound physical interval map, one strict complete text per retained interval, lossless preservation of already-clean bytes, selected framing-only correction, independently supplied replacements, explicit quarantine and byte-exact reverse reconstruction. It intentionally does not mimic jq's recovery policy.

Sources:
- RFC 7464 sections 2.1–2.4 and 3: https://www.rfc-editor.org/rfc/rfc7464
- RFC 8259 sections 2–8: https://www.rfc-editor.org/rfc/rfc8259
- jq 1.7 official manual, Invoking jq / --seq: https://jqlang.org/manual/v1.7/#invoking-jq
- jq 1.7 public implementation, parser: https://github.com/jqlang/jq/blob/jq-1.7/src/jv_parse.c

## Run

Python 3.12+ (standard library only). No installation or network.

    python seqframe.py scan examples/rs_runs/input.jsonseq > inventory.json
    python seqframe.py apply examples/rs_runs/input.jsonseq examples/rs_runs/decisions.json reviewed
    python seqframe.py undo reviewed/clean.jsonseq reviewed/receipt.json original-restored.jsonseq

The last file equals the input byte for byte. Choose new paths: apply refuses to overwrite an existing directory, undo uses exclusive output creation. The example decisions are intentionally explicit. Never apply an example decision file to a different input.

Scan writes metadata JSON to standard output: source hash/size, 1-based row number, zero-based half-open byte interval, interval hash, RS count, detected value kind, status and issue codes. A row identifies physical bytes, not an assumed logical event ID. Adjacent RS bytes are grouped with the following non-RS bytes; unframed prefix and final bare RS run are separate rows. A literal U+001E inside JSON must be escaped; a raw byte RS is always a physical delimiter.

Statuses:
- clean: one RS, a complete strict-policy JSON text, final LF. Kept exactly, no edit allowed.
- frameable: complete strict-policy value with extra RS and/or missing final LF; append only LF if needed and collapse the RS run to one, with explicit permission. For a top-level number/boolean/null, original trailing JSON whitespace must already exist. Never add a canary to a potentially truncated scalar.
- hold: invalid/ambiguous text, non-whitespace after the first value, duplicate member, invalid UTF-8, unpaired surrogate, BOM, empty text, unframed prefix, bare terminal RS run, limit, or possible truncation. No framing-only correction.

Prepare decisions JSON from the inventory. Format:

    {
      "format": "seqframe.decisions",
      "version": 1,
      "source_sha256": "<64 hex from scan>",
      "actions": [
        {"row": 3, "sha256": "<row 3 hash>", "action": "frame"},
        {"row": 4, "sha256": "<row 4 hash>", "action": "quarantine"},
        {"row": 6, "sha256": "<row 6 hash>", "action": "replace",
         "replacement_b64": "MTIzNA=="}
      ]
    }

Only include non-clean rows. All such rows must be explicitly resolved; stale hashes, incorrect types, unknown rows, repeated rows or unapproved anomalies cause refusal. Action replace requires an existing framed nonempty body, plus a base64-encoded *independently known complete* JSON text. The example string is bytes for 1234. No raw RS, malformed, ambiguous, or duplicate-key text is allowed. A replacement's supplied complete value is framed with one RS and trailing LF; the operator, not this tool, provides completion evidence. Quarantine removes approved bytes from the **new copy** only, including unframed or terminal ranges. It does not delete the source. Quarantining everything creates a valid empty sequence.

Apply status 0 creates a new directory with clean.jsonseq and receipt.json, plus standard-output summary. Status 2 with unresolved rows yields an inventory and those row IDs, with no directory. Malformed/unsafe controls or I/O errors produce a short refusal on standard error; no existing output is overwritten. A write error during new-directory creation attempts to clean only newly created outputs; abrupt process termination may leave a partial destination.

The receipt records all old/new half-open ranges and hashes (zero output length for quarantine), escrow of each changed original range in canonical base64, normalized row-order decisions, and complete source/output digests. Undo checks range order, every hash and byte count, reconstructs original, and reruns the original decisions to verify the exact receipt and output. It does not rely on a trusted extension, file name, or modification time. Digests provide consistency checks, not signatures or authenticity. The receipt contains original altered bytes and replacement text; treat it as sensitive whenever the input is sensitive. This bundle and every included test are synthetic and contain no personal or secret data.

## Limits and nonclaims

One file <=8 MiB, <=5,000 physical rows, <=1 MiB per text (including original whitespace), depth <=64, JSON controls <=32 MiB. A body at the size limit needing LF is held. Unsupported deep/large text can only be explicitly replaced with a within-limit independently known text or quarantined, not recovered automatically. Root values may be any JSON type. Duplicate keys and unpaired surrogate code units are deliberately rejected for interoperability, stricter than allowable grammar or some parsers' behavior. No floating-point conversion/re-encoding of JSON text: number lexemes and nonedited formatting survive, including values outside binary64. Downstream consumers can still round or impose limits; this is framing, not semantic numeric interoperability. UTF-8 BOMs, invalid UTF-8, multiple values in one interval, and raw garbage are not auto-fixed. No streaming files beyond the bound, no compressed formats, NDJSON conversion, damaged-record truth reconstruction, log authentication, or concurrent/live file support. A record accepted now may have been altered before receipt creation. Local files only; never feed real private logs into shared services.

## Verification

    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

Move examples aside before regenerating; the fixture script intentionally refuses existing case directories. Verification requires already-installed jq 1.7 and Node.js (tested v24.24.0). The primary application does not require them. Tests use hand-authored independent physical partition and recursive grammar, plus actual jq --seq -M -c . and actual Node JSON.parse on retained bodies. Native jq receives raw malformed synthetic cases as well. It is not used to define original record cardinality or byte identity. The included reports record 525 sequences, 1,613 physical rows, 393 unchanged rows, 171 framing operations, 680 independent replacements, 369 quarantines, 478 incomplete decisions held and 525 exact reverse reconstructions in each of Python 3.12.16 and 3.13.5. 1,244 output values were independently parsed by both jq and Node per runtime. Blank-output warning, raw native parse discrepancies and strict-policy counts are reported separately. Additional negative/boundary tests exercise real public CLI, stale decisions, receipt alterations, missing paths and existing outputs. Eighteen synthetic example folders reproduce their reports through the real CLI. No real production corpus, Windows/macOS run, third-party consumer conformance or throughput benchmark.

MIT license. No affiliation with IETF or jq.
