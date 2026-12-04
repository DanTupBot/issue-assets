# Completion Relevance Tables Rebuild v2 and Extension Type Enablement

**Branch:** `yoshi/rebuild-completion-tables-v2`  
**Before:** 2fa2d7ed23a (`yoshi/const-fix`, includes corpus hash updates from c91ede4998c and the `const`/`new` constructor table-generator fix)  
**After:** 9bc8bb065eb (`[analysis_server] Enable EXTENSION_TYPE and rebuild completion relevance tables`)  
**SDK:** Dart `3.15.0-40.0.dev` (with Flutter `3.50.1` pub resolution on all corpora)

**Supporting Reports & Raw Outputs:**
- Test Diff Audit: [test-diff-review.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/test-diff-review.md)
- Full Run Details & Location Tables: [run-details.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/run-details.md)
- Table Rebuild Log (`--verbose`): [rebuild-tables-verbose.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/rebuild-tables-verbose.log)
- Before Metrics Log (2fa2d7ed23a): [completion-metrics-before-2fa2d7ed23a.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/completion-metrics-before-2fa2d7ed23a.log)
- After Metrics Log (9bc8bb065eb): [completion-metrics-after-9bc8bb065eb.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/completion-metrics-after-9bc8bb065eb.log)

---

## Methodology and Commands

- **Pre-rebuild code changes:** Re-enabled `ElementKind.EXTENSION_TYPE` in `FeatureComputer.computeElementKind` and `FeatureComputer.computeElementKind2`, added `ElementKindTest.test_extensionType`, and uncommented the `EXTENSION_TYPE` assertions in `RelevanceComputerTest.test_elementKind_entry_missing`.
- **Training corpus:** `/home/ubuntu/completion_metrics/third_party/training` (all 20 repositories in `pkg/analysis_server/tool/code_completion/data/training.txt`, 72 context roots, **10,633** analyzed `.dart` files, **0 skipped / 0 analysis errors**).
- **Testing corpus:** `/home/ubuntu/completion_metrics/third_party/testing` (all 6 repositories in `pkg/analysis_server/tool/code_completion/data/testing.txt`, 18 context roots, **1,304** analyzed `.dart` files, **0 skipped / 0 analysis errors**), evaluating the exact same **175,553** completion sites in both runs (`172,612` successful, `2,941` unsuccessful).
- **Execution order:** Before (2fa2d7ed23a) and After (9bc8bb065eb) `completion_metrics.dart` benchmarks were executed **sequentially** on an idle container with identical CLI arguments so latency measurements are directly comparable.

```bash
# 1. Table rebuild (0:07:33.092000, 0 skipped files)
./tools/sdks/dart-sdk/bin/dart pkg/analysis_server/tool/code_completion/relevance_table_generator.dart --verbose /home/ubuntu/completion_metrics/third_party/training

# 2. Before & After completion_metrics (1:38:46.661000 before, 1:36:40.317000 after, 0 skipped files)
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

| Metric | Before (2fa2d7ed23a) | After (9bc8bb065eb) | Delta | Result |
|---|---:|---:|---:|---|
| **MRR (all completions)** | 0.340842 | **0.362210** | **+0.021368 (+6.27%)** | **better** |
| **Inverse MRR (all)** | 2.934 | **2.761** | **-0.173** | **better** |
| **MRR@5 (all)** | 0.319688 | **0.339903** | **+0.020215 (+6.32%)** | **better** |
| **Inverse MRR@5 (all)** | 3.128 | **2.942** | **-0.186** | **better** |
| **MRR (successful)** | 0.346650 | **0.368381** | **+0.021731 (+6.27%)** | **better** |
| **Inverse MRR (successful)** | 2.885 | **2.715** | **-0.170** | **better** |
| **Successful completions** | 172,612 (98.32%) | 172,612 (98.32%) | 0 | unchanged |
| **Unsuccessful completions** | 2,941 (1.68%) | 2,941 (1.68%) | 0 | unchanged |
| **`chars_before_top` (mean)** | 2.538 | **2.418** | **-0.120 (-4.73%)** | **better** |
| **`chars_before_top_five` (mean)** | 1.004 | **0.968** | **-0.036 (-3.59%)** | **better** |
| **`insertion_length_theoretical` (mean)** | 6.489 | **6.609** | **+0.120 (+1.85%)** | **better** |
| **Latency mean (ms)** | 32.190 | **31.589** | **-0.601 ms (-1.87%)** | **better** |
| **Latency p50 / p90 / p95 (ms)** | 29 / 70 / 83 | **29 / 69 / 81** | **0 / -1 / -2 ms** | **better** |
| **Latency max (ms)** | 4,144 | **3,148** | **-996 ms (-24.03%)** | **better** |

---

## Per-Group Breakdown

| Group | Count | Before MRR | After MRR | Delta | Before MRR@5 | After MRR@5 | Result |
|---|---:|---:|---:|---:|---:|---:|---|
| **`enum`** | 6,290 | 0.219353 | **0.369271** | **+0.149918 (+68.35%)** | 0.200090 | **0.349815** | **better** |
| **`local variable`** | 24,225 | 0.566359 | **0.667476** | **+0.101117 (+17.85%)** | 0.552432 | **0.656451** | **better** |
| **`top level member`** | 13,389 | 0.057120 | **0.070351** | **+0.013231 (+23.16%)** | 0.041570 | **0.050617** | **better** |
| **`parameter`** | 19,815 | 0.658077 | **0.668095** | **+0.010018 (+1.52%)** | 0.647683 | **0.656920** | **better** |
| **`static member`** | 21,769 | 0.365886 | **0.370321** | **+0.004435 (+1.21%)** | 0.340425 | **0.344818** | **better** |
| **`instance member`** | 70,630 | 0.312804 | **0.313067** | **+0.000263 (+0.08%)** | 0.283372 | 0.281102 | **better** |
| **`extension`** | 274 | 0.003053 | **0.003109** | **+0.000056 (+1.83%)** | 0.001642 | 0.001642 | **better** |
| **`unknown`** | 337 | 0.567399 | 0.567399 | +0.000000 (+0.00%) | 0.534471 | 0.534471 | unchanged |
| **`mixin`** | 92 | 0.000572 | 0.000342 | -0.000230 (-40.21%) | 0.000000 | 0.000000 | **worse** |
| **`prefix`** | 520 | 0.002356 | 0.002052 | -0.000304 (-12.90%) | 0.000000 | 0.000000 | **worse** |
| **`class`** | 14,844 | 0.035752 | 0.027245 | -0.008507 (-23.79%) | 0.023856 | 0.013646 | **worse** |
| **`local function`** | 427 | 0.349388 | 0.335943 | -0.013445 (-3.85%) | 0.305660 | 0.303942 | **worse** |

---

## Things That Got Better

### Boolean conditions in if statements and logical expressions
- `IfStatement_condition`: inv MRR **7.052 → 2.025** (**+1,595.37** RR across 4,532 sites — #1 impact overall); `IfElement_condition`: inv MRR **6.916 → 4.635** (**+42.05** RR); `BinaryExpression_||_rightOperand`: inv MRR **2.586 → 2.278** (**+41.04** RR).
- `LOCAL_VARIABLE` (`0.481..1.000`) and `PARAMETER` (`0.263..0.481`) moved well ahead of `FIELD` (`0.672..1.000 → 0.061..0.263`) in `IfStatement_condition`, driving most of the huge **`local variable` (+17.85%)** gain and fixing tests where non-`bool` fields previously beat `false`/`true` or `bool` locals/fields trailed keywords:
  ```dart
  class Foo {
    bool flag = true;
    int myField = 7;
    void m() {
      while (^flag) {} // Before: true, flag          -> After: flag, true
      if (^) {}        // Before: myField, false, true -> After: false, true, myField
    }
  }
  ```

### Effects of the const and constructor fix across default values conditionals and named arguments
- Commit 2fa2d7ed23a restored `_leftMostElement` stepping into `InstanceCreationExpression.constructorName` and recording both `CONSTRUCTOR`/`PREFIX` and `'const'` when a leading `const` or `new` keyword is present. Compared to the v1 rebuild (bf78a27edc3), this cleanly fixed the `CONSTRUCTOR` vs `CLASS` ordering regressions across all targeted expression locations:
  - **`ArgumentList_constructor_named`**: inv MRR **3.676 → 3.153** (**+600.68** RR across 13,312 sites — #2 improvement overall). `PARAMETER` (`0.788..1.000`), `LOCAL_VARIABLE` (`0.606..0.788`), `CONSTRUCTOR` (`0.457..0.606`), and `FIELD` (`0.325..0.457`) all outrank bare `CLASS` (`0.218..0.325`), with `'const'` at `0.144..0.177`.
  - **`ArgumentList_constructor_unnamed`**: inv MRR **3.822 → 3.644** (**+58.74** RR across 4,596 sites). `CONSTRUCTOR` (`0.233..0.319`) overtook `CLASS` (`0.768..1.000 → 0.192..0.233`), turning all 9 unnamed constructor-argument completion tests into clear wins.
  - **`ConditionalExpression_thenExpression` & `ConditionalExpression_elseExpression`**: inv MRR **5.810 → 5.360** (**+17.48** RR) and **5.450 → 4.746** (**+31.06** RR). In v1, `CLASS` had overtaken `CONSTRUCTOR` (`0.366..0.475` vs `0.277..0.366` in `then`; `0.342..0.437` vs `0.178..0.255` in `else`), regressing 6 golden tests; in v2, `CONSTRUCTOR` (`0.377..0.499` then; `0.351..0.451` else) cleanly outranks `CLASS` (`0.269..0.377` then; `0.257..0.351` else), eliminating all 6 v1 test regressions.
  - **`ArgumentList_function_named`**: inv MRR **2.487 → 2.229** (**+6.33** RR). `CONSTRUCTOR` (`0.112..0.138`) moved back above `CLASS` (`0.087..0.112`) with `'const'` at `0.169..0.199` (in v1, `CLASS` `0.077..0.095` beat `CONSTRUCTOR` `0.018..0.031`).
  - **`DefaultFormalParameter_defaultValue`**: `CONSTRUCTOR` was restored as the #1 element kind (`0.132..0.256` shipping, `0.145..0.254` test) after being completely absent in v1, recovering part of the v1 MRR drop (inv MRR improved from v1's `2.418` to `2.165`; see [Default parameter values still rank booleans and const ahead of constructors](#default-parameter-values-still-rank-booleans-and-const-ahead-of-constructors) for the remaining keyword caveat).
  - **`BinaryExpression_??_rightOperand`**: inv MRR **5.725 → 5.588** (**+2.78** RR); `CONSTRUCTOR` (`0.268..0.353`) outranks `CLASS` (`0.121..0.189`), while `'const'` rose from `0.009..0.017` to `0.541..0.639`.
  - **`new ^` / `const ^` prefixed constructors**: Across 11 tests in `library_prefix_test.dart`, `imported_reference_test.dart`, and `completion_test.dart`, qualified constructor invocations (`m0.Point`, `t0.A`, `json.JsonCodec`) now rank ahead of bare import prefixes (`m0`, `t0`, `json`).
  ```dart
  class A0 { A0(void Function() fn); }
  class B0 { B0(); }
  void f(bool cond) {
    new A0(^);         // Before: A0 (class), B0 (class), A0(), B0()
                       // After:  A0(), B0(), A0 (class), B0 (class)
    var x = cond ? ^;  // v1 regressed bare class > constructor; v2 keeps constructor > class
  }
  ```

### Dart 3 pattern and switch tables populated
- `SwitchPatternCase_pattern`: inv MRR **4.266 → 1.228** (**+522.51** RR across 901 sites — #3 impact); `SwitchExpression_pattern`: inv MRR **2.836 → 1.049** (**+351.40** RR across 585 sites — #4 impact).
- 16 previously missing Dart 3 / modern tables are now populated, led by `SwitchPatternCase_pattern` and `SwitchExpression_pattern` where `ENUM` (`0.292..1.000` / `0.307..1.000`) and `CLASS` dominate — explaining the **`enum` MRR surge (+68.35%)**.
- `PatternField_pattern` enables `inheritanceDistance` so direct subclass fields/getters rank ahead of inherited superclass members in object patterns, and moves destructured bindings ahead of `final`/`var`:
  ```dart
  void f(({int f01, String f02, double g01}) x0) {
    if (x0 case (: ^)) {}
    // Before: String f02, double g01, final, int f01, var
    // After:  String f02, double g01, int f01, final, var
  }
  ```

### Named annotations method arguments initializers and await expressions
- `ArgumentList_annotation_named`: inv MRR **51.699 → 1.641** (**+73.76** RR, 125 sites); `ArgumentList_method_unnamed`: **1.866 → 1.845** (**+109.48** RR, 17,948 sites); `ArgumentList_method_named`: **2.130 → 2.040** (**+73.18** RR); `PropertyAccess_propertyName`: **2.452 → 2.443** (**+68.07** RR); `AssignmentExpression_rightHandSide`: **2.471 → 2.357** (**+45.18** RR); `VariableDeclaration_initializer`: **4.328 → 4.192** (**+39.22** RR); `ExpressionFunctionBody_expression`: **4.946 → 4.656** (**+39.19** RR); `AwaitExpression_expression`: **3.784 → 3.634** (**+38.10** RR); `ConstructorDeclaration_initializer`: **1.441 → 1.099** (**+37.14** RR).
- In `ConstructorDeclaration_initializer`, `FIELD` (`0.491..1.000`) now ranks #1 ahead of `super` (`0.148..0.491`); in `AwaitExpression_expression`, `METHOD` (`0.737..1.000`) moved ahead of `CLASS` (`0.578..0.737`), promoting `Future`-returning methods:
  ```dart
  class A {
    int f0;
    A() : ^;          // Before: super, f0, assert, this -> After: f0, super, assert, this
  }
  class B0 {
    Future a0() async => 0;
    void f() async {
      await ^         // Before: B0 (class), a0 (method) -> After: a0 (method), B0 (class)
    }
  }
  ```

### Collection control flow post-clause locations and separate test tables
- Separate test tables (`defaultTestElementKindRelevance` with 135 locations and `defaultTestKeywordRelevance` with 108 locations) are no longer aliases of the shipping tables.
- Dedicated post-clause and collection tables significantly improve keyword ergonomics:
  - `TryStatement_catch`: `finally` (#15 → #3), `catch` (#10 → #5), and `on` (#18 → #6) promoted after `try {} catch (e) {} ^`.
  - `IfElement_afterThen` and `IfStatement_afterThen`: `else` promoted to #1 in `[if (true) i ^]` and #4 in `if (true) {} ^`.
  - `ListLiteral_element`, `SetOrMapLiteral_element`, `ForElement_body`, and `IfElement_elseElement`: `if` and `for` collection control-flow keywords (and `const` in lists) rank above type-incompatible `false`/`null`/`true`.
  - `ClassDeclaration_member`, `ExtensionDeclaration_member`, `PrimaryConstructorDeclaration_fieldType`, `FormalParameterList_parameter`: `void` > `static` and `late` up (#10 → #5) in class bodies, `static` #8 → #2 in extension bodies, `final`/`super`/`var`/`this` above `covariant`/`dynamic`/`void` in primary constructors, and `required`/`super` promoted in constructor parameters.
  - `compilation_unit_test.dart`: `par^` at BOF ranks `part of '^';` #1 ahead of `part '^';`.
  ```dart
  void f(int i) {
    var xs = [if (true) i ^]; // Before: false, null, true, const, else -> After: else, false, null, true
    try {} catch (e) {} ^     // Before: return, if, final, ...       -> After: return, if, finally, final, catch, on
  }
  ```

### Extension types re-enabled across shipping and test tables
- `ElementKind.EXTENSION_TYPE` is re-enabled in `FeatureComputer.computeElementKind` and `computeElementKind2` and populated in **51 shipping** and **24 test** table locations (top shipping weights in `ExtensionTypeDeclaration_member` `0.054..0.126`, `ImplementsClause_interface` `0.026..0.098`, `HideCombinator_hiddenName` `0.045..0.065`, and `ExtensionOnClause_extendedType` `0.029..0.047`).
- Both `ElementKindTest.test_extensionType` and `RelevanceComputerTest.test_elementKind_entry_missing` are enabled and passing.

---

## Things That Got Worse and Caveats

### Statement blocks prioritize keywords and top-level variables over fields and functions
- `Block_statement`: inv MRR **4.379 → 4.562** (**-107.74** RR across 11,761 sites — #1 regression). `SwitchMember_statement`: **2.728 → 2.883** (**-8.55** RR). `IfStatement_thenStatement`: **2.898 → 3.020** (**-2.33** RR).
- `final` (`0.780..1.000`) and `if` (`0.605..0.780`) jumped above `FIELD` (`0.661..0.802 → 0.346..0.465`), `assert`/`const` jumped above `CONSTRUCTOR`, `for` (`0.140..0.162`) and `TOP_LEVEL_VARIABLE` (`0.118..0.140`) moved above `FUNCTION` (`0.098..0.118`), and `this` dropped (`0.041..0.050 → 0.003..0.004`, falling below `null` in 14 `block_test.dart` tests).
- **Measurement caveat:** `completion_metrics` does not score most statement-starter keywords (`final`, `if`, `for`), so higher keyword weights mechanically push measured identifiers down. However, it also causes two real UX issues: fuzzy-matched `if` beating prefix-matching fields on `f^`, and bare top-level variables beating callable functions inside `{ ^ }`:
  ```dart
  class Primary() {
    late final String f0;
    this { f^ }
    // Before: f0 (field), if, final, for, false
    // After:  final, if, f0 (field), for, false
  }

  int T0 = 0, m0 = 0;
  void F0() {}
  void f() { ^ }
  // Before: A0 (class), F0 (functionInvocation), T0 (topLevelVariable), m0 (topLevelVariable)
  // After:  A0 (class), T0 (topLevelVariable), m0 (topLevelVariable), F0 (functionInvocation)
  ```
- **Potential fix:** Boost exact-prefix matches ahead of fuzzy subsequence matches (preventing `if` from beating `f0` on `f^`), and evaluate lowering `keyword` feature weight slightly relative to `elementKind` (or penalizing non-statement `TOP_LEVEL_VARIABLE` vs `FUNCTION` in `Block_statement`).

### Default parameter values still rank booleans and const ahead of constructors
- `DefaultFormalParameter_defaultValue`: inv MRR **1.267 → 2.165** (**-26.84** RR across 82 sites).
- While commit 2fa2d7ed23a restored `ElementKind.CONSTRUCTOR` as #1 element kind (`0.132..0.256`, recovering part of v1's `2.418`), `false` (`0.640..1.000`), `const` (`0.430..0.640`), and `true` (`0.256..0.430`) still carry higher raw frequencies in the training corpus, while `CLASS` dropped from `0.719..1.000` to `0.039..0.079`. When `contextType` does not match a specific class (or in `completion_metrics` where keywords are unmeasured), these keywords push constructor/class identifiers down:
  ```dart
  class MyConfig { const MyConfig(); }
  void configure({Object value = ^}) {}
  // Before: MyConfig (class), MyConfig(), false, const, true
  // After:  false, const, true, MyConfig(), MyConfig (class)
  ```
- **Potential fix:** Attenuate `keyword` weight slightly vs `elementKind`/`contextType` in `DefaultFormalParameter_defaultValue` (typed defaults like `MyConfig c = ^` already stay above via `contextType`).

### Logical AND string interpolation and async arrow bodies
- `BinaryExpression_&&_rightOperand`: inv MRR **2.117 → 2.206** (**-21.52** RR, 1,129 sites); `InterpolationExpression_expression`: inv MRR **2.028 → 2.047** (**-11.75** RR, 2,567 sites). Both shifted top weight from `FIELD` (`0.382..1.000 → 0.087..0.322` and `0.689..1.000 → 0.096..0.266`) to `LOCAL_VARIABLE` (`0.561..1.000` and `0.580..1.000`).
- Additionally, while `ExpressionFunctionBody_expression` improved overall (`+39.19` RR), `await` dropped from #4 to #6 inside `async => ^` because `ExpressionFunctionBody_expression` is not conditioned on `async`:
  ```dart
  class A {
    final bool isReady = true;
    bool test(bool localFlag) => localFlag && ^;
    // Before: isReady (field) outranked localFlag (parameter/local)
    // After:  localFlag (local/parameter) outranks isReady (field)

    Future<int> foo() async => ^;
    // Before: null, false, this, await, const, super, switch, true
    // After:  const, switch, null, true, this, await, false, super
  }
  ```
- **Potential fix:** The `FIELD` vs `LOCAL_VARIABLE` shift in `&&` and `"${^}"` reflects genuine training corpus distributions; for `async => ^`, split `ExpressionFunctionBody_expression_async` in `CompletionLocation` (or apply a small boost to `await` inside `async` arrow bodies).

### Top-level function named arguments index expressions and is targets
- Top-level function calls like `b0(inc: ^)` are parsed as `MethodInvocation` in AST, so completion maps them to `ArgumentList_method_named` rather than `ArgumentList_function_named`. In `ArgumentList_method_named`, `CLASS` (`0.190..0.257`) sits slightly above `CONSTRUCTOR` (`0.142..0.190`), whereas in `ArgumentList_function_named` `CONSTRUCTOR` (`0.112..0.138`) beats `CLASS` (`0.087..0.112`).
- In `IndexExpression_index` (`f0[^]`), `CLASS` (`0.130..0.181`) moved above `TOP_LEVEL_VARIABLE` (`0.039..0.068`), pushing unrelated classes ahead of `int` top-level variables (`IndexExpression_index` regressed slightly **1.390 → 1.393**, `-1.49` RR).
- In `IfStatement_condition` / `IsExpression_target` (`if (^ is A0)`), `CLASS` (`0.045..0.061`) rose above `FUNCTION` (`0.031..0.045`), putting `Object (class)` ahead of `f1()`.
  ```dart
  class A0 {}
  int T0 = 0;
  void b0({void Function()? inc}) {}
  void f(List list) {
    b0(inc: ^);
    // Before: A0(), A0 (class)
    // After:  A0 (class), A0()

    list[^];
    // Before: T0 (int), A0 (class)
    // After:  A0 (class), T0 (int)

    if (^ is A0);
    // Before: A0(), f1(), Object (class)
    // After:  A0(), Object (class), f1()
  }
  ```
- **Potential fix:** Route top-level `MethodInvocation`s to `ArgumentList_function_named` in `CompletionLocation`, and weight `contextType` (`int`) higher than `elementKind` in `IndexExpression_index`.

### Low-probability keywords collapsing into the 500 alphabetical bucket
- Legacy integer scores truncate `PreciseRelevance` via `truncate()` (`0..1000`), so entries whose probability drops below ~`0.018` collapse into the `500` tie bucket and sort alphabetically (note that LSP `sortText` uses `scaleAndRound(_sortTextScale)` and `completion_metrics` uses `PreciseRelevance`, so this mainly affects legacy protocol / `CompletionDriver` tests):
  - `true` (`0.024 → 0.008` in `ConditionalExpression_thenExpression`; `0.018 → 0.011` in `ArgumentList_method_unnamed`) fell to `500` behind `false`, `null`, `switch`.
  - `return` (`0.145 → 0.012` in `IfStatement_elseStatement`) fell behind `assert..null` after `else`.
  - `for` (`0.022 → 0.017` in `SwitchMember_statement`) fell behind `dynamic, false`.
  ```dart
  void f() { foo(^); }
  // Before: const (501), true (501), false (500), null (500), switch (500)
  // After:  const (501), false (500), null (500), switch (500), true (500)

  void g() { if (true) {} else ^ }
  // Before: if, return (508), assert, const, ...
  // After:  if, assert, const, ..., null, return (500), switch
  ```
- **Potential fix:** Preserve `PreciseRelevance` sorting in `CompletionDriver` / legacy sorting where applicable, or avoid truncating small non-zero probabilities to identical `500` integers.

### Top-level directives partial prefixes and extension type representation fields
- At `CompilationUnit_start` (BOF), `class..abstract` and `part of '^';` (`0.095..0.112`) now outrank `export '^';` (`0.050..0.064`), `library` (`0.026..0.038`), and `part '^';` (`0.001..0.015 → missing`), and `void` fell behind `final` and `enum` in `CompilationUnit_declaration`.
- Partial prefixes (`b^`, `i^`, `void f() a^`) allow high-frequency fuzzy matches (`abstract`/`library` over `base`, `final`/`void` over `interface`, `late` over `async`/`async*`) to beat exact prefixes.
- Inside `extension type E(^)`, `PrimaryConstructorDeclaration_fieldType` brings `final` (#2) and `var` (#4) ahead of `covariant`/`dynamic`/`void`, but also promotes invalid `super` (#3) and `this` (#5) ahead of them:
  ```dart
  b^
  // Before: abstract, base, library
  // After:  abstract, library, base

  void f() a^
  // Before: class, ..., abstract, async, async*
  // After:  class, ..., abstract, late, async, async*

  extension type E(^) {}
  // Before: covariant, dynamic, final, super, this, var, void
  // After:  final, super, var, this, covariant, dynamic, void
  ```
- **Potential fix:** Boost exact prefix matches over fuzzy subsequence matches, and filter out `super`/`this` inside `extension type` representation fields (or split `PrimaryConstructorDeclaration_fieldType` for extension types).

### Minor expression location shifts and overall class group MRR
- Remaining small regressions in the top 15 by RR weight: `SpreadElement_expression` (**2.034 → 2.165**, `-4.05` RR), `SwitchExpressionCase_expression` (**2.016 → 2.482**, `-3.45` RR, 37 sites), `ForElement_body` (**3.658 → 5.260**, `-1.25` RR, 15 sites where `if` jumped to `0.420..0.674`), and `RecordLiteral_fields` (**1.482 → 1.496**, `-0.97` RR).
- Overall `class` group MRR fell **0.035752 → 0.027245** (`-23.79%`), because expression locations (`ArgumentList_*`, `ConditionalExpression_*`, `AssignmentExpression_rightHandSide`, `IfStatement_condition`, etc.) intentionally stopped ranking bare `CLASS` names ahead of `CONSTRUCTOR`, `LOCAL_VARIABLE`, `PARAMETER`, and `ENUM`:
  ```dart
  void f(List<int> items) {
    var xs = [for (var e in items) ^];
    // Before: false, null, true, if, const, for, switch
    // After:  if, false, null, true, for, const, switch
  }
  ```
- **Potential fix:** The `class` MRR drop is the intended trade-off of preferring constructors/locals/parameters in value expressions (which drove the +6.27% overall MRR gain); small-sample Dart 3 locations (`SwitchExpressionCase_expression`, `ForElement_body`) will tighten as more Dart 3 code enters the training corpus.

---

## Test Diff Summary

Across **52 modified test files**, **392 test methods** changed between 2fa2d7ed23a and 9bc8bb065eb (`221` across 39 files in `services/completion/dart/location/`, `171` across 13 other test files) — see [test-diff-review.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/test-diff-review.md) for the complete per-file and per-method audit.

| Category | `location/` (39 files) | Non-`location/` (13 files) | Total (52 files) |
|---|---:|---:|---:|
| **New / Re-enabled Unit Tests** | 0 | 2 | **2** |
| **Improvements** | 125 | 57 | **182** |
| **Regressions / Concerns (incl. mixed)** | 50 | 31 | **81** |
| **Neutral / Score-Only Updates** | 46 | 81 | **127** |
| **Total** | **221** | **171** | **392** |
