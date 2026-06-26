# Building Plugins

← [Home](./Home) | [Manifest Reference](./Manifest-Reference) →

---

## Install

### From the marketplace

1. Open **MaccyPlus → Settings → Plugins**.
2. Click **Add Marketplace** and paste:
   ```
   https://raw.githubusercontent.com/roypadina/MaccyPlus-Plugins/main/marketplace.json
   ```
3. Browse and install.

### Local folder (development)

1. Open **MaccyPlus → Settings → Plugins**.
2. Click **Add Local Folder** and point it at your plugin folder.

---

## Your first plugin — declarative action (no code)

Create `my-plugin/plugin.json`:

```json
{
  "id": "com.yourname.my-trim",
  "name": "My Trim",
  "version": "1.0.0",
  "description": "Removes leading and trailing whitespace.",
  "capabilities": [],
  "providers": [
    {
      "id": "com.yourname.my-trim.trim",
      "name": "Trim whitespace",
      "description": "Removes leading and trailing whitespace from clipboard text.",
      "kind": "action",
      "engine": "declarative",
      "declarative": {
        "transform": [{ "op": "trim" }]
      }
    }
  ]
}
```

Point MaccyPlus at the folder. The action appears immediately. No build step.

---

## Your first plugin — JavaScript action

`my-reverse/plugin.json`:

```json
{
  "id": "com.yourname.my-reverse",
  "name": "Reverse",
  "version": "1.0.0",
  "description": "Reverses the clipboard text character by character.",
  "capabilities": [],
  "providers": [
    {
      "id": "com.yourname.my-reverse.action",
      "name": "Reverse text",
      "description": "Reverses the clipboard text character by character.",
      "kind": "action",
      "engine": "javascript",
      "entry": "main.js"
    }
  ]
}
```

`my-reverse/main.js`:

```js
function transform(text) {
  return text.split("").reverse().join("");
}
```

The runtime calls `transform(text)` by default and expects a string back.

---

## Package model

```
plugin.json          ← one package manifest (the install unit)
  providers[]
    provider 0       ← id, name, description, kind, engine + payload
    provider 1       ← a second provider in the same package
```

One package = one `plugin.json` = one user consent dialog. A package can contain any number of providers of either kind.

---

## Next steps

- [Manifest Reference](./Manifest-Reference) — every field, with constraints
- [Declarative Plugins](./Declarative-Plugins) — all ops and predicate nodes
- [JavaScript Plugins](./JavaScript-Plugins) — sandbox, watchdog, named functions
- [Publishing to the Marketplace](./Publishing-to-the-Marketplace) — how to submit
