# JavaScript Plugins

← [Declarative Plugins](./Declarative-Plugins) | [Publishing to the Marketplace](./Publishing-to-the-Marketplace) →

See also [docs/javascript-plugins.md](https://github.com/roypadina/MaccyPlus-Plugins/blob/main/docs/javascript-plugins.md).

---

## Function contract

Set `"engine": "javascript"` and provide `"entry": "main.js"` in the provider.

**Action** — receives text, returns a string:
```js
function transform(text) {
  return text.toUpperCase();
}
```

**Condition** — receives text, returns a boolean:
```js
function matches(text) {
  return /^https?:\/\//.test(text);
}
```

The `function` field in `plugin.json` selects the function name (defaults: `"transform"` for actions, `"matches"` for conditions).

---

## Sharing main.js

Multiple providers can reference the same `entry` file with different `function` values:

```json
{ "entry": "main.js", "function": "matchesURL" }
{ "entry": "main.js", "function": "normaliseURL" }
```

The runtime loads the file once and calls each function independently.

---

## Sandbox — what is NOT available

| Not available |
|---|
| `fetch` / `XMLHttpRequest` |
| `require` / `import` |
| `setTimeout` / `setInterval` |
| `process` (Node.js globals) |
| Filesystem APIs |
| `console.log` |

Pure ECMAScript built-ins are available: `String`, `Array`, `Object`, `RegExp`, `Math`, `JSON`, `URL`, `Date`, `Map`, `Set`, etc.

---

## 250 ms watchdog

A wall-clock limit of **250 ms** is enforced. Scripts that exceed it are terminated. Avoid long loops and backtracking-heavy regex on large inputs.

---

## Capabilities (v1)

Declare capabilities in `plugin.json` if your plugin will need them in a future version. In v1, the sandbox has no network or filesystem bridge regardless. Capabilities are displayed to the user at install and badged in the UI but not enforced at runtime.
