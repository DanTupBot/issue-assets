# Category 3: `CompilationUnit_directive` — `part of '^';` Ahead of `final` on `f^` (2 Tests)

When typing `f^` at the top of a library (`CompilationUnit_directive`), `part of '^';` outranks `final` in integer `relevance` (`504` vs `502`). Two factors combine to cause this: `relevance_table_generator.dart` lumps both `part '...'` and `part of '...'` into a single `kpart` entry (doubling its frequency above `final`), and `FuzzyMatcher` matches `f` against `part o`**`f`** while `RelevanceComputer` ignores `matcherScore`.

## Affected Tests (2)

- `pkg/analysis_server/test/services/completion/dart/location/compilation_unit_member_test.dart`:
  - `CompilationUnitMemberTest.test_final_prefix` (`f^`)
  - `CompilationUnitMemberTest.test_beforeMixin_prefix_final` (`f^ mixin M {}`)

## Example: `CompilationUnitMemberTest.test_final_prefix`

From `pkg/analysis_server/test/services/completion/dart/location/compilation_unit_member_test.dart`:

```dart
f^
```

- **Previous list (old tables):** `final (keyword), interface (keyword), part of '^'; (keyword), typedef (keyword)`
- **Current list (new tables):** `part of '^'; (keyword), final (keyword), interface (keyword), typedef (keyword)`

*(Identical before/after ordering in `test_beforeMixin_prefix_final` with `f^ mixin M {}`.)*

## Root Cause & Numbers

In the regenerated non-test `CompilationUnit_directive` table (`56,435` observations, which now records the first top-level declaration after CL `583340`):

| Keyword | Count | Share | `ProbabilityRange` | Score (`floor(500 + upper * 55.556)`) |
|---|---:|---:|---|---:|
| `import` | 46,114 | 81.71% | `[0.183, 1.000]` | **555** |
| `class` | 4,212 | 7.46% | `[0.108, 0.183]` | **510** |
| `export` | 1,701 | 3.01% | `[0.078, 0.108]` | **506** |
| **`part`** *(combined `part` + `part of`)* | **797** | **1.41%** | **`[0.064, 0.078]`** | **`504`** |
| **`final`** | **585** | **1.04%** | **`[0.043, 0.053]`** | **`502`** |
| `typedef` | 198 | 0.35% | `[0.010, 0.013]` | **500** |
| `interface` | 4 | 0.01% | `[0.000, 0.000]` | **500** |

1. **Combined `part` + `part of` double-counting:** Both `PartDirective` and `PartOfDirective` record under `kpart` (`797`), even though non-test corpus files split roughly **50/50** (`632` `part` vs `601` `part of`, i.e., `~400` each in the analyzed set). At `~400`, **both sit well below `final` (`585`)**. `FeatureComputer.keywordFeature` truncates `"part of '^';"` at `' '` and looks up `'part'`, giving it `504 > 502`.
2. **Fuzzy matching + ignored `matcherScore`:** `FuzzyMatcher` matches `f` inside `o`**`f`**, and while `SuggestionCollector.finalize` and LSP clients rank prefix matches first, `RelevanceComputer` omits `matcherScore`.

*(Previously, `CompilationUnit_directive` did not record `final` (`0.0 -> 500`) and `part` was `[0.001, 0.015] -> 500`, so alphabetical order put `final` first.)*

## Fix Proposals

### Proposal 1 (Recommended): Separate `'part'` (`PartDirective`) and `'part of'` (`PartOfDirective`) in Relevance Tables
Record `PartOfDirective` and `PartDirective` under distinct keys in `relevance_table_generator.dart`, and check for `'part of'` in `FeatureComputer.keywordFeature` before truncating at `' '`.
- **Pros:** Reflects real frequencies (`~400` each < `585` for `final`), dropping both below `final` (`502`) at both `f^` and an empty prefix at the beginning of a file. Small, localized change.
- **Cons:** `_Keyword` currently stores a `Keyword` enum rather than multi-word directive strings, requiring a small key representation update and table regeneration.

### Proposal 2: Factor `matcherScore` / Prefix Match Into `RelevanceComputer`
Include `suggestion.matcherScore` (or a `startsWithPrefix` feature) in `RelevanceComputer.computeScore`.
- **Pros:** Aligns legacy `CompletionSuggestion.relevance` with `SuggestionCollector` and VS Code/LSP filtering — fixing both `f^ -> part of` vs `final` and similar mid-word fuzzy matches (e.g. `a^` -> `late` vs `async`).
- **Cons:** Large ripple effect across partial-prefix completion tests, and makes `CompletionSuggestion.relevance` dependent on the typed prefix.

### Proposal 3: Restrict Fuzzy Matching on `part of '^';`
Keep `part of '^';` from matching mid-word prefixes like `f` (e.g., matching only on leading `'part'`).
- **Pros:** Eliminates an unintuitive match when typing `final`.
- **Cons:** Changes the suggestion set (breaking assertions that expect `part of '^';`) and prevents `po -> part of` fuzzy completion.

### Proposal 4: Accept and Rebaseline the 2 Tests
- **Pros:** Zero code change; LSP clients already rank prefix match `final` ahead of `part of`.
- **Cons:** Leaves `part` and `part of` artificially inflated above `final` at the beginning of a file and in legacy protocol clients.
