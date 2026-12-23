# Admin operation index

Hyphens in functionality ids become underscores (`text-extract` → `list_text_extract`).

CRUD on every resource: `list_*`, `get_*`, `create_*`, `update_*`, `delete_*`.
Config-sets also: `search_*_items`, `create_*_row`, `delete_*_row`.

Typical args: `tenant`; `code` for get/update/delete; `document` (the resource config JSON, not a search document) for create/update. Fetch schemas with `get_tool_schema` before writes.

## Config

| Resource | Slug | Extra |
|----------|------|-------|
| Search App | `searchapp` | lifecycle below; no `create_searchapp` / `update_searchapp` — create with `searchapp_execute` (`searchapp_quick_start` only returns a draft for it) |
| Search | `search` | `search_search` (search documents via qsc-search) |
| Category | `category` | |
| Config | `config` | |
| Assets | `assets` | |
| Monitoring | `monitoring` | |
| Text Extract | `text_extract` | |
| Alias | `alias` | |
| Export/Import | `expimp` | |
| User | `user` | |
| ID Mapping | `id_mapping` | |
| Tenant | `tenant` | |
| Role | `role` | |
| Analyzer | `analyzer` | |
| Facet | `facet` | |
| Suggest | `suggest` | |
| Vectorizer | `vectorizer` | |
| Security | `security` | |
| Email | `email` | |
| Feeding | `feeding` | runtime below |
| Index Storage | `index_storage` | |
| Schedule | `schedule` | |
| API Testing | `api_testing` | |
| Widget | `widget` | |
| Chat | `chat` | |
| AI Model | `ai_model` | |
| Owner Management | `owner_management` | |
| Component Config Manager | `component_config_manager` | |

## Config-sets

| Resource | Slug |
|----------|------|
| Synonym | `synonym` |
| Redirect | `redirect` |
| Generic List | `list` |
| Content | `content` |
| Dictionary | `dictionary` |
| Curator | `curator` |
| Query Rule | `query_rule` |
| Judgement | `judgement` |
| QA Testing | `qa_testing` |
| Short URL | `short_url` |
| Web Monitoring | `web_monitoring` |

## SearchApp extras

| Name | Purpose |
|------|---------|
| `searchapp_status` | Feeding job progress and search document count; call after every upload, feed or `searchapp_execute` and after any error |
| `searchapp_run_job` | Schedule feeding |
| `searchapp_diff` | Diff a proposed state |
| `searchapp_apply` | Apply a diff |
| `searchapp_execute` | Create or replace a SearchApp with a full state |
| `searchapp_copy` | Copy to a new code |
| `searchapp_reset_fields` | Reset fields |
| `searchapp_feed_data` | Example search documents, or POST a few search documents |
| `searchapp_upload_data` | Start a background task that feeds a staged data file (`upload_id`, optional `name`) |
| `searchapp_upload_data_task_status` | Progress and result of that task: `running`, `processed`/`total`, `lastExecutions` with the counts and rejected search documents |
| `searchapp_upload_data_task_cancel` | Cancel that task; the previous search documents stay |
| `searchapp_upload_assets` | Feed up to 5 staged asset documents (PDF, DOCX, images etc.) for text extract in one synchronous call (`upload_id`, optional `items`) |
| `searchapp_upload_assets_task_start` | Start a background task that feeds more than 5 staged asset documents in up to 10 batches (same arguments as `searchapp_upload_assets`) |
| `searchapp_upload_assets_task_status` | Progress of the asset upload task: `running`, `processed`/`total`, failed asset documents, `lastExecutions` |
| `searchapp_upload_assets_task_cancel` | Cancel the asset upload task; batches already fed stay |
| `searchapp_quick_start` | Draft state from example search documents or a staged file of them (`upload_id`); saves nothing — pass it to `searchapp_execute` |

## Feeding extras

| Name | Purpose |
|------|---------|
| `feeding_bulk` | Bulk add / update / delete search documents |
| `feeding_upload_jsonl` | Feed a staged JSONL file (`upload_id`, optional `name`) |
| `feeding_upload_assets` | Feed staged asset documents (PDF, DOCX, images etc.) for text extract (`upload_id`, optional `items`) |
| `feeding_fullfeed` | `action`: start / end / cancel |
| `feeding_progress` | Job progress (one code or whole tenant) |
| `feeding_purge` | Purge queue or history |
| `feeding_search` | Search queue or history |
| `feeding_suggest` | Suggest in queue or history |
| `feeding_get_item` | Get queue or history row |
| `feeding_delete_item` | Delete queue or history row |
| `feeding_ignore` | Ignore or rollback ignore |
| `feeding_refeed` | History refeed (`mode`: id / doc_id / after_id / after_doc_id) |
| `feeding_get_history_payload` | History payload by search document id |
| `feeding_switch_state` | Switch queue state |
| `feeding_state_detail` | Queue state details |

## Which upload for which file

| I have | Stage under | Feed with |
|--------|-------------|-----------|
| asset documents (PDF, DOCX, PPTX, XLSX, TXT, MD, images, scans) | `feeding-asset-upload` | `searchapp_upload_assets` (SearchApp, up to 5) or `searchapp_upload_assets_task_start` (SearchApp, more than 5) / `feeding_upload_assets` (feeding code) |
| one JSONL / JSON file of search documents for a SearchApp | `searchapp-upload` | `searchapp_upload_data` — full feed, replaces every search document of the app |
| one JSONL file of search documents for a feeding pipeline | `feeding-datasource-jsonl` | `feeding_upload_jsonl` |
| a few search documents, no file | — | `searchapp_feed_data` (only with `datasourceType` `default`) / `feeding_bulk` |

Asset documents need text extract enabled on the app. See the "Asset documents or search
documents?" section of SKILL.md.

## Temporary files (staging for uploads)

Files are uploaded with curl / python to `POST {admin}/api/v1/temporary-file/{tenant}/{service}/{code}` (multipart part `files`, repeatable, at most 50 files per request; `/zip` for a zip with files in its root; `?uploadId=` to add further batches to an existing upload). `code` is the feeding code, or the SearchApp code for `searchapp-upload`. See the "Files" section of SKILL.md.

| Service | Files | Feed with |
|---------|-------|-----------|
| `feeding-datasource-jsonl` | one JSONL file of search documents | `feeding_upload_jsonl` |
| `feeding-asset-upload` | asset documents (PDF, DOCX, images etc.) for text extract | `feeding_upload_assets`, `searchapp_upload_assets`, `searchapp_upload_assets_task_start` |
| `searchapp-upload` | one SearchApp file of search documents (JSONL, JSON, generic JSON array) | `searchapp_upload_data` |

| Name | Purpose |
|------|---------|
| `temporary_file_how_to_upload` | Upload URL, short-lived upload token and curl / python examples for this tenant |
| `temporary_file_list` | Staged uploads (`service`, `code`, `upload_id` filters) |
| `temporary_file_delete` | Delete `names` from an upload |
