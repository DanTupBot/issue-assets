# Category 1A: `inheritanceDistance` Collapse in `Block_statement` (11 Tests)

When completing inside a method or constructor body (`Block_statement`), fields, getters, setters, and methods on the enclosing class (`d = 0`), direct supertypes/mixins/interfaces (`d = 1`), and grandparents (`d = 2`) all collapse onto the **same integer score (`524` for fields; `514` for methods)**. Sorting falls back to alphabetical, placing grandparent members (`f0`, `f1`, `f2`) ahead of direct interface/mixin members (`i0`, `m0`).

## Relationship to [Category 1B](./category-1b-quantization-and-cdf-compression.md)

Both **1A** and **1B** stem from `weightedAverage` compressing `[0.0, 1.0]` relevance-table probabilities into just **55 integer buckets (`500..555`, `0.018` per bucket)** on the `[0, 1000]` scale:

- **Category 1B** is *cross-kind / keyword tail collapse*: a linear cumulative distribution function (CDF) crushes rare entries into `[0.000, 0.018)`, truncating them to `500`.
- **Category 1A** is *within-kind `inheritanceDistance` hop collapse*: `RelevanceComputer.computeScore` does not pass `inheritanceDistance` into `weightedAverage`, instead scaling `elementKind` inside its own `ProbabilityRange` width (`0.05 * width` per hop, or `< 0.35` integer points).

| Fix Approach | Fixes 1A? | Fixes 1B? | Interaction |
|---|---|---|---|
| **1A Proposal 1:** `inheritanceDistance` penalty in `weightedAverage` | **Yes** | No | Orthogonal to 1B; pairs cleanly with 1B Proposal 1 |
| **1B Proposal 1:** Noise filter + square-root (`pow(count, 0.5)`) CDF | **No** | **Yes** | Slightly narrows `FIELD`/`METHOD` ranges, making 1A Proposal 1 (or a shared high-precision fix) mandatory |
| **1B Proposal 2:** Noise filter + `÷ 7.5` divisor in `weightedAverage` | **No** | **Partial** | `FIELD` still moves `< 0.75` pts/hop and `METHOD` `< 0.35` pts/hop; tail entries `< 0.0075` still tie at `500` |
| **Shared LSP `double` sort** (+ noise filter) | **Yes** *(LSP only)* | **Yes** *(LSP only)* | Resolves both 1A and 1B in Language Server Protocol (LSP) `sortText`; legacy protocol and `[0, 1000]` tests still collapse |
| **Shared `maximumRelevance = 100000`** (+ noise filter) | **Yes** | **Yes** | `5,555` buckets resolve both 1A (`14–31` pts/hop) and 1B everywhere, at the cost of changing the `[0, 1000]` scale |

## Affected Tests (11)

All 11 failures are ordering-only diffs (`0` suggestion-set changes):

- `pkg/analysis_server/test/services/completion/dart/declaration/local_reference_test.dart`:
  - `LocalReferenceTest.test_block_inherited_imported`
  - `LocalReferenceTest.test_block_inherited_imported_from_constructor`
  - `LocalReferenceTest.test_block_inherited_imported_from_method`
  - `LocalReferenceTest.test_block_inherited_local`
  - `LocalReferenceTest.test_block_inherited_local_from_constructor`
  - `LocalReferenceTest.test_block_inherited_local_from_method`
- `pkg/analysis_server/test/services/completion/dart/declaration/imported_reference_test.dart`:
  - `ImportedReferenceTest.test_block_inherited_imported`, `test_block_inherited_local`
- `pkg/analysis_server/test/services/completion/dart/declaration/type_member_test.dart`:
  - `TypeMemberTest.test_block_inherited_imported`, `test_block_inherited_local`
- `pkg/analysis_server/test/services/completion/dart/location/block_test.dart`:
  - `BlockInMethodBodyTest.test_afterLeftBrace_beforeRightBrace` *(also affected by Category 1B)*

## Example: `LocalReferenceTest.test_block_inherited_imported`

From `pkg/analysis_server/test/services/completion/dart/declaration/local_reference_test.dart`:

```dart
// b.dart
class F {
  var f0;
  f3() { _pf; }
  get f1 => 0;
  set f2(fx) {}
  var _pf;
}
class E extends F { var e0; e1() {} }
class I { int i0 = 0; i1() {} }
class M { var m0; int m1() => 0; }

// test.dart
import 'b.dart';
class A extends E implements I with M {
  a() {
    ^
  }
}
```

- **Previous list (old tables):** `e0 (field), i0 (field), m0 (field), f0 (field), f1 (getter), f2 (setter), e1 (methodInvocation), f3 (methodInvocation), i1 (methodInvocation), m1 (methodInvocation)`
  *(Direct fields `e0, i0, m0` ranked strictly before grandparent `f0, f1, f2`; `METHOD` was already tied, so `f3` already sorted before `i1, m1`.)*
- **Current list (new tables):** `e0 (field), f0 (field), f1 (getter), f2 (setter), i0 (field), m0 (field), e1 (methodInvocation), f3 (methodInvocation), i1 (methodInvocation), m1 (methodInvocation)`
  *(All fields/getters/setters now tie at `524` and sort alphabetically.)*

## Root Cause & Score Math

In `pkg/analysis_server/lib/src/services/completion/dart/relevance_computer.dart`, `computeScore` passes `localVariableDistance` directly to `weightedAverage` (weight `1.0` = `55.56` points total, `~5.56` points on the first hop), whereas `inheritanceDistance` is only folded into `elementKind` via `ProbabilityRange.conditionalProbability`:

```text
elementKind(d) = middle + (width / 2) * 0.9^d
relevance      = floor(500 + (1000 / 18) * sum(w_i * v_i))
               = floor(500 + 55.556 * sum(w_i * v_i))
```

Thus the `d = 0 -> 1` hop shifts `elementKind` by only `0.05 * width`, or **`2.78 * width` integer points**. In `Block_statement` (`302,633` non-test corpus observations):

| Entry | Count | Share | `ProbabilityRange` | `width` | `d=0 -> 1` Delta |
|---|---:|---:|---|---:|---:|
| `ElementKind.FIELD` | 33,501 | 11.07% | `[0.332, 0.443]` | 0.111 | 0.31 pts |
| `ElementKind.METHOD` | 15,094 | 4.99% | `[0.218, 0.268]` | 0.050 | 0.14 pts |

- `FIELD` (`contextType = 0.0`): `d=0` (`524.61`), `d=1` (`524.30`), `d=2` (`524.03`) all truncate to **`524`** (`d=3` drops to `523.78 -> 523`).
- `METHOD` (`[0.218, 0.268]`): `d=0, 1, 2` all truncate to **`514`**.
- *(The old table only passed for fields by luck: `FIELD` sat at `[0.661, 0.802]`, where `544.16` and `543.81` straddled an integer boundary.)*

## Fix Proposals

### Proposal 1 (Recommended): Add a Non-Positive `inheritanceDistance` Penalty Feature to `weightedAverage`
**Scope:** Fixes **1A only**; does not fix 1B (combines cleanly with 1B Proposal 1).  
Pass `0.9^d - 1.0` in `[-1.0, 0.0]` (`d=0 -> 0.0`, `d=1 -> -0.10`, `d=2 -> -0.19`) for instance members (`0.0` for non-members) in `weightedAverage` with a small weight such as `0.25`. On `FIELD` (`524`), scores separate cleanly (`d=0: 524`, `d=1: 523`, `d=2: 521`, `d=3: 520`).
- **Pros:** Guarantees strict `d=0 > d=1 > d=2 > d=3` separation across all member kinds (`FIELD` and `METHOD`) and all locations, stays inside `[0, 1000]`, and never boosts `d=0` members above keywords/locals.
- **Cons:** Adds one weight parameter to `FeatureComputer`; lowers `d >= 1` inherited members (such as `Object` methods) by 1–4 points relative to non-members (needs `completion_metrics` check).

### Proposal 2: Mirror `localVariableDistance` as a Positive `[0.0, 1.0]` Feature
**Scope:** Fixes **1A only**; does not fix 1B.  
Pass `0.9^d` directly with weight `1.0`, matching `localVariableDistance`.
- **Pros:** Symmetric with `localVariableDistance`; ~5.56 points per hop.
- **Cons:** **Severe rank distortion** — adds `+55` to all `d=0` instance members, pushing enclosing fields/methods (`579`) far above `final` (`555`), `if` (`543`), `return` (`532`), and many constructors/parameters.

### Proposal 3: Address Both via Precision Scaling Instead of Adding a Feature
**Scope:** Split by approach — Category 1B's `[0, 1000]` fixes (`sqrt` CDF / `÷ 7.5`) **do not fix 1A**; LSP `double` sort fixes **both 1A and 1B** in LSP clients only; `maximumRelevance = 100000` (+ noise filter) fixes **both 1A and 1B** everywhere.
- **Pros:** High-precision scaling (`100000` + noise filter, or LSP `double` sorting) solves both 1A and 1B together with one mechanism.
- **Cons:** Category 1B's square-root CDF or `÷ 7.5` alone **fails** to fix 1A (`FIELD` still moves `< 0.75` pts/hop, `METHOD` `< 0.35` pts/hop); LSP-only `double` sort leaves 1A and 1B collapsed in legacy protocol clients and unit tests; `100000` changes the `[0, 1000]` plugin API.

### Proposal 4: Accept Integer Ties and Rebaseline the 11 Tests
**Scope:** Fixes neither 1A nor 1B. Leave scoring unchanged and update expectations to alphabetical among `d = 0..2`.
- **Pros:** Zero code risk.
- **Cons:** Grandparent / `Object` members frequently sort ahead of direct superclass, mixin, and `this` members whenever their names come earlier alphabetically.
