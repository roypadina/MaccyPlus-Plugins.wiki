# Publishing to the Marketplace

← [JavaScript Plugins](./JavaScript-Plugins) | [Home](./Home) →

See also [docs/publishing.md](https://github.com/roypadina/MaccyPlus-Plugins/blob/main/docs/publishing.md) and [CONTRIBUTING.md](https://github.com/roypadina/MaccyPlus-Plugins/blob/main/CONTRIBUTING.md).

---

## Steps

1. Add your plugin folder: `plugins/<your-package-id>/plugin.json` (+ `main.js` if needed).
2. Compute the sha256: `shasum -a 256 plugins/<id>/plugin.json` — copy the first field.
3. Add an entry to `marketplace.json`.
4. Open a PR to `main`. CI must pass. Maintainer reviews and squash-merges.

---

## marketplace.json entry

```json
{
  "id": "com.yourname.myplugin",
  "name": "My Plugin",
  "description": "One sentence, 120 chars max.",
  "version": "1.0.0",
  "kind": "action",
  "capabilities": [],
  "source": {
    "type": "github",
    "repo": "roypadina/MaccyPlus-Plugins",
    "ref": "main",
    "path": "plugins/com.yourname.myplugin"
  },
  "sha256": "<hex from shasum>"
}
```

The `sha256` must equal the lowercase hex SHA-256 of the committed `plugin.json`. The app verifies this hash at install time and aborts on mismatch.

---

## Source types

**GitHub (recommended):**
```json
{ "type": "github", "repo": "owner/repo", "ref": "main", "path": "plugins/my-plugin" }
```

**URL:**
```json
{ "type": "url", "url": "https://example.com/plugins/my-plugin" }
```

---

## Local development

Point MaccyPlus at a local folder (Settings → Plugins → Add Local Folder). No sha256 needed. Edit and reload to iterate.

---

## CI

Every PR runs `scripts/validate.py`. It checks:
- All `plugin.json` files are valid (required fields, description ≤ 120 chars, correct engine payload).
- Every `marketplace.json` entry's sha256 matches the committed `plugin.json`.
- Every marketplace entry references an existing plugin folder.

The PR cannot merge until CI passes and `@roypadina` approves.
