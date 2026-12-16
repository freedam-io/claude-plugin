---
name: check-brand-and-rights
description: Check content against a brand's rules and check whether an asset may be used, with Freedam. Use when the user asks whether a visual, a document or a text is on brand, asks for the brand colors, logos or typefaces, asks what the brand guide says, or asks whether an image or video may be published, shared, downloaded or modified on a channel, in a country or at a date.
---

# Brand rules and usage rights in Freedam

## Read the brand guide

- `search_brand_guide` finds a word or phrase in the published guide and returns the chapter, section, an excerpt and the section's URL.
- `get_brand_guide` returns the guide. A long guide comes in pages: pass `next_cursor` back as `cursor` until it is null. Pass `chapter` to read one chapter.
- `get_brand_tokens` returns the palettes (HEX, RGB, CMYK, Pantone), the logos with their use notes and minimum sizes, and the typefaces.

Quote the guide with the link of the section. When the guide does not cover a question, say that it does not; do not answer from general design practice as if it were the brand's rule.

## Check content against the brand rules

`check_content` gives an advisory check. Give it exactly one source:

- `asset_id`: a library asset.
- `url`: a file at a public address.
- `drop_id`: a file the user dropped on a Freedam page.

For a file the user has on their computer or pasted in the chat, call `request_file_drop`, give the user its `drop_url`, ask them to drop the file there, then call `check_content` with the `drop_id` once they say it is done. Dropped files stay outside the library and are deleted when the drop expires, one hour after it opens.

Report each finding with the rule it comes from. The check is advisory: present it as findings for a person to review, not as an approval or a refusal.

## Check usage rights

`check_usage_rights` answers whether an asset's rights policy allows a use: download, share, publish, distribute or modify, on a channel, in a territory or a country, at a date. It runs the evaluation Freedam runs for downloads, shares and publications.

1. Get the missing facts from the user before calling: which use, which channel, where, when.
2. Report `allowed` with the `reasons`.
3. Report every duty: a duty is a condition the use must meet, such as a credit line or a watermark.
4. For a credit, give the `line` the tool returns. When the tool says the creator or the copyright is missing, tell the user it is missing. Never write a credit line yourself.

An answer of this tool is the rights policy recorded in Freedam. It is not legal advice, and it is only as complete as the rights recorded on the asset: say so when the user is about to rely on it for a publication.

## Edit the brand guide

`update_brand_guide_draft` edits the draft, for users who may edit the guide. Nothing is published: an editor publishes from the brand guide overview in Freedam. Read the draft first with `get_brand_guide` and `source` set to `draft`, and pass the revision it returned.
