---
name: add-assets
description: Add files to a Freedam library and complete their metadata. Use when the user wants to upload files to their DAM, import images or documents from URLs, import YouTube videos, follow an import, tag or describe assets, review the keywords and texts the AI suggested, or change the workflow status of assets.
---

# Add assets to Freedam and complete their metadata

## Choose how the files arrive

| The files are | Tool |
|---|---|
| On the user's computer, or pasted in the chat | `upload_assets` |
| At public http(s) addresses | `import_files_from_urls` |
| A YouTube video, playlist or channel | `import_youtube_videos` |

Before any of them, find where the files go: `list_collections` with `include_collection_types` gives collection ids and section ids, and `get_vocabularies` with `include_asset_classes` gives asset class ids.

### Files on the user's computer

`upload_assets` creates an upload batch and sends no file. Give the user the `upload_url` of the answer: a Freedam page where they sign in and drop the files. The page closes at `closes_at`; tell the user when.

### Files at public addresses

`import_files_from_urls` takes up to 100 files per call, each with a title, a description and metadata. Files whose bytes are already in the library are not imported again: they come back as `duplicate` with the existing GAID. A file that only looks like an existing asset is imported, and its item carries `similar_to`: report those to the user.

### YouTube

`import_youtube_videos` creates one asset per video. These assets have no file: they play from YouTube, can be searched, tagged and shared, and cannot be downloaded. Tell the user before importing.

## Follow an import

Imports and bulk updates run in the background and return an operation id. Call `get_operation_status` with it when the user asks, or once before reporting the result. Do not call it in a loop. Report the created GAIDs, the duplicates and the failures with their reasons.

## Review what the AI suggested

Freedam suggests keywords, descriptions, alt texts, titles and vocabulary terms on new assets, and they wait for a decision.

1. `list_suggestions` lists them for a list of GAIDs, for an upload batch, or for the user's uploads of the last 30 days.
2. Show the suggestions grouped the way the user will decide them, with their confidence band.
3. `review_suggestions` accepts, rejects or removes them. Apply only the decisions the user gave. Do not accept suggestions in bulk because they look right.

## Edit metadata

- `update_asset_metadata` changes one asset: title, description, alt text, keywords, custom metadata fields, workflow status. A vocabulary field takes the term id: find it with `get_vocabularies`.
- `bulk_update` applies the same change to several assets and returns an operation.

Before a bulk update, state the change and the number of assets it touches, and wait for the user's confirmation. A workflow status moves one step at a time: when a status is refused, the answer lists the statuses the workflow allows from the current one.
