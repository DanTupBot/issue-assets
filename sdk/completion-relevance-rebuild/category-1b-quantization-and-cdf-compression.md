# Category 1B: `1000`-Scale Quantization & Linear Cumulative Distribution Function (CDF) Tail Compression (~125 Tests)

`FeatureComputer.weightedAverage` compresses `[0.0, 1.0]` relevance-table probabilities into just **55 integer buckets (`500..555`, `0.018` per bucket)**. Because `relevance_table_generator.dart` uses a **linear CDF**, the top 2–4 entries at skewed locations consume `80%–98%` of the probability mass, crushing valid lower-frequency keywords and element kinds into `[0.000, 0.018)` where they truncate to **`500`** (or collide at `501`/`522`) and fall back to alphabetical order.

## Relationship to [Category 1A](./category-1a-inheritance-distance-collapse.md)

Both **1A** and **1B** are caused by the `55`-bucket `[500..555]` ceiling in `weightedAverage`, but they are distinct effects:

- **Category 1B** is *cross-kind / keyword tail collapse*: linear CDF allocates too little `[0.0, 1.0]` width to tail entries, causing unrelated rare items (`< 0.018`) to collapse onto `500` or `501`.
- **Category 1A** is *within-kind `inheritanceDistance` hop collapse*: `inheritanceDistance` is nested inside `ProbabilityRange` (`0.05 * width` per hop) rather than passed as a `weightedAverage` feature, collapsing `d = 0, 1, 2` members onto `524`/`514`.

| Fix Approach | Fixes 1A? | Fixes 1B? | Interaction |
|---|---|---|---|
| **1B Proposal 1:** Noise filter + square-root (`pow(count, 0.5)`) CDF | **No** | **Yes** | Slightly narrows `FIELD`/`METHOD` ranges, so 1A Proposal 1 (or a shared high-precision fix) must be paired alongside it |
| **1B Proposal 2:** Noise filter + `÷ 7.5` divisor in `weightedAverage` | **No** | **Partial** | `FIELD` still moves `< 0.75` pts/hop and `METHOD` `< 0.35` pts/hop; tail entries `< 0.0075` still tie at `500` |
| **1A Proposal 1:** `inheritanceDistance` penalty in `weightedAverage` | **Yes** | **No** | Orthogonal to 1B; can land independently or alongside 1B Proposal 1 |
| **Shared LSP `double` sort** (+ noise filter) | **Yes** *(LSP only)* | **Yes** *(LSP only)* | Resolves both 1A and 1B in Language Server Protocol (LSP) `sortText`; legacy protocol and `[0, 1000]` tests still collapse |
| **Shared `maximumRelevance = 100000`** (+ noise filter) | **Yes** | **Yes** | `5,555` buckets resolve both 1A (`14–31` pts/hop) and 1B everywhere, at the cost of changing the `[0, 1000]` scale |

## Affected Scope (~125 Ordering Failures Across 7 Locations)

| Location | Approx. Tests | Key Collapse Symptom | Primary Test Files |
|---|---:|---|---|
| `Block_statement` keywords | ~69 | `throw`/`assert`/`switch`/`const` tie at `501`; `continue`/`while`/`break`/`this`/`late`/`dynamic`/`do` tie at `500` | `block_test.dart`, `completion_test.dart`, `if_statement_test.dart` |
| `FormalParameterList_parameter` | 21 | `void`/`dynamic`/`var`/`covariant` all truncate to `500` -> alphabetical | `parameter_list_test.dart`, `named_type_test.dart`, `argument_list_test.dart` |
| `ClassDeclaration_member` | ~20 | `set` (`499`) and `var` (`188`) truncate to `500` behind `covariant, dynamic, get, new, operator` | `class_body_test.dart`, `constructor_declaration_test.dart`, `method_declaration_test.dart` |
| `ArgumentList_function_unnamed` / `_method_unnamed` | 11 | `false`/`true`/`null`/`switch` tie at `522` (`Object`) or `500` (`dynamic`) | `argument_list_test.dart`, `completion_test.dart`, `function_expression_test.dart` |
| `ExpressionFunctionBody_expression` | 9 | `true`/`null`/`this` tie at `502`; `false`/`await`/`super` truncate to `500` | `method_declaration_test.dart`, `completion_test.dart` |
| `ConditionalExpression_*` & `IfStatement_condition` | 8 | `true`/`this`/`false`/`super`/`switch` truncate to `500` | `conditional_expression_test.dart`, `if_statement_test.dart` |
| `IfStatement_elseStatement` | 1 | `if` (`97.99%`) crushes `return` (`12` obs) to `500` (#10 alphabetically) | `if_statement_test.dart` |

*(All paths under `pkg/analysis_server/test/services/completion/dart/`.)*

## Representative Examples

### 1. `Block_statement`: `BlockInDoStatementTest.test_afterLeftBrace_beforeRightBrace_inMethod`
From `location/block_test.dart`:

```dart
class A {
  foo() {
    do {
      ^
    } while (true);
  }
}
```

- **Previous:** `return, if, final, var, super, throw, for, this, switch, try, assert, break, const, continue, do, dynamic, false, late, null, true, void, while`
- **Current:** `final, if, return, for, var, try, super, assert, const, switch, throw, break, continue, do, dynamic, false, late, null, this, true, void, while`
  *(`final > if > return > for > var > try` reflects modern Dart; `assert..throw` at `501` and `break..while` at `500` are collapses.)*

### 2. `FormalParameterList_parameter`: `ParameterListInFunctionTest.test_afterLeftParen_atEndOfFile`
From `location/parameter_list_test.dart`:

```dart
f(^
```

- **Previous:** `void (keyword), covariant (keyword), dynamic (keyword)`
- **Current:** `covariant (keyword), dynamic (keyword), void (keyword)` *(all truncated to `500`)*

### 3. `ArgumentList_function_unnamed`: `ArgumentListTest.test_booleansForObject`
From `location/argument_list_test.dart`:

```dart
void f(Object o) => f(^);
```

- **Previous:** `true (keyword), false (keyword), const (keyword), switch (keyword)`
- **Current:** `false (keyword), true (keyword), const (keyword), switch (keyword)` *(`522` and `500` ties)*

## Root Cause & Numbers

In `pkg/analysis_server/lib/src/services/completion/dart/feature_computer.dart`, `weightedAverage` sums 10 weights to `9.0` and maps `[-1, 1]` to `[0, 1]` via `(avg + 1) / 2` before multiplying by `maximumRelevance = 1000`:

```text
relevance = floor(500 + (1000 / 18) * sum(w_i * v_i)) = floor(500 + 55.556 * sum(w_i * v_i))
```

Every integer step requires **`0.018` probability**, so any keyword (`range.upper`) below `0.018` truncates to `500`:

- **`Block_statement` (`302,633` non-test obs):** `final` (22.6%), `if` (18.3%), `return` (14.8%), `FIELD` (11.1%), `LOCAL_VARIABLE` (6.4%), `METHOD` (5.0%) take `78%`. `throw` (`2,805`, `[0.025, 0.034]`), `assert` (`983`, `0.025`), `switch` (`959`, `0.021`), `const` (`739`, `0.018`) all score **`501`**; `continue` (`725`, `0.016`), `while` (`650`, `0.013`), `break` (`434`, `0.008`), `this` (`307`, `0.004`), `late` (`166`, `0.001`), `dynamic` (`33`, `0.000`), `do` (`32`, `0.000`) all score **`500`**.
- **`FormalParameterList_parameter` (`147,702`):** `CLASS`/`this`/`required`/`super` take `91%`, crushing `void` (`679`), `dynamic` (`414`), `var` (`174`), `covariant` (`168`) to **`500`**.
- **`ClassDeclaration_member` (`118,232`):** `CLASS`/`final`/`static`/`void` take `88.5%`, crushing `set` (`499`) and `var` (`188`) to **`500`**.
- **`IfStatement_elseStatement` (`2,285`):** `if` (`2,239`, `97.99%`) leaves `return` (`12`) at `[0.006, 0.011]` -> **`500`**.
- **`ArgumentList_function_unnamed` (`5,189`):** `null` (`11`), `true` (`9`), `false` (`8`) all sit in `[0.003, 0.008]`; with `contextType = 0.40` (`bool <: Object`), all score **`522`**. *(Note: `9` vs `8` out of `5,189` is also statistically a coin-flip in the corpus.)*
- **`ExpressionFunctionBody_expression` (`36,456`):** `true` (`278`), `null` (`261`), `this` (`239`) collide around `502`; `false` (`191`), `await` (`94`), `super` (`63`) truncate to **`500`**.

**Why naive `maximumRelevance = 100000` failed:** It removed the accidental `< 1.8%` noise cutoff — for instance, a single stray `switch` (`kswitch: 1`, `upper = 0.005`) in `NullAwareElement_value` (`187` obs) outranked `const`/`true`/`false`/`null` across 39 tests — while also breaking the `[0, 1000]` plugin scale.

## Fix Proposals & Corpus Simulation

Simulated scores on the regenerated `training.json` non-test counts comparing:
- **`lin18` (Current):** linear CDF, no min-count filter, divisor `18.0` (`[500..555]`)
- **`lin7.5 + min=5` (Proposal 2):** linear CDF, `count >= 5`, divisor `7.5` (`[500..633]`)
- **`sqrt18 + min=5` (Proposal 1):** `sqrt(count)` CDF, `count >= 5`, divisor `18.0` (`[500..555]`)

| Location & Entry | Raw `n` | `lin18` | `lin7.5 + min=5` | `sqrt18 + min=5` |
|---|---:|---:|---:|---:|
| **`Block_statement`** `throw` / `assert` / `switch` / `const` | 2805 / 983 / 959 / 739 | `501 / 501 / 501 / 501` | `504 / 503 / 502 / 502` | **`509 / 508 / 507 / 506`** |
| **`Block_statement`** `continue` / `while` / `break` / `this` / `late` | 725 / 650 / 434 / 307 / 166 | `500 / 500 / 500 / 500 / 500` | `502 / 501 / 501 / 500 / 500` | **`506 / 505 / 503 / 502 / 500`** |
| **`FormalParameterList`** `void` / `dynamic` / `var` / `covariant` | 679 / 414 / 174 / 168 | `500 / 500 / 500 / 500` | `501 / 500 / 500 / 500` | **`504 / 503 / 501 / 501`** |
| **`ClassDeclaration_member`** `set` / `var` | 499 / 188 | `500 / 500` | `501 / 500` | **`505 / 501`** |
| **`IfStatement_elseStatement`** `return` | 12 | `500` | `501` | **`505`** |
| **`ExpressionFunctionBody`** `true` / `null` / `this` / `false` / `await` / `super` | 278 / 261 / 239 / 191 / 94 / 63 | `502 / 502 / 501 / 500 / 500 / 500` | `506 / 505 / 504 / 501 / 500 / 500` | **`511 / 509 / 508 / 503 / 502 / 501`** |
| **`NullAwareElement_value`** `switch` (1-count outlier) | 1 | `500` | `500` *(dropped)* | **`500`** *(dropped)* |

### Proposal 1 (Recommended): Per-Entry Noise Filter + Sublinear (`pow(count, alpha)`) CDF in `relevance_table_generator.dart`
**Scope:** Fixes **1B only**; slightly narrows `FIELD`/`METHOD` ranges, so **1A Proposal 1 must be paired alongside it**.  
Drop individual entries below a threshold (e.g., `count < 5` or `< 10`), and weight CDF steps by `pow(count, 0.5)` (`alpha = 0.5–0.65`) instead of linear `count`.
- **Pros:** Zero runtime/protocol/API changes (`[0, 1000]` unchanged), cleanly drops 1-count outliers at generation time, and separates meaningful tail entries across every affected location in monotonic frequency order.
- **Cons:** Compresses top-of-table gaps relative to `contextType`, and does not solve 1A on its own (requiring 1A Proposal 1 alongside it).

### Proposal 2: Per-Entry Noise Filter + Tighter Divisor (`÷ 7.5` Reclaiming `[201..749]` Headroom)
**Scope:** **Partially fixes 1B**; **does not fix 1A** (`FIELD` still moves `< 0.75` pts/hop, `METHOD` `< 0.35` pts/hop).  
Keep linear CDF (`count >= 5`) and reduce the effective `weightedAverage` divisor (clamped inside `[201..749]` so it never collides with `Relevance.callFunction = 200` or `override = 750`).
- **Pros:** Preserves linear probabilities (`133` buckets instead of `55`).
- **Cons:** Still collapses everything `< ~0.0075` (`FormalParameterList` `dynamic/var/covariant`, `Block_statement` `this/late`, `ExpressionFunctionBody` `await/super`), leaves 1A collapsed, and shifts all numeric `relevance` assertions globally.

### Proposal 3: Decouple LSP/Internal Sort Precision (`double`) from Legacy `[0, 1000]` `int`
**Scope:** Fixes **both 1A and 1B** for LSP/VS Code clients (when paired with a noise filter); fixes **neither** for legacy protocol clients or unit tests.  
Keep a `double` score on `CandidateSuggestion` for `SuggestionCollector` / LSP `sortText`, leaving legacy `CompletionSuggestion.relevance` in `[0, 1000]`.
- **Pros:** Full floating-point tie-breaking for LSP/VS Code (resolving both 1A and 1B there) without breaking `[0, 1000]` plugins.
- **Cons:** Legacy protocol clients and `CompletionResponsePrinter` tests still see the exact same 1A and 1B integer ties unless paired with Proposal 1 or 2 (plus 1A Proposal 1).

### Proposal 4: Revisit `maximumRelevance = 100000` *With* Per-Entry Noise Filter
**Scope:** Fixes **both 1A and 1B** everywhere.
- **Pros:** `5,555` buckets resolve both 1A (`14–31` pts/hop) and 1B globally while blocking 1-count outliers like `kswitch: 1`.
- **Cons:** Breaks `[0, 1000]` `Relevance` API/plugin compatibility and requires updating hardcoded `500` / `Relevance.*` constants and numeric assertions.

### Proposal 5: Keep Current Linear CDF + `÷ 18` and Rebaseline Tests
**Scope:** Fixes neither 1B nor 1A.
- **Pros:** Zero code change; retains the `< 1.8%` cutoff implicitly.
- **Cons:** Leaves both 1A ties and 1B sorting regressions (`void` behind `covariant, dynamic`; `set` behind `covariant, dynamic, get, new, operator`; `return` at #10 in `else`; `throw` behind `assert, const, switch`).
