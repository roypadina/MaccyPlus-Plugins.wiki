# Manifest Reference

← [Building Plugins](./Building-Plugins) | [Declarative Plugins](./Declarative-Plugins) →

Full field-by-field reference for `plugin.json`. See also [docs/authoring.md](https://github.com/roypadina/MaccyPlus-Plugins/blob/main/docs/authoring.md) in the repo.

---

## Package (top-level)

| Field | Type | Required | Constraint |
|---|---|---|---|
| `id` | string | yes | Non-empty. Reverse-DNS, e.g. `"com.yourname.myplugin"`. Globally unique. |
| `name` | string | yes | Non-empty display name. |
| `version` | string | yes | Non-empty. Semver recommended. |
| `description` | string | yes | Non-empty. **Max 120 characters.** |
| `longHelp` | string | no | Extended description. No length limit. |
| `author` | object | no | `{ "name": "...", "url": "..." }` — `url` optional. |
| `minAppVersion` | string | no | Minimum MaccyPlus version. |
| `capabilities` | array | yes | Declare all resource access. Use `[]` if none. |
| `providers` | array | yes | Non-empty. At least one provider required. |

---

## Provider

| Field | Type | Required | Constraint |
|---|---|---|---|
| `id` | string | yes | Non-empty. Unique within the package. |
| `name` | string | yes | Non-empty display name. |
| `description` | string | yes | Non-empty. **Max 120 characters.** |
| `longHelp` | string | no | Extended description. |
| `kind` | string | yes | `"action"` or `"condition"`. |
| `engine` | string | yes | `"declarative"` or `"javascript"`. Never `"native"`. |
| `declarative` | object | if engine=`"declarative"` | Transform list or predicate tree. |
| `entry` | string | if engine=`"javascript"` | JS filename, e.g. `"main.js"`. Non-empty. |
| `function` | string | no | Named JS function. Defaults: `"transform"` (action), `"matches"` (condition). |
| `params` | array | no | User-configurable parameters (ParamSpec). |

---

## Capabilities

| Value | Meaning |
|---|---|
| `"network"` | Network send/receive. |
| `"fileRead"` | Read files from the filesystem. |
| `"fileWrite"` | Write files to the filesystem. |
| `"storage"` | Persist data between invocations. |

**v1 note:** Declared and badged in the UI, but not enforced at runtime (bridge-less sandbox). Enforcement bridge is planned for a future version.

---

## ParamSpec

| Field | Type | Required | Notes |
|---|---|---|---|
| `key` | string | yes | Identifier for reading the value. |
| `label` | string | yes | UI label. |
| `kind` | string | yes | `"text"`, `"valueKind"`, or `"bundleID"`. |
| `placeholder` | string | no | Input field placeholder. |
