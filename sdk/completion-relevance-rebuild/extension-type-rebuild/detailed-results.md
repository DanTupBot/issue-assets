# Completion Relevance Tables Rebuild & `EXTENSION_TYPE` Enablement

**Branch:** `yoshi/rebuild-completion-tables`  
**Before:** 9be66f8e5ae (`yoshi/local-variable-distance`)  
**After:** d123700d6fe (`[analysis_server] Enable EXTENSION_TYPE and rebuild completion relevance tables`)  
**SDK:** Dart `3.15.0-40.0.dev`

> **Interim results note:** These metrics come from the initial 4-repo + `saber/packages/*` run comparing 9be66f8e5ae → d123700d6fe (`110,646` completion sites, with `438` files skipped in `krille-chan_fluffychat` and `saber-notes_saber` because their older pinned commits failed `flutter pub get`). Commit d123700d6fe on `yoshi/rebuild-completion-tables` has since been amended to bf78a27edc3 to update those two `testing.txt` hashes (`relevance_tables.g.dart` and all tests are unchanged), and a full 6-repo Before vs. After `completion_metrics` re-run is currently in progress.

**Supporting Reports & Raw Outputs:**
- Test Diff Audit: [test-diff-review.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/test-diff-review.md)
- Full Run Details & Location Tables: [run-details.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/run-details.md)
- Table Rebuild Log (`--verbose`): [rebuild-tables-verbose.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/rebuild-tables-verbose.log)
- Before / After Metrics Logs: *Full 6-repo `completion_metrics` runs are currently regenerating after fixing corpus pub resolution in bf78a27edc3.*

---

## Methodology & Commands

- **Pre-rebuild code changes:** Re-enabled `ElementKind.EXTENSION_TYPE` in `FeatureComputer.computeElementKind` and `FeatureComputer.computeElementKind2`, added `ElementKindTest.test_extensionType`, and uncommented the `EXTENSION_TYPE` assertions in `RelevanceComputerTest.test_elementKind_entry_missing`.
- **Training corpus:** `/home/ubuntu/completion_metrics/third_party/training` (all 20 repositories listed in `pkg/analysis_server/tool/code_completion/data/training.txt`, 12,301 `.dart` files). Only **2 files** were skipped due to analysis errors (`bostrot_wslmanager/test/layer_processor_test.dart` and `flutter_samples/.../widget_test.dart`).
- **Testing corpus:** `/home/ubuntu/completion_metrics/third_party/testing` (all 6 repositories listed in `pkg/analysis_server/tool/code_completion/data/testing.txt`, 1,434 `.dart` files). Both Before and After runs skipped the exact same **438 files** due to missing `.dart_tool/package_config.json` in `krille-chan_fluffychat` (241/250 files skipped) and the `saber-notes_saber` root app (197/251 files skipped; `saber-notes_saber/packages/*` resolved cleanly), leaving the exact same **110,646** completion sites evaluated in both runs.
- **Execution order:** Before (9be66f8e5ae) and After (d123700d6fe) `completion_metrics.dart` benchmarks were run **sequentially** on an idle machine for fair latency comparison.

```bash
# 1. Table rebuild (0:07:42.555000)
./tools/sdks/dart-sdk/bin/dart pkg/analysis_server/tool/code_completion/relevance_table_generator.dart --verbose /home/ubuntu/completion_metrics/third_party/training

# 2. Before & After completion_metrics (0:53:14.442000 before, 0:52:22.376000 after)
./tools/sdks/dart-sdk/bin/dart pkg/analysis_server/tool/code_completion/completion_metrics.dart \
  --print-mrr-by-location \
  --print-missing-information \
  --print-missed-completion-summary \
  --print-worst-results \
  --print-slowest-results \
  /home/ubuntu/completion_metrics/third_party/testing
```

---

## Headline Metrics Comparison

| Metric | Before (9be66f8e5ae) | After (d123700d6fe) | Delta | Result |
|---|---:|---:|---:|---|
| **MRR (all completions)** | 0.343881 | **0.365492** | **+0.021611 (+6.28%)** | **better** |
| **Inverse MRR (all)** | 2.908 | **2.736** | **-0.172** | **better** |
| **MRR@5 (all)** | 0.322787 | **0.343217** | **+0.020430 (+6.33%)** | **better** |
| **Inverse MRR@5 (all)** | 3.098 | **2.914** | **-0.184** | **better** |
| **MRR (successful)** | 0.349449 | **0.371410** | **+0.021961 (+6.28%)** | **better** |
| **Inverse MRR (successful)** | 2.862 | **2.692** | **-0.170** | **better** |
| **Successful completions** | 108,883 (98.41%) | 108,883 (98.41%) | 0 | unchanged |
| **Unsuccessful completions** | 1,763 (1.59%) | 1,763 (1.59%) | 0 | unchanged |
| **`chars_before_top` (mean)** | 2.693 | **2.546** | **-0.147 (-5.46%)** | **better** |
| **`chars_before_top_five` (mean)** | 1.036 | **0.999** | **-0.037 (-3.57%)** | **better** |
| **`insertion_length_theoretical` (mean)** | 6.632 | **6.778** | **+0.146** | **better** |
| **Latency mean (ms)** | 27.356 | **26.947** | **-0.409 ms** | **better** |
| **Latency p50 / p90 / p95 (ms)** | 25 / 60 / 70 | **23 / 59 / 69** | **-2 / -1 / -1 ms** | **better** |
| **Latency max / count > 2s** | 2,251 ms (1) | 2,299 ms (1) | +48 ms (0) | **worse** (max) / unchanged (> 2s) |
| **Missing completion locations** | 17 | 17 | 0 | unchanged |
| **Missing location tables** | 17 | **3** | **-14** (16 resolved, 2 added) | **better** |
| **Missing element kind entries** | 450 (65 locs) / 392 excl. `UNKNOWN` | 467 (77 locs) / 400 excl. `UNKNOWN` + `EXTENSION_TYPE` | +17 total (now includes `EXTENSION_TYPE`) | mixed (expected; tracks `EXTENSION_TYPE` across 12 more locations) |

---

## Per-Group Breakdown

| Group | Count | Before MRR | After MRR | MRR Delta | Before Inv MRR | After Inv MRR | Inv Delta | Result |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **enum** | 4,989 | 0.236527 | **0.399185** | **+0.162658** | 4.228 | **2.505** | **-1.723** | **better** |
| **local variable** | 14,073 | 0.595746 | **0.686102** | **+0.090356** | 1.679 | **1.458** | **-0.221** | **better** |
| **top level member** | 9,520 | 0.058990 | **0.073127** | **+0.014137** | 16.952 | **13.675** | **-3.277** | **better** |
| **parameter** | 13,213 | 0.653061 | **0.664025** | **+0.010964** | 1.531 | **1.506** | **-0.025** | **better** |
| **static member** | 14,080 | 0.364728 | **0.371449** | **+0.006721** | 2.742 | **2.692** | **-0.050** | **better** |
| **instance member** | 41,498 | 0.325750 | **0.326705** | **+0.000955** | 3.070 | **3.061** | **-0.009** | **better** |
| **unknown** | 206 | 0.536441 | 0.536441 | 0.000000 | 1.864 | 1.864 | 0.000 | unchanged |
| **mixin** | 51 | 0.000616 | 0.000375 | -0.000241 | 1,622.819 | 2,669.485 | +1,046.666 | **worse** |
| **prefix** | 411 | 0.002837 | 0.002496 | -0.000341 | 352.542 | 400.688 | +48.146 | **worse** |
| **extension** | 240 | 0.000913 | 0.000370 | -0.000543 | 1,095.667 | 2,706.076 | +1,610.409 | **worse** |
| **class** | 10,218 | 0.038654 | 0.028865 | **-0.009789** | 25.870 | 34.644 | +8.774 | **worse** |
| **local function** | 384 | 0.349828 | 0.336173 | **-0.013655** | 2.859 | 2.975 | +0.116 | **worse** |

---

## Interpretation of Results

### Things That Got Better

#### Local variables prioritized in conditions
- `IfStatement_condition`: inv MRR **6.551 → 2.109** (`+874.51` RR).
- In the old 2020 tables, `IfStatement_condition` ranked `FIELD (0.672..1.000)` above `PARAMETER (0.347..0.672)` and `LOCAL_VARIABLE (0.107..0.347)`. Now `LOCAL_VARIABLE (0.477..1.000)` is #1, `PARAMETER (0.261..0.477)` is #2, and `FIELD (0.062..0.261)` is #3, matching real Dart code and driving the jump in `local variable` MRR (`0.5957 → 0.6861`).
  ```dart
  class Foo {
    int myField = 7;
    void m(bool flag) {
      if (^) {} // Before: myField beat false/true; After: false/true beat int myField, bool flag/local stay top
    }
  }
  ```

#### Dart 3 pattern and switch tables populated
- `SwitchPatternCase_pattern`: inv MRR **4.288 → 1.207** (`+406.58` RR); `SwitchExpression_pattern`: inv MRR **2.860 → 1.029** (`+327.88` RR).
- 16 previously missing Dart 3 / modern tables are now populated, notably `SwitchPatternCase_pattern` and `SwitchExpression_pattern`, where `ENUM (0.292..1.000)` and `CLASS` dominate — explaining most of the huge **`enum` MRR jump (0.2365 → 0.3992)**.
- Pattern tests also show clear UX gains in object/record destructuring: subclass members now beat superclass members, and destructuring field bindings move ahead of `final`/`var`:
  ```dart
  void f(({int f01, String f02, double g01}) x0) {
    if (x0 case (: ^)) {}
    // Before: String f02, double g01, final, int f01, var
    // After:  String f02, double g01, int f01, final, var
  }
  ```

#### Constructor and annotation arguments and initializers
- `ArgumentList_constructor_named`: inv MRR **3.381 → 2.974** (`+331.26` RR); `ArgumentList_annotation_named`: inv MRR **51.699 → 1.641** (`+73.76` RR); `ConstructorDeclaration_initializer`: inv MRR **1.434 → 1.059** (`+30.37` RR).
- In `ArgumentList_constructor_named`, `PARAMETER (0.785..1.000)`, `LOCAL_VARIABLE (0.596..0.785)`, `FIELD (0.462..0.596)`, and `CONSTRUCTOR (0.339..0.462)` now outrank bare `CLASS (0.230..0.339)`.
- In `ConstructorDeclaration_initializer`, `FIELD (0.477..1.000)` now ranks #1 ahead of `super`:
  ```dart
  class A {
    int f0;
    A() : ^; // Before: super, f0, assert, this -> After: f0, super, assert, this
  }
  ```

#### Separate test tables, extension types, and keyword ergonomics
- `defaultTestElementKindRelevance` (135 locations) and `defaultTestKeywordRelevance` (108 locations) are no longer aliases of the shipping tables.
- `ElementKind.EXTENSION_TYPE` now appears in **51 shipping** and **24 test** locations (highest weights in `ExtensionTypeDeclaration_member` `0.054..0.126`, `ImplementsClause_interface` `0.025..0.096`, `HideCombinator_hiddenName` `0.045..0.065`, `ExtensionOnClause_extendedType` `0.029..0.046`).
- High-value keyword UX fixes confirmed in golden tests: `par^` at BOF ranks `part of '^';` #1 ahead of `part '^';`; `try {} catch (e) {} ^` promotes `finally` (#15 → #3), `catch` (#10 → #5), and `on` (#18 → #6); `[if (true) i ^]` promotes `else` to #1; `case 1: ^` promotes `break` #7 → #2; `await ^` promotes `Future`-returning methods ahead of classes; `new ^` promotes constructors ahead of bare prefixes.

### Things That Got Worse / Caveats

#### Statement blocks prioritize keywords over identifiers
- `Block_statement`: inv MRR **4.228 → 4.422** (`-83.09` RR).
- `final (0.778..1.000)` and `if (0.603..0.778)` jumped above `FIELD (0.344..0.461)` and `return (0.461..0.603)`, while `for (0.139..0.162)` rose above `FUNCTION (0.098..0.117)`.
- **Measurement caveat:** `completion_metrics` cannot measure most keywords (like `final`, `if`, `for`), so boosting accurate statement-starter keywords mechanically pushes measured identifier suggestions down 1–2 slots. However, there **is** a real UX downside when a user has already started typing a prefix:
  ```dart
  class Primary() {
    late final String f0;
    this { f^ }
    // Before: f0 (field), if, final, for, false
    // After:  final, if, f0 (field), for, false   (own field f0 dropped to #3!)
  }
  ```
- Also in `Block_statement`, `TOP_LEVEL_VARIABLE` (`0.117..0.139`) rose above `FUNCTION` (`0.098..0.117`), putting bare top-level variables ahead of top-level function calls inside `{ ^ }`:
  ```dart
  int T0 = 0, m0 = 0;
  void F0() {}
  void f() { ^ }
  // Before: A0 (class), F0 (func), T0 (topVar), m0 (topVar)
  // After:  A0 (class), T0 (topVar), m0 (topVar), F0 (func)
  ```
- **Potential fix:** This reflects real training-corpus frequencies (no generator bug). If `if` beating `f0` on `f^` is undesirable, completion ranking would need to boost exact-prefix matches over fuzzy subsequence matches (and/or slightly lower the `keyword` feature weight relative to `elementKind`).

#### Default parameter values shifted toward const and booleans
- `DefaultFormalParameter_defaultValue`: inv MRR **1.147 → 2.418** (`-26.58` RR, count=58).
- In modern Dart, default values like `= const Foo()` start with the `const` keyword, so `_leftMostElement` in `relevance_table_generator.dart` stops at the `const` token and records `'const'` instead of `CONSTRUCTOR` or `CLASS`. As a result, `CONSTRUCTOR` disappeared from `DefaultFormalParameter_defaultValue` and `CLASS` dropped `(0.719..1.000) → (0.046..0.090)` behind `false`, `const`, `true`, and `ENUM (0.090..0.150)`.
  ```dart
  class MyConfig {
    static const defaultConfig = MyConfig();
    const MyConfig();
  }
  enum Mode { a, b }
  void run({MyConfig config = ^}) {}
  // Before table weights: CLASS (0.719..1.000), false, const, CONSTRUCTOR (0.199..0.307), true, ENUM (0.031..0.107)
  // After table weights:  false, const, true, ENUM (0.090..0.150), CLASS (0.046..0.090) — CONSTRUCTOR absent (0.0)
  ```
- **Potential fix:** In `relevance_table_generator.dart` (`visitFormalParameterDefaultClause` / `_leftMostElement`), unwrap or ignore redundant leading `const` keywords in implicit-`const` contexts (similar to how `Keyword.NEW` is skipped in `_recordKeywordToken`) so `= const Foo()` records `CONSTRUCTOR` instead of letting `'const'` absorb constructor/class mass.

#### Class group drop and bare class vs constructor ordering
- `class` group MRR **0.038654 → 0.028865** (count=10,218).
- Because `InstanceCreationExpression_constructorName` now properly records `CONSTRUCTOR` (CL 584865) and Flutter code passes variables/parameters heavily, `CLASS` dropped across `ArgumentList_constructor_named`, `MapLiteralEntry_value` (`0.393..1.000 → 0.147..0.204`), `VariableDeclaration_initializer`, and `Block_statement`. When a user types a static qualifier in an `IconData` context (e.g., `TablerIcons.arrows_right` inside a `Map` literal), ~14.5k `IconData` constants rank ahead of `TablerIcons`:
  ```dart
  // finamp-app_finamp/lib/menus/track_menu.dart:315-318
  const playbackOrderIcons = {
    FinampPlaybackOrder.linear: ^, // expected: TablerIcons (for TablerIcons.arrows_right)
  };
  // Before: CLASS was #1 in MapLiteralEntry_value (0.393..1.000)
  // After:  CLASS dropped to 0.147..0.204 behind FIELD/PARAMETER/LOCAL_VARIABLE/CONSTRUCTOR
  //         (worst class rank here: 20,078 behind IconData static constants matching contextType)
  ```
- Conversely, in `ConditionalExpression` (`CLASS 0.342..0.437` vs `CONSTRUCTOR 0.178..0.255`) and `ArgumentList_function_named` (`CLASS 0.077..0.095` vs `CONSTRUCTOR 0.018..0.031`), `CLASS` now outranks `CONSTRUCTOR`, putting bare `Type` literals ahead of constructor calls:
  ```dart
  // ConditionalExpression (local_reference_test.dart)
  return a ? T1 : ^
  // Before: f0 (localVar), A0() (ctor), C0() (ctor), A0 (class), C0 (class), ...
  // After:  f0 (localVar), A0 (class), C0 (class), A0() (ctor), C0() (ctor), ...

  // ArgumentList_function_named (local_reference_test.dart)
  b0(inc: ^);
  // Before: b1 (func), A0() (ctor), B0() (ctor), A0 (class), B0 (class), ...
  // After:  b1 (func), A0 (class), B0 (class), A0() (ctor), B0() (ctor), ...
  ```
- **Potential fix:** The `MapLiteralEntry_value` / `ArgumentList_constructor_named` `CLASS` drop is mostly intentional (2020 tables inflated `CLASS` by miscounting constructors as `CLASS`), though `TablerIcons` suffers because static-member container classes don't receive a `contextType` boost. For `ConditionalExpression` / `ArgumentList_function_named`, `CLASS` beats `CONSTRUCTOR` largely because explicit `const Foo()` records `'const'` instead of `CONSTRUCTOR` while static accesses (`Colors.red`) record `CLASS` — recording `CONSTRUCTOR` for `const Foo()` (or distinguishing static-qualifier `CLASS` usages from bare `Type` literals) would restore `CONSTRUCTOR > CLASS`.

#### Keyword UX regressions in golden tests
- **`covariant` / `dynamic` beat `void` in parameter lists:**
  ```dart
  class A {
    foo(v^ Function(){}) {}
  }
  // Before: void, covariant
  // After:  covariant, void   (also in f(^) and foo(^): covariant, dynamic beat void)
  ```
  **Potential fix:** In `defaultKeywordRelevance['FormalParameterList_parameter']`, `void` (`0.009..0.014` → `500.78`) actually **still outranks** `dynamic` (`0.003..0.006` → `500.33`) and `covariant` (`0.001..0.002` → `500.11`) in LSP (`PreciseRelevance`). It only flipped in golden tests because `void` fell below `0.018` (`< 501`), so legacy `int` truncation collapses all three to `500` and `completion_printer.dart` tie-breaks alphabetically. Completing the existing `TODO(dantup)` in `completion_printer.dart:47` (sort tests by `PreciseRelevance` instead of truncated `int`) fixes this immediately.
- **`this` plummeted across method blocks & expressions:**
  ```dart
  class A {
    foo() {
      return ^
    }
  }
  // Before: true, null, false, this, const, super, switch
  // After:  null, false, true, const, super, switch, this
  ```
  In method blocks (`Block_statement`), `this` also dropped from #8–#10 to #19–#35 (`0.041..0.050 → 0.003..0.004`), and to dead last (#7) in `if (^)`.
  **Potential fix:** Mostly reflects modern Dart style (`unnecessary_this` lint), so `this` genuinely appears rarely in the training corpus; however, migrating `completion_printer.dart` off truncated `int` relevance stops `this` (`500.22`) from falling alphabetically behind zero-probability keywords (`do`, `dynamic`, `late`) in `Block_statement`.
- **`await` demoted in `async => ^`:**
  ```dart
  class A {
    foo() async => ^;
  }
  // Before: null, false, this, await, const, super, switch, true
  // After:  const, switch, null, this, true, await, false, super
  ```
  `const` (`0.008 → 0.127`) and `switch` (`0 → 0.062`) jumped to #1–#2 while `await` remained tiny (`0.004 → 0.006`), because `visitExpressionFunctionBody` pools sync and `async` arrow bodies into one `ExpressionFunctionBody_expression` location, diluting `await` across all sync `=>` functions.
  **Potential fix:** Split `ExpressionFunctionBody_expression` into sync vs. `async` locations in `relevance_table_generator.dart` (or boost `await` when completing inside an `async` body).
- **`return` dropped in `else ^`:**
  ```dart
  void f() {
    if (true) {} else ^
  }
  // Before: if, return, assert, const, do, dynamic, false, final, for, late, null, switch, throw, ...
  // After:  if, assert, const, do, dynamic, false, final, for, late, null, return, switch, throw, ...
  ```
  **Potential fix:** Same legacy `int`-truncation artifact as `covariant` vs `void` — `curly_braces_in_flow_control_structures` made unbraced `else return` rarer (`IfStatement_elseStatement['return']`: `0.095..0.145 → 0.006..0.011`, i.e., `500.61`), which truncates to `500` and sorts alphabetically behind `0.0`-probability keywords (`assert..null`) in legacy tests. In LSP (`PreciseRelevance`), `return` (`500.61`) is already still #2 right behind `if`; fixing `completion_printer.dart:47` resolves the golden test regression.
- **Other small drops & newly missing tables:** `local function` MRR dipped `0.3498 → 0.3362` (n=384, MRR@5 virtually unchanged `0.3041 → 0.3030`), `ForElement_body` dropped `5.453 → 20.166` (tiny sample n=7), and 2 rare tables became missing (`AssertStatement_message`, `PrefixExpression_--_operand`) because `GeneratedRelevanceTables.defaultMinimumSampleCount = 25` intentionally omits sparse locations rather than emitting noisy tables.

---

## Test Diff Review Summary

Across **53 modified test files**, **402 test methods** changed between 9be66f8e5ae and d123700d6fe:

| Category | Count | Summary |
|---|---:|---|
| **New / Re-enabled Unit Tests** | 2 | Added `ElementKindTest.test_extensionType`; enabled `EXTENSION_TYPE` in `RelevanceComputerTest.test_elementKind_entry_missing` |
| **Improvements** | 216 | 138 in `location/`, 78 in non-`location/` (bool conditions, `await ^`, `new ^`, pattern fields, `try`/`catch`/`finally`, `else`, `break`, `part of`, primary constructors, `late`) |
| **Regressions / Concerns** | 75 | 41 in `location/`, 34 in non-`location/` (`covariant` > `void`, `this` drop, `final`/`if` beating `f0`, `await` in `async =>`, `return` in `else`, `class` > `ctor` in ternary/named args) |
| **Neutral / Score-Only Updates** | 109 | 52 in `location/`, 57 in non-`location/` (`domain_completion_test.dart` x2, `locality_test.dart` x21, pure keyword tie-reshuffles) |
| **Total** | **402** | **All 7 verification suites (analyzer + 6 `--enable-asserts` test suites) pass** |

See [test-diff-review.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/test-diff-review.md) for the complete 53-file audit with Dart code samples.
