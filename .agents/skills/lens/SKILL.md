---
name: lens
description: Use totto2727/lens to read, construct, and validate typed JSON in MoonBit. Use for nested JSON selection, custom vs raw Json lenses, nullable/optional/nullish fields, JSON Pointer-aware FromJson decoding, ToJson serialization with JsonBuilder, aggregate validation, or Lazy lens initialization. Do not use for in-place document mutation or arbitrary array-index traversal.
---

# MoonBit Lens

Apply `totto2727/lens` (`moon add totto2727/lens`, default alias `@lens`) as a typed boundary around JSON paths while preserving standard `FromJson`, `ToJson`, and error contracts.

## API Selection

| Goal | API |
| --- | --- |
| Read one typed path | `Lens::get` or `PresenceLens::get` |
| Standard `FromJson` decoder | `get_or_json_decode_error`, `add_to_json_path`, `json_decode_error` |
| Intentional raw-`Json` decode | `Lens[Json]::decode_from_json` |
| Build JSON (recoverable errors) | `JsonBuilder` + `set` |
| Build JSON in `ToJson::to_json` | `JsonBuilder` + `set_or_abort` |
| Aggregate diagnostics | `validate` with heterogeneous lenses |
| Defer measured startup cost | Top-level `@lazy.Lazy` lens groups |

## References

- [references/usage.md](references/usage.md) — concrete APIs, presence semantics, construction, decoding errors, validation, and `Lazy` setup.
- [references/json-boundaries.md](references/json-boundaries.md) — JSON ingress, egress, and application type boundaries.

## Rules

- Prefer derived `FromJson`/`ToJson` for ordinary shapes; use `lens` for path-focused access, irregular wire shapes, presence control, or aggregate validation.
- Prefer `ObjectLens::custom` over `ObjectLens::json`. Use raw `Json` only for genuinely dynamic values with an explanatory comment. If only one trait direction is feasible, implement the unsupported trait with an explicit failure (`JsonDecodeError` for `FromJson`, `abort` for `ToJson` only off untrusted paths) rather than falling back to raw `Json`.
- Define reusable lenses at top level with explicit `@lens.Lens[T]`, `@lens.PresenceLens[T]`, or `@lens.ObjectLens` types.
- Use `get` only when `@lens.LensError` is the boundary; inside `FromJson`, translate failures with the library helpers to preserve `@json.JsonPath`, and use `lens.json_decode_error(path, message)` for custom errors.
- Use `set` for recoverable `@lens.JsonBuildError`; reserve `set_or_abort` for infallible `ToJson::to_json`.
- Treat `nullable`, `optional`, and `nullish` as replacement policies (last combinator wins) applying only to the leaf—never hide missing or non-object intermediate errors. `PresenceLens::array()` makes items nullable; `primitive.array().optional()` makes the array property optional.
- Use `validate` only to collect ordered issues, then read values via the original typed lenses. Do not invent document mutation or array-index traversal; verify against `README.mbt.md` and `.mbti`.
