---
name: find-assets
description: Find, read, organize and share assets in a Freedam library. Use when the user asks for images, videos or documents from their DAM, asset library or Freedam workspace, wants images that look like another image, asks what a collection holds, or wants a link to send files to someone.
---

# Find, organize and share Freedam assets

The Freedam tools act as the signed-in user: results hold only the assets and collections that user may view.

Every asset has a GAID (Global Asset ID, such as `XX-YYYYMMDD-XXXXXXXXXXXX`). Other tools take GAIDs, so keep the GAIDs of the results you may reuse.

## Search

1. Call `search_assets`. Use the text query for what the user describes (subject, product, campaign words), and `filters` for constraints that are fields: file type, orientation, dates, workflow status, collection, metadata values. The tool description gives the filter fields and operators; read it before writing a filter.
2. When a filter needs the id of a vocabulary term, call `get_vocabularies` with `include_terms`. When it needs a collection, call `list_collections`.
3. Show a short list: title, type, GAID and the link of each asset. Say how many assets matched and offer to narrow the search when there are many.
4. Call `get_asset` for the details of one asset: metadata, files, rights, and the values the AI suggested that wait for a decision.

## Images that look like another image

Call `find_similar_assets` with exactly one source:

- `asset_id`: the GAID of a library asset.
- `url`: an image at a public address.
- `drop_id`: an image the user dropped on a Freedam page.

An image pasted in the chat or kept on the user's computer cannot be passed to a tool. Call `request_file_drop`, give the user its `drop_url`, ask them to drop the image there, and call `find_similar_assets` with the `drop_id` once they say it is done.

## Collections

- `list_collections` lists and searches collections; `include_collection_types` adds the collection types and their sections.
- `create_collection` creates an empty private collection. Without `collection_type_id` it is a personal collection: for a campaign or a shared library, pass the type's id.
- `add_to_collection` adds assets by GAID. If one GAID is not an asset the user may view, nothing is added.

## Share links

`create_share` creates a link that gives people outside the workspace access to an asset, a selection or a collection. Before calling it:

1. Tell the user what the link will expose and confirm the options they want: who may open it (`access_type`: anyone with the link, listed email addresses, a password, or private), the expiry date and the maximum download resolution. With listed email addresses, Freedam emails an invitation to each address: confirm the addresses with the user first.
2. When the files will be published or sent to a third party, check the use with `check_usage_rights` first (see the `check-brand-and-rights` skill).

## Rules

- Report what the tools returned. Do not describe an asset you have not read with `get_asset` or seen in a search result.
- A tool that refuses for lack of permission is the user's Freedam role speaking: say so, and do not try another route to the same change.
