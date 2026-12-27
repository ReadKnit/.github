<p align="center">
  <img src="./assets/ecosystem.png" width="100%" alt="ReadKnit ecosystem: the Rust engine converts selected web pages into structured books. Chrome uses WebAssembly for offline reading; the native rknit CLI and MCP server support automation; js-plugins extends browser exports.">
</p>

ReadKnit is an open-source, local-first ecosystem for making the web **portable, searchable, and useful beyond the browser**.

One website. One offline book. Choose the pages you need and arrange them in reading order; then read, automate, or build on the result.

## Choose your starting point

| I want to… | Start here |
| --- | --- |
| **Read** — save a guide, documentation site, or tutorial series as a searchable offline book. | [**ReadKnit for Chrome**](https://github.com/ReadKnit/chrome-extension) · [Install extension](https://chromewebstore.google.com/detail/readknit/lolkopbghkjcggephkamfajofdjadogg) |
| **Automate** — retrieve and export structured books from a terminal or use an MCP-compatible assistant with material I choose to share. | [**rknit**](https://github.com/ReadKnit/rknit) · [Command-line & MCP docs](https://github.com/ReadKnit/rknit/blob/main/rknit/README.md) |
| **Extend** — create an export format, improve a plugin, or adapt the material to another tool. | [**js-plugins**](https://github.com/ReadKnit/js-plugins) · [Plugin guide](https://github.com/ReadKnit/js-plugins#a-plugin) |

## Built on a common foundation

The [ReadKnit Rust engine](https://github.com/ReadKnit/rknit) provides the shared content model, extraction, table-of-contents discovery, and export logic. The Chrome extension uses its WebAssembly bindings; the CLI uses the native engine. The separate JavaScript plugin project makes browser export formats extensible.

This separation gives each experience a clear purpose while keeping the same principles at the center: **the user chooses the content, the library stays local by default, and the result works outside ReadKnit.**

## Build with us

- [Browser and reading experience](https://github.com/ReadKnit/chrome-extension/blob/main/CONTRIBUTIONS.md) — JavaScript, UI, page selection, library, accessibility, and tests.
- [Core engine and clients](https://github.com/ReadKnit/rknit) — Rust, content extraction, storage, native CLI, MCP, and WebAssembly.
- [Exports and integrations](https://github.com/ReadKnit/js-plugins) — export plugins and shared utilities.

If you discover a missing chapter or incorrect reading order, report the public URL, what you expected, and whether you could fix the selection in the extension popup. [Report a browser issue](https://github.com/ReadKnit/chrome-extension/issues).

---

**Free and open source · MIT licensed · No account or ReadKnit-operated library server**  
[Privacy policy](https://github.com/ReadKnit/chrome-extension/blob/main/PRIVACY.md) · [All repositories](https://github.com/orgs/ReadKnit/repositories)
