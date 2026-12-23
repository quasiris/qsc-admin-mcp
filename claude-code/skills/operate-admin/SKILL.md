---
name: operate-admin
description: Operate QSC Admin via MCP. Use when listing, creating, updating, deleting, or inspecting QSC resources (searchapps, search configs, feeding, synonyms, tenants, and other Admin functionalities), and when uploading asset documents (PDF, DOCX, images etc.) or feeding search documents. Prefer the operation index; never invent Admin REST URLs.
---

# Operate QSC Admin

Use only the plugin MCP tools `search_tools`, `get_tool_schema`, and `execute` (namespaced `mcp__plugin_qsc-admin_qsc-admin__*`). Do not call Admin HTTP APIs directly, with one exception: uploading files (see "Files" below).

## Two kinds of documents — always say which one

| Term | What it is |
|------|------------|
| **asset documents (PDF, DOCX, images etc.)** | files: PDF, DOCX, PPTX, XLSX, TXT, MD, images, scans. QSC stores them as assets and extracts their text; each one becomes one search document. |
| **search documents** | JSON records in the search index (`QscFeedingDocument`: `header.id` + payload fields). What a search returns and what `feeding_bulk` / `searchapp_feed_data` take. |

When the user says "documents", decide which one they mean before calling any tool: files on disk
or in a folder are asset documents; rows, records, products or JSON objects are search documents.
Ask only if you really cannot tell. In your own replies use the full term, never a bare "documents".
The `document` argument of create/update operations is a third thing — the config JSON of a
resource — and is neither.

Read `operations.md` in this skill folder for the verb_noun index.

## Loop

1. If the intent matches a name in `operations.md`, skip `search_tools`.
2. For simple `list_*` / `get_*` with obvious args (`tenant`, and `code` for get), call `execute` directly.
3. For create / update / feeding / searchapp lifecycle, call `get_tool_schema` with that `name`, then `execute` with `name` and `arguments` matching the schema.
4. If the name is unknown, or `execute` fails with unknown operation / deny, call `search_tools`. An empty `query` lists what this caller may use.
5. Pass `tenant` on `execute` (or inside `arguments`) when the user names one.
6. When a call fails, follow the `Next:` line of the error. On a 5xx do not repeat the same call, do not switch to Admin REST URLs and do not work around it with other operations: check the arguments against `get_tool_schema` once, then report the error to the user.

The static index is not a permission grant. RBAC is enforced by the server.

## execute shape

```json
{
  "name": "list_searchapp",
  "arguments": { "tenant": "demo" }
}
```

Create/update usually need `document` — the resource's config JSON, not a search document (or `code`/`name` for a bare create). Config-set row ops need `code` plus item fields from the schema.

A SearchApp has no `create_searchapp` / `update_searchapp`. Create it with `searchapp_execute` and a full state (`documentSchema` of `get_tool_schema`); change it with `searchapp_diff` + `searchapp_apply` or `searchapp_execute`.

`searchapp_quick_start` saves nothing. It returns a **draft** state derived from example search documents (`config`: one or an array, with values in the real format, because field types are inferred from them) or from a file of them (`upload_id`: staged in service `searchapp-upload` under this code; only the first 1000 are read, and `warnings` of the draft say when the file has more). Check the draft — field `dataType`, `display`, `matchModes`; `textExtract` (+ `textExtractOcr` for scans) for asset documents — then pass it as `state` to `searchapp_execute` with the same code. Only after `searchapp_execute` does the app exist. A draft from `upload_id` does not feed the file: after `searchapp_execute`, feed it with `searchapp_upload_data` and the same `upload_id`.

How a field is searched is set in `fields[].matchModes`: one `{name, active, weight}` per mode (`exact`, `balanced`, `fuzzy`, `semantic`). One field can have several active modes, each with its own weight and index sub-field. The list replaces the stored modes of the field, so send all of them; a field with no active mode is not searched. An active mode other than `semantic` needs a weight above 0; non-string fields support only `exact`; an active custom mode needs its own index sub-field. To change a mode, edit that entry in the list and call `searchapp_execute`, which updates the index by itself. `searchMode`, `weight` and `semantic` of a field are the old model: they are ignored while `matchModes` is set, without any error, and will be removed. Do not change them.

SearchApp codes are lowercase (`test-data`, not `Test-Data`). Enum values in the state are lowercase, exactly as listed in `get_tool_schema` (`default`, `string`, `date`, `balanced`).

After every upload, feed or `searchapp_execute`, and after **any** error or timeout, call `searchapp_status` and check the search document count before you try again. An error does not mean nothing happened: the request may have been accepted and still be running, and repeating an upload feeds the data twice.

To check what search returns, call `search_search` with the SearchApp `code` and `q` (`*` for every search document; `total` in the result is the count).

The text extracted from asset documents (PDF, DOCX, images etc.) is stored in the nested field `assetChunks`: one entry per chunk with `text`, `page`, `chunk` and `headingPath`. Each chunk is searched on its own and has its own semantic vector. `textExtractChunking` in the SearchApp state sets how the text is split: `page_paragraph` (default), `page`, `sentence`, `recursive`, `structure` or `legacy`. `page_paragraph` keeps a page whole when it fits and splits a longer page at paragraphs, then sentences, into chunks close to the limit. The limit is the `textExtractChunkMaxChars` feeding variable or the `maxInputChars` of the vectorizer on `assetChunks.text`, whichever is smaller. `legacy` marks SearchApps from before chunking: their text stays in the flat field `assetMetaData` without chunks and without `_matches`. Leave `textExtractChunking` as it is unless the user asks to change it; switching from `legacy` to another strategy needs a new feeding run before the chunks are found. In a search result every search document carries its best matching chunks in `_matches.assetChunks`, best first, so an answer can quote the chunk and its page. You do not need `display: true` on `assetChunks` for that.

## Asset documents or search documents? Pick the path first

"Upload" means two different things. Choose by what the input *is*, not by where it is.

**A — Asset documents (PDF, DOCX, images etc.).** Stored as assets, text is extracted by QSC (OCR
for scans), one search document per file.

- stage under service `feeding-asset-upload`
- feed with `searchapp_upload_assets` (SearchApp code) or `feeding_upload_assets` (plain feeding code)
- `searchapp_upload_assets` is synchronous: pass at most 5 asset documents per call (`items`). For more
  than 5 into a SearchApp, start `searchapp_upload_assets_task_start` (same arguments) once; Admin feeds
  them in the background in up to 10 batches of at least 10. Poll `searchapp_upload_assets_task_status`
  about every 10 seconds until `running` is false, then read `lastExecutions[0].document`: `status`
  (`success` / `error` / `canceled`) and `reportData` with `failedCount` and `failedItems`. Re-feed only
  the failed asset documents. `searchapp_upload_assets_task_cancel` stops it; batches already fed stay.
  Only one task runs per SearchApp at a time (a second start fails with 409).
- requires text extract on the app (`textExtract`, plus `textExtractOcr` for scans); otherwise the
  call fails with `feeding.asset.assetsConfigMissing`
- one asset document = one search document; its id is `items[].document_id` or the file name, so
  re-uploading a name replaces just that search document

**B — Search documents (JSONL or a JSON array of objects).** No text extraction; the fields of the
records are the fields of the index.

- SearchApp, a file of search documents: stage under `searchapp-upload`, feed with `searchapp_upload_data`
- feeding pipeline, a JSONL file of search documents: stage under `feeding-datasource-jsonl`, feed with `feeding_upload_jsonl`
- only a few search documents and no file: `searchapp_feed_data` or `feeding_bulk` with them inline

`searchapp_upload_data` is a **full feed**: the file becomes the whole content of the app and every
search document missing from it is deleted. Use it to load or reload a complete data set, never to
append, and never on a code whose search documents came from asset documents.

It runs as a background task and returns at once, whatever the file size. Poll
`searchapp_upload_data_task_status` until `running` is false, then read `status` and `reportData` in
`lastExecutions[0].document`: counts, the first 20 rejected search documents and `message` for a
failure. A rejected search document cancels the upload and the previous search documents stay.
If `reportData.uploadId` is not yours, that report belongs to an earlier upload: poll again for up to a minute.

## Mistakes to avoid

- Reading a PDF/DOCX yourself and feeding its text as a search document. Stage the asset document and let QSC extract it.
- Putting base64 or file contents into `feeding_bulk`, `searchapp_feed_data` or any other argument.
- Staging asset documents under `searchapp-upload`, or a JSONL of search documents under `feeding-asset-upload`.
- Calling `searchapp_upload_data` to add a few search documents — it deletes everything that is not in the file.
- Feeding asset documents to an app without `textExtract` — turn it on first (`searchapp_diff` / `searchapp_execute`).
- Feeding more than 5 asset documents in one `searchapp_upload_assets` call — use `searchapp_upload_assets_task_start`.
- Treating a quick-start draft as a created SearchApp — it is saved only by `searchapp_execute`.
- Retrying an upload after an error without checking `searchapp_status` first — the first call may have worked.
- Calling the task start again while a task runs, or reporting asset documents as searchable as soon as the task ends — text extraction and indexing follow; check `searchapp_status` and search.

## SearchApp datasourceType: default vs file

The draft of `searchapp_quick_start` is always `default`. The value is part of the state in
`searchapp_execute` / `searchapp_diff`.

| | `default` (push) | `file` |
|---|---|---|
| search documents come from | the feeding queue, pushed one by one | one data file kept for the app |
| `searchapp_feed_data` | allowed | rejected: "Feed data operations are only allowed for searchapp configurations with datasourceType 'default'" |
| `searchapp_upload_data` | converts to JSONL and full-feeds through bulk | stores the file as the app's data asset and schedules the file pipeline job |
| `searchapp_upload_assets` | works | works — the asset path ignores datasourceType |

`feeding_bulk` does not check `datasourceType`; on a `file` app use `searchapp_upload_data` so the
app's data file stays the source of truth.

`datasourceType` only decides how search documents get in. Asset documents always go the asset path
of **A**.

## Files: how to stage and feed them

Never read a file to pass its contents through MCP — no `file`, `file_base64`, no pasted text. Files are staged in Admin's temporary-file storage first and then referenced by `upload_id`:

1. `execute` `temporary_file_how_to_upload` with the `service` of that path and `code` (the feeding code, or the SearchApp code). It returns the upload URL, a short-lived upload token (`X-QSC-Upload-Token`, valid one hour, only for that tenant, service and code) and ready curl / python commands that already contain the token. You never need the API key or access token of the MCP session.
2. Run one of those commands yourself (shell or python) to upload the local files, **at most 50 files per request**: send the first batch, take `uploadId` from the response and add the other batches to the same upload with `?uploadId=<uploadId>`. Do not print the token in chat.
   Staged names are file names without folders. To keep a folder path, pass it as `items[].document_id` when feeding asset documents; files with the same name in different folders go into separate uploads.
3. `execute` the tool that matches the path you picked above, with `code` and `upload_id`: asset documents → `searchapp_upload_assets` (up to 5) or `searchapp_upload_assets_task_start` (more than 5) / `feeding_upload_assets`; a SearchApp file of search documents → `searchapp_upload_data`; a pipeline JSONL of search documents → `feeding_upload_jsonl`.
4. `temporary_file_list` shows staged uploads if you lose the id. Uploads expire after one day.

If you cannot run commands at all, use `browser_upload_url` from the same tool: send that link to the user, they sign in to QSC Admin and drop the files on the prefilled Temporary files page. When they say it is done, call `temporary_file_list` with `service` and `code` and take the newest `upload_id`.

Example:

```bash
curl -H 'X-QSC-Upload-Token: <token from how_to_upload>' -F 'files=@catalog.pdf' -F 'files=@manual.docx' \
  'https://qsc.quasiris.de/api/v1/temporary-file/demo/feeding-asset-upload/manuals'
# {"uploadId":"6f1c2c1e-9d2f-4c7a-8a7e-2d1f0b3c4d5e","files":[...]}
```

```json
{ "name": "feeding_upload_assets", "arguments": { "code": "manuals", "upload_id": "6f1c2c1e-9d2f-4c7a-8a7e-2d1f0b3c4d5e" } }
```
