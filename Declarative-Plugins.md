# Declarative Plugins

← [Manifest Reference](./Manifest-Reference) | [JavaScript Plugins](./JavaScript-Plugins) →

Full reference for declarative engine transform ops and predicate tree nodes. See also [docs/declarative-plugins.md](https://github.com/roypadina/MaccyPlus-Plugins/blob/main/docs/declarative-plugins.md).

---

## Actions — transform ops

Set `"engine": "declarative"` and provide a `"declarative"` object with a `"transform"` array. Ops run left-to-right.

| Op | Fields | Effect |
|---|---|---|
| `trim` | — | Remove leading/trailing whitespace and newlines. |
| `case` | `value`: `"upper"` or `"lower"` | Convert case. |
| `prepend` | `text`: string | Insert string before the text. |
| `append` | `text`: string | Insert string after the text. |
| `regexReplace` | `pattern`, `replacement`, `flags`? | Replace regex matches. `flags: "i"` for case-insensitive. |

Empty `transform: []` is valid (strips rich-text formatting only).

**Example — trim + uppercase:**
```json
"declarative": {
  "transform": [
    { "op": "trim" },
    { "op": "case", "value": "upper" }
  ]
}
```

---

## Conditions — predicate tree

Set `"engine": "declarative"` and provide a `"declarative"` object with a `"predicate"` key.

### Leaves

| Key | Value | Matches when |
|---|---|---|
| `regex` | ICU pattern string | Text matches the pattern. |
| `contains` | substring | Text contains the substring (case-insensitive). |
| `kind` | `"text"`, `"image"`, `"file"`, `"color"` | Entry type includes the given kind. |
| `sourceApp` | bundle ID string | Entry was copied from the given app. |

### Logical nodes

| Key | Value | Logic |
|---|---|---|
| `all` | array of nodes | All children must be true (AND). |
| `any` | array of nodes | At least one child must be true (OR). |
| `not` | single node | Negates the child (NOT). |

**Example — URL from a browser:**
```json
"declarative": {
  "predicate": {
    "all": [
      { "regex": "^https?://" },
      { "any": [
          { "sourceApp": "com.apple.Safari" },
          { "sourceApp": "com.google.Chrome" }
      ]}
    ]
  }
}
```
