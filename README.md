# centrifuge

A Clippy-style complexity, Swift-style early-return, enum/struct layout-packing, and Blood style-guide linter (with mechanical `--fix` autofix) for the [Blood](https://github.com/anomalyco/blood) programming language — written in pure Blood with zero FFI dependencies.

Blood's built-in `blood lint` ([`compiler/lint/types.blood`](https://github.com/anomalyco/blood/blob/dev/compiler/lint/types.blood)) covers type-checked correctness, ownership/clone performance, and naming lexicon, while intentionally excluding complexity, readability, vertical density, and enum/struct packing lints. `centrifuge` complements `blood lint` with **32 tuneable rules**.

## Examples

### 1. Swift-style early returns (`prefer_let_else`, `early_return_guard`, `needless_else`)

**Before (`prefer_let_else` + `needless_else`):**

```blood
pub fn apply(mut out: Vec<u64>, opt: Option<u64>) {
    if opt is .Some(v) {
        if v == 0 {
            return
        } else {
            let a = v + 1
            let b = a * 2
            out.push(b)
        }
    }
}
```

```text
warning[prefer_let_else]: `if ... is <pattern>` wraps 9 lines at the end of `apply`
  --> demo.blood:2:5 (readability)
  = help: prefer a Swift-style guard: `let <pattern> = <expr> else { return }` to flatten nesting

advice[needless_else]: unnecessary `else` block after an unconditional early exit in `if`
  --> demo.blood:5:11 (readability)
  = help: drop the `else` wrapper and un-indent its body to flatten control flow
```

**After (flat guards — zero nesting):**

```blood
pub fn apply(mut out: Vec<u64>, opt: Option<u64>) {
    let .Some(v) = opt else { return }
    if v == 0 {
        return
    }
    let a = v + 1
    let b = a * 2
    out.push(b)
}
```

### 2. Cognitive complexity tuned for Blood (rewards flat `match`, penalizes nested pyramids)

A flat `match` dispatch counts only **+1** total (regardless of how many arms it has), whereas nested control flow adds **+1 + nesting depth** at every level.

**Clean — flat `match` dispatch (`COG = 1`, `CYC = 10`, `NEST = 1` — passes!):**

```blood
pub fn key_name(code: KeyCode) -> str {
    match code {
        .Up => "up"
        .Down => "down"
        .Left => "left"
        .Right => "right"
        .Enter => "enter"
        .Escape => "escape"
        .Tab => "tab"
        .Backspace => "backspace"
        .Delete => "delete"
        .Space => "space"
    }
}
```

**Flagged — nested pyramid (`COG = 16`, `CYC = 7`, `NEST = 5` — warns on both `cognitive_complexity` and `excessive_nesting`):**

```blood
pub fn sync_visible(mut docs: Vec<Doc>, filter: Option<str>, ready: bool) {
    if ready && !docs.is_empty() {            // +1 (depth 0) +1 (`&&`)
        for doc in mut docs {                 // +2 (depth 1)
            if doc.dirty {                    // +3 (depth 2)
                if filter is .Some(prefix) {  // +4 (depth 3)
                    if doc.path.starts_with(prefix) { // +5 (depth 4)
                        flush_doc(mut doc)
                    }
                }
            }
        }
    }
}
```

```text
warning[cognitive_complexity]: function `sync_visible` has cognitive complexity 16 (limit: 15)
  --> sync.blood:1:5 (complexity)
  = help: reduce nesting with early returns (`let .Some(x) = ... else { return }`) or extract inner loops/branches

warning[excessive_nesting]: function `sync_visible` nests control flow 5 levels deep (limit: 4)
  --> sync.blood:1:5 (complexity)
  = help: invert conditions with guard clauses (`if !ok { return }`) or extract inner blocks into helpers
```

**Refactored — flat guards + `let ... else` (`COG = 8`, `NEST = 2` — clean and easy to scan!):**

```blood
pub fn sync_visible(mut docs: Vec<Doc>, filter: Option<str>, ready: bool) {
    if !ready || docs.is_empty() { return }   // +1 (depth 0) +1 (`||`)
    let .Some(prefix) = filter else { return } // +1 (`else`)
    for doc in mut docs {                     // +1 (depth 0)
        if !doc.dirty { continue }            // +2 (depth 1)
        if !doc.path.starts_with(prefix) { continue } // +2 (depth 1)
        flush_doc(mut doc)
    }
}
```

And `--summary` ranks your largest hotspots across the whole codebase:

```text
Top complexity hotspots:
  COG  CYC  NEST  LINES  ARGS  FUNCTION
  ---  ---  ----  -----  ----  --------
  342  316     5    483     3  change_state (app/reduce.blood:29)
  331  264     7    351     3  command (app/reduce.blood:1600)
  144   64     5    114     1  refill (app/reduce.blood:1187)
```

### 3. Enum sizing & struct field padding (`large_enum_variant`, `struct_field_padding`)

**Flagged code:**

```blood
pub struct Wasteful {
    pub a: u8
    pub b: u64
    pub c: u8
    pub d: u64
    pub e: u8
}

pub enum Event {
    Ping
    Pong
    Tick(u64)
    BigPayload { table: Map<str, str>, extra: Vec<u8> }
}
```

**Output (`centrifuge --layout`):**

```text
advice[struct_field_padding]: struct `Wasteful` is ~40B but packs to ~24B (wastes 16B in alignment padding)
  --> demo.blood:1:5 (perf)
  = help: order fields by descending alignment (e.g. b, d, a, c, e) to save ~16B per value

warning[large_enum_variant]: enum `Event` is ~160B because variant `.BigPayload` is ~152B (median variant: ~0B)
  --> demo.blood:13:5 (perf)
  = help: wrap heavy fields of `.BigPayload` in `Box<T>` (8B) to shrink every `Event` value to ~16B

Largest enums & structs (estimated 64-bit Blood layout):
  SIZE    OPT     KIND    TYPE
  ------  ------  ------  ----
    160B     16B  enum    Event (demo.blood:9) — largest variant `.BigPayload` is ~152B (median ~0B); `Box<...>` shrinks enum to ~16B
     40B     24B  struct  Wasteful (demo.blood:1) — can save 16B by reordering fields
```

**After (`Wasteful` 40B -> 24B, `Event` 160B -> 16B — 0 warnings, 0 advice):**

```blood
pub struct Wasteful {
    pub b: u64
    pub d: u64
    pub a: u8
    pub c: u8
    pub e: u8
}

pub struct BigPayload {
    pub table: Map<str, str>
    pub extra: Vec<u8>
}

pub enum Event {
    Ping
    Pong
    Tick(u64)
    BigPayload(Box<BigPayload>)
}
```

```text
Largest enums & structs (estimated 64-bit Blood layout):
  SIZE    OPT     KIND    TYPE
  ------  ------  ------  ----
    152B    152B  struct  BigPayload (demo.blood:9) — packed
     24B     24B  struct  Wasteful (demo.blood:1) — packed
     16B     16B  enum    Event (demo.blood:14) — largest variant `.BigPayload` is ~8B (median ~0B)

centrifuge: scanned 1 file(s), 0 function(s) — 0 warning(s), 0 advice(s)
```

*(Note: `@repr(C)` FFI structs are skipped by default; pass `--check-ffi-padding` or set `check_repr_c_padding = true` in `centrifuge.toml` to flag them with an explicit FFI ABI safety warning so you can decide whether it is safe to reorder both sides in lockstep.)*

### 4. Mechanical autofix (`centrifuge --fix` / `--fix --dry-run`)

`centrifuge --fix` safely rewrites 8 unambiguous rules in a single O(N) byte-splice pass:
`legacy_semicolon`, `legacy_len_field`, `legacy_attr_eq`, `legacy_option_variant`, `bool_comparison`, `manual_compound_assign`, `redundant_return`, and `collapsible_else_if`.

**Before:**

```blood
namespace demo;

@target(os = "linux")
pub fn demo(s: str, ok: bool) -> u64 {
    let x = s.len
    let _ = Option.Some { value: x }
    if ok == true {
        x = x + 1
    } else {
        if ok == false {
            x = x - 1
        }
    }
    return x
}
```

**After `centrifuge --fix`:**

```blood
namespace demo

@target(os: "linux")
pub fn demo(s: str, ok: bool) -> u64 {
    let x = s.len()
    let _ = .Some(x)
    if ok {
        x += 1
    } else if !ok {
        x -= 1
    }
    x
}
```

## Performance

Built for speed with 64-bit rule bitmasks (`O(1)` rule & suppression checks), zero-allocation metadata lookups, zero-copy line-span indexing, SIMD comment/newline scans, and zero per-function context cloning (~140,000+ lines/sec across all 32 rules + layout analysis; 153 ms for 21,585 lines / 43 files in `--release`).

## Build & Run

```sh
blood build --release -o build/centrifuge
./build/centrifuge --summary .
./build/centrifuge --fix --dry-run .
```

### CLI Options

```text
centrifuge [OPTIONS] [PATH...]

Options:
  --fix                 Apply safe mechanical autofixes in place
  --dry-run             Preview `--fix` edits without modifying files
  --summary             Show top complexity hotspots and layout size tables
  --layout              Show estimated enum & struct sizes and packing savings
  --check-ffi-padding   Also flag `@repr(C)` FFI structs with alignment padding waste
  --json                Emit machine-readable JSON diagnostics and metrics
  --list-rules          List all built-in lint rules, defaults, and autofix support
  --pedantic            Enable pedantic rules (magic_number, missing_pub_doc, unexplained_todo)
  --strict              Exit 1 on advice as well as warnings
  --no-tests            Skip `*_tests.blood` files and `test` blocks
  --allow RULE          Disable a rule by code (repeatable)
  --deny RULE           Promote a rule to warning (repeatable)
  --max-cyclomatic N    Override cyclomatic complexity limit (default: 15)
  --max-cognitive N     Override cognitive complexity limit (default: 15)
  --max-nesting N       Override max control-flow nesting depth (default: 4)
  --max-line-width N    Override readable line width limit (default: 120)
  --config PATH         Path to centrifuge.toml or centrifuge.json config file
  -h, --help            Show this help message
  -V, --version         Show version
```

## Configuration (TOML or JSON)

`centrifuge` automatically loads `centrifuge.toml` (preferred) or `centrifuge.json` from the project root, or any file passed via `--config PATH`.

### `centrifuge.toml`

```toml
# Centrifuge linter thresholds & toggles (defaults shown)
[thresholds]
max_cyclomatic = 15
max_cognitive = 15
max_nesting = 4
max_arguments = 7
max_lines = 100
max_boolean_ops = 4
max_line_width = 120
max_inline_struct_fields = 4
min_let_else_lines = 4
min_guard_lines = 6
max_enum_variant_bytes = 64
enum_skew_ratio = 3
min_padding_savings = 8
check_repr_c_padding = false

[rules]
pedantic = false
ignore_tests = false
allow = []
deny = []
```

### `centrifuge.json`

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
  "check_repr_c_padding": false,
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
