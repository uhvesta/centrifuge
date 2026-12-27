# centrifuge

A Clippy-style complexity, early-return, memory-layout, and Blood style-guide linter for the [Blood](https://github.com/anomalyco/blood) programming language — written in pure Blood with zero FFI dependencies.

## Why centrifuge?

Blood's built-in `blood lint` ([`compiler/lint/types.blood`](https://github.com/anomalyco/blood/blob/dev/compiler/lint/types.blood)) focuses on compiler-checked correctness, ownership/clone performance, and naming lexicon — and intentionally excludes complexity, readability, vertical-density, and layout-packing lints.

`centrifuge` complements `blood lint` with **32 tuneable Clippy-inspired & Blood-idiomatic rules**:

### Highlights

- **Cognitive & Cyclomatic Complexity (`complexity`)**
  - `cognitive_complexity` — tuned for Blood: flat `match` dispatch statements count only once (`+1 + depth`, not per arm), while deeply nested `if`/`for`/`while`/`match` pyramids are penalized heavily.
  - `cyclomatic_complexity`, `excessive_nesting`, `too_many_arguments`, `too_many_lines`, `complex_boolean_expr`.
- **Swift-style Early Returns & Flat Control Flow (`readability`)**
  - `prefer_let_else` — flags `if expr is .Some(v) { ... }` wrapping a function/loop tail and recommends `let .Some(v) = expr else { return }` (Blood's `guard let`).
  - `early_return_guard` — flags large tail `if cond { ... }` blocks and recommends inverting to `if !cond { return }`.
  - `needless_else` — drops unnecessary `else` wrappers after unconditional `return`/`break`/`continue`/`fail`.
- **Vertical Code & Density (`readability`)**
  - `semicolon_chain`, `dense_line` (default 120 cols), `inline_multi_branch_if`, `inline_match_block`, `wide_struct_literal`, `magic_number` (pedantic).
- **Enum Sizing & Struct Field Packing (`perf`)**
  - `large_enum_variant` — estimates 64-bit Blood payload byte sizes per variant and flags skewed heavy variants (e.g. a 152B `Map` variant next to unit variants), recommending `Box<T>` with exact byte savings.
  - `struct_field_padding` — detects wasted alignment padding in non-`@repr(C)` structs and recommends optimal descending-alignment field ordering with exact byte savings.
  - Run `--layout` or `--summary` to view the full **Largest enums & structs** and **Top complexity hotspots** tables.
- **Blood Style Guide & Clippy Idioms (`style`, `correctness`)**
  - `none_enum_variant` (collides with `Option.None`), `bare_visibility`, `abbreviated_type_name` (`Opts`/`Cfg`/`Ctx`/`*Ctrl`/`*Err`/`Safe*`/`*Service`), `legacy_len_field` (`.len` vs `.len()`), `legacy_attr_eq` (`key = val` vs `key: val`), `legacy_semicolon`, `legacy_option_variant`, `collapsible_if`, `collapsible_else_if`, `manual_compound_assign`, `redundant_return`, `bool_comparison`, `empty_block`, plus pedantic `missing_pub_doc` and `unexplained_todo`.

## Build & Run

```sh
blood build --release -o build/centrifuge
./build/centrifuge --summary .
```

### CLI Options

```text
centrifuge [OPTIONS] [PATH...]

Options:
  --summary             Show top complexity hotspots and layout size tables
  --layout              Show estimated enum & struct sizes and packing savings
  --json                Emit machine-readable JSON diagnostics and metrics
  --list-rules          List all built-in lint rules and defaults
  --pedantic            Enable pedantic rules (magic_number, missing_pub_doc, unexplained_todo)
  --strict              Exit 1 on advice as well as warnings
  --no-tests            Skip `*_tests.blood` files and `test` blocks
  --allow RULE          Disable a rule by code (repeatable)
  --deny RULE           Promote a rule to warning (repeatable)
  --max-cyclomatic N    Override cyclomatic complexity limit (default: 15)
  --max-cognitive N     Override cognitive complexity limit (default: 15)
  --max-nesting N       Override max control-flow nesting depth (default: 4)
  --max-line-width N    Override readable line width limit (default: 120)
  --config PATH         Path to centrifuge.json config file
  -h, --help            Show this help message
  -V, --version         Show version
```

### Configuration (`centrifuge.json`)

All thresholds and rules are tuneable via `centrifuge.json`:

```json
{
  "max_cyclomatic": 15,
  "max_cognitive": 15,
  "max_nesting": 4,
  "max_arguments": 7,
  "max_lines": 100,
  "max_boolean_ops": 4,
  "max_line_width": 120,
  "max_inline_struct_fields": 4,
  "min_let_else_lines": 4,
  "min_guard_lines": 6,
  "max_enum_variant_bytes": 64,
  "enum_skew_ratio": 3,
  "min_padding_savings": 8,
  "pedantic": false,
  "ignore_tests": false,
  "allow": [],
  "deny": []
}
```

### Inline Suppressions

```blood
// centrifuge: allow(cognitive_complexity, large_enum_variant)
pub fn hot_loop() { ... }

// Or file-wide:
// centrifuge: allow-file(dense_line)
```

## GitHub Action

Use `uhvesta/centrifuge` directly in any Blood repository's CI workflow (after `setup-blood`):

```yaml
- uses: uhvesta/centrifuge@main
  with:
    args: --summary .
    fail-on-warnings: true   # set false for advisory complexity & layout step summaries
```

## Testing

```sh
blood test
blood check
blood lint
```

## License

MIT
