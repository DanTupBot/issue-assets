# Category 2: `SwitchExpressionCase_expression` — `PARAMETER > LOCAL_VARIABLE` (11 Tests)

In a `switch` expression arm that **binds pattern variables** (`var v01 => ^` or `(var a11, var a12) => ^`), enclosing formal parameters (`p01`, `a01`) rank ahead of the pattern variables just bound on the left of `=>`. `SwitchExpressionCase_expression` pools pattern-binding arms together with much more common enum/value arms (`MyEnum.foo => param.bar`), where `ElementKind.PARAMETER` occurs nearly twice as often as `ElementKind.LOCAL_VARIABLE`.

## Affected Tests (11)

All 11 failures are ordering-only diffs (`0` suggestion-set changes):

- `pkg/analysis_server/test/services/completion/dart/location/switch_expression_test.dart`:
  - `SwitchExpressionTest.test_body_afterArrow_newVar`
- `pkg/analysis_server/test/services/completion/dart/declaration/pattern_variable_test.dart`:
  - `PatternVariableTest.test_logicalAnd_switchExpression_intersecting` (`_partial`)
  - `PatternVariableTest.test_logicalAnd_switchExpression_nonIntersecting` (`_partial`)
  - `PatternVariableTest.test_logicalOr_switchExpression_intersecting` (`_partial`)
  - `PatternVariableTest.test_logicalOr_switchExpression_nonIntersecting` (`_partial`)
  - `PatternVariableTest.test_switchExpressionCase_same` (`_partial`)

## Example: `SwitchExpressionTest.test_body_afterArrow_newVar`

From `pkg/analysis_server/test/services/completion/dart/location/switch_expression_test.dart`:

```dart
int f(Object p01) {
  return switch (p01) {
    var v01 => ^
  };
}
```

- **Previous list (old tables):** `v01 (localVariable), p01 (parameter), const (keyword), switch (keyword)`
- **Current list (new tables):** `p01 (parameter), v01 (localVariable), const (keyword), switch (keyword)`

## Root Cause & Score Math

In the regenerated non-test `SwitchExpressionCase_expression` table (`4,569` observations):

| Kind | Count | Share | `ProbabilityRange` | `middle` | `width` |
|---|---:|---:|---|---:|---:|
| `ElementKind.PARAMETER` | 874 | 19.13% | `[0.809, 1.000]` | 0.9045 | 0.191 |
| `ElementKind.CONSTRUCTOR` | 545 | 11.93% | `[0.689, 0.809]` | 0.7490 | 0.120 |
| `ElementKind.ENUM` | 500 | 10.94% | `[0.580, 0.689]` | 0.6345 | 0.109 |
| `ElementKind.LOCAL_VARIABLE` | 480 | 10.51% | `[0.475, 0.580]` | 0.5275 | 0.105 |

*(In the pre-Dart-3 legacy tables, `SwitchExpressionCase_expression` did not exist, so both kinds fell back to `0.0` and `localVariableDistance` decided cleanly.)*

In `test_body_afterArrow_newVar` (`contextType = 0.02` for both `Object` variables under `int`):

- `v01` (`LOCAL_VARIABLE`, `d = 0`, `distPct = 1.0`): `elementKind = 0.5275 + 0.105 * 1.0 / 2 = 0.5800` -> `floor(500 + 55.556 * (0.02 + 0.5800 + 1.00)) =` **`588`**
- `p01` (`PARAMETER`, `d = 1`, `distPct = 0.9`): `elementKind = 0.9045 + 0.191 * 0.9 / 2 = 0.99045` -> `floor(500 + 55.556 * (0.02 + 0.99045 + 0.90)) =` **`606`** (`+18` points)

**Why this is Simpson's Paradox:** Most `switch` expressions map enum/value cases without binding variables (`Status.loading => l10n.loading`), where parameters naturally dominate because there are no case variables in scope. When prototyped as a split location on this corpus, `SwitchExpressionCase_expression_withPatternVariables` had **`LOCAL_VARIABLE` at `[0.524, 1.000]` (47.6%, #1)** vs **`PARAMETER` at `[0.006, 0.016]` (1.0%)**.

## Fix Proposals

### Proposal 1 (Recommended): Split Location by `hasDeclaredVariable`
Split `CompletionLocation.switchExpressionCaseExpression` into `'SwitchExpressionCase_expression'` and `'SwitchExpressionCase_expression_withPatternVariables'` (checking `node.guardedPattern.pattern.hasDeclaredVariable`).
- **Pros:** Directly models the true corpus distributions of both arm shapes, fixes all 11 tests cleanly, and keeps parameter-first behavior in non-binding arms. Small, localized change in `in_scope_completion_pass.dart` and `relevance_table_generator.dart`.
- **Cons:** Adds one extra location key to `relevance_tables.g.dart` (needs table regeneration; sample count is well above `defaultMinimumSampleCount = 25`), and does not alter non-binding arms when an outer block local variable happens to exist.

### Proposal 2: Reduce `elementKind` Weight Relative to `localVariableDistance` (or Pool `PARAMETER` & `LOCAL_VARIABLE`)
Increase `localVariableDistance` weight relative to `elementKind`, or fold both kinds into one shared relevance entry so distance alone decides.
- **Pros:** Fixes this location and other parameter-heavy expressions without splitting locations.
- **Cons:** Too blunt — in locations like `SwitchStatement_expression` (`46.0%` parameter vs `30.8%` local) and `ArgumentList_method_unnamed`, parameters legitimately outrank locals, and reweighting `localVariableDistance` shifts global locality balances (`locality_test.dart`).

### Proposal 3: Special-Case Boost for Variables Bound by the Enclosing `SwitchExpressionCase`
In `DeclarationHelper` / `RelevanceComputer`, apply a targeted relevance boost to pattern variables declared by the enclosing `SwitchExpressionCase.guardedPattern`.
- **Pros:** No table regeneration or extra `CompletionLocation` key required.
- **Cons:** Introduces an ad-hoc rule outside the corpus-driven table model.
