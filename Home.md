# MaccyPlus Plugins Wiki

Welcome to the official MaccyPlus plugin marketplace wiki. This is the companion wiki for the [MaccyPlus-Plugins](https://github.com/roypadina/MaccyPlus-Plugins) repository.

---

## What is MaccyPlus?

[MaccyPlus](https://github.com/roypadina/maccyplus) is a macOS clipboard manager. The plugin system lets you add custom conditions and actions that fire when you copy or paste.

---

## What is a plugin?

A plugin is a folder containing one `plugin.json` (and optionally one or more `.js` files). The manifest declares a list of **providers**:

- **Conditions** — inspect a clipboard entry and return `true`/`false`.
- **Actions** — receive the clipboard text and return a modified string.

Providers use one of two engines: `declarative` (pure JSON) or `javascript` (sandboxed JavaScriptCore).

---

## Navigation

| Page | Description |
|---|---|
| [Building Plugins](./Building-Plugins) | Getting started — quickstart examples, install flow |
| [Manifest Reference](./Manifest-Reference) | Every field in `plugin.json`, with constraints |
| [Declarative Plugins](./Declarative-Plugins) | All transform ops and predicate tree nodes |
| [JavaScript Plugins](./JavaScript-Plugins) | The JS sandbox, watchdog, named functions |
| [Publishing to the Marketplace](./Publishing-to-the-Marketplace) | `marketplace.json` schema, sha256, install verification |

---

## Quick links

- [Browse plugins](https://github.com/roypadina/MaccyPlus-Plugins/tree/main/plugins)
- [Submit a plugin](https://github.com/roypadina/MaccyPlus-Plugins/blob/main/CONTRIBUTING.md)
- [Open an issue](https://github.com/roypadina/MaccyPlus-Plugins/issues)
