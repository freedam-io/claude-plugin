<img src=".claude-plugin/icon.png" width="96" height="96" alt="Freedam logo">

# Freedam plugin for Claude

[Freedam](https://freedam.io) is a digital asset management system: a library of images, videos and documents with metadata, collections, usage rights, a brand guide and share links.

This plugin connects Claude to your Freedam workspace and adds four skills that tell Claude how to use it:

| Skill | What it covers |
|---|---|
| `find-assets` | Search the library, find images that look like another image, read an asset, browse collections, create a share link |
| `check-brand-and-rights` | Check a file or an asset against the brand rules, check whether a use is allowed by an asset's rights policy, read the brand guide and the brand tokens |
| `add-assets` | Open an upload page, import files from URLs or from YouTube, follow the import, review the values the AI suggested, edit metadata |
| `configure-workspace` | Read the workspace configuration and propose changes in a plan that an administrator approves in Freedam |

## What the plugin contains

- `.mcp.json` declares one remote MCP server, `https://freedam.io/mcp` (Streamable HTTP).
- `skills/` holds four Markdown files with instructions for Claude.

The plugin has no hooks, no scripts and no local program. It runs nothing on your computer and sends nothing anywhere except the tool calls Claude makes to `https://freedam.io/mcp`.

## Sign-in and permissions

The first time Claude uses the connection, Freedam opens its sign-in page (OAuth). You sign in with your Freedam account and choose the workspace. The same address serves every workspace.

Claude then acts as you: it sees the assets and collections you may see and can change only what your Freedam role lets you change. Workspace configuration changes are never applied by Claude: it records them in a plan, and an administrator approves or rejects the plan in Freedam.

Files you ask Claude to check or to find look-alikes for are dropped on a Freedam page in your browser, not sent through the chat. Those files stay outside the library and are deleted one hour after the drop page opens.

## Requirements

A Freedam account. Every plan includes the MCP connection, the free plan too: sign up at https://freedam.io.

## Example requests

- "Find the product photos of the spring campaign that are approved and landscape."
- "Can we use this photo in a paid ad in Germany next March?"
- "Check this banner against our brand rules."
- "Import these twelve image URLs into the Press collection."
- "Add a Region vocabulary with EMEA, AMER and APAC, and a field for it on images."

## Links

- Documentation: https://freedam.io/developers/mcp
- Privacy policy: https://freedam.io/privacy
- Terms: https://freedam.io/terms
- Support: https://freedam.io/contact

## License

MIT, see [LICENSE](LICENSE). The license covers the files of this plugin, not the Freedam service.
