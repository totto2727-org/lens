# lens

Typed JSON traversal, construction (`JsonBuilder`), presence policies (`nullable`/`optional`/`nullish`), and aggregate validation for MoonBit.

## Commands

Run from the repository root inside `nix develop`:

- `moon check` — Check the complete MoonBit module.
- `moon test --target native` — Run native tests.
- `moon test --target wasm-gc` — Run WebAssembly GC target tests.
- `moon build --target native` — Build the native package.
- `moon package --list` — Validate publishable Mooncakes package contents.

## Rules

- Keep Lens laws (GetPut/PutGet/PutPut), presence semantics, and `JsonBuilder` path-conflict atomicity aligned with [specs/lens-laws.fsl](specs/lens-laws.fsl) and [docs/design.md](docs/design.md).
- Preserve the typed JSON boundary: use `ObjectLens::custom` for types with standard `FromJson`/`ToJson` traits and `json` only when raw JSON is intentional.
- Place trait extensions with their type or trait implementation; do not collect unrelated declarations in `extensions.mbt`.
- Keep public API behavior documented in `///` comments (Mooncakes is the canonical API reference).
- Keep root `README.mbt.md` as the single consumer entrypoint with relative symlink `README.md -> README.mbt.md`.
- Keep committed documentation in English only.
