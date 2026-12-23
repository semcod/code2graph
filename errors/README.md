# Error Catalog — semcod/code2graph

Consumer error catalog required by the `wellmanifest/logs` standard for `semcod/code2graph`.

## Emitted Error Codes

`code2graph/models.py` and `code2graph/query.py` provide pure domain data models and in-memory graph query abstractions with no custom structured error codes emitted at this time.

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Per `wellmanifest/logs`, whenever `code2graph/` introduces a custom structured error code `{CODE}`, register it in the table above with a corresponding `errors/{CODE}.md` runbook.
