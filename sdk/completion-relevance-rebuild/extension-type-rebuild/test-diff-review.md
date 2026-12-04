# Completion Test Expectation Diff Review (9be66f8e5ae..d123700d6fe)

**Detailed Results:** [detailed-results.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/detailed-results.md)  
**Run Details:** [run-details.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/run-details.md)

Across **53 modified test files**, **402 test methods** changed between 9be66f8e5ae and d123700d6fe (`231` across 40 files in `services/completion/dart/location/`, `171` across 13 other test files):

| Category | `location/` (40 files) | Non-`location/` (13 files) | Total (53 files) |
|---|---:|---:|---:|
| **New / Re-enabled Unit Tests** | 0 | 2 | **2** |
| **Improvements** | 138 | 78 | **216** |
| **Regressions / Concerns (incl. mixed)** | 41 | 34 | **75** |
| **Neutral / Score-Only Updates** | 52 | 57 | **109** |
| **Total** | **231** | **171** | **402** |

---

## 1. New & Re-enabled Unit Tests (2)

1. **`feature_computer_test.dart` — `ElementKindTest.test_extensionType` (new):** Verifies that `computeElementKind` and `computeElementKind2` return `protocol.ElementKind.EXTENSION_TYPE` for `extension type ET(int i) {}`.
2. **`relevance_computer_test.dart` — `RelevanceComputerTest.test_elementKind_entry_missing` (updated):** Uncommented `extension type ET(int i) {}`, `ExtensionTypeSuggestion(...)`, and the `('TestLocation', protocol.ElementKind.EXTENSION_TYPE)` missing-entry assertion (resolving the `TODO(dantup)`).

---

## 2. Improvements (216)

### 2.1 Object & Record Pattern Field Suggestions (14 tests)
- **`object_pattern_test.dart` (9), `record_pattern_test.dart` (4), `extension_member_test.dart` (1):**
  - Subclass fields/getters now outrank inherited superclass members (`f11, g11` before `f01, g01`) in 7 `object_pattern_test.dart` tests (`var A1(: ^) = x0;`).
  - Pattern field destructuring bindings rank ahead of `final, var` in `object_pattern_test.dart` (2 tests) and `record_pattern_test.dart` (4 tests, removing `final` from splitting the record fields).
  - In `extension_member_test.dart` (`test_propertyAccess_noSetterSuggestion`), `b0 (getter)` moves ahead of `a0 (method)` in `var int(: ^) = p;`.
  ```dart
  void f(({int f01, String f02, double g01}) x0) {
    if (x0 case (: ^)) {}
  }
  // Before: String f02, double g01, final, int f01, var
  // After:  String f02, double g01, int f01, final, var
  ```

### 2.2 Boolean Conditions & Expression Initializers (6 tests)
- **`completion_test.dart` (`test_013_1`, `test_013_2`, `test_completion_ifStmt_field1_1`, `test_completion_ifStmt_field1a_1`, `test_025_3`, `test_025_6`):**
  - In `while (^x );` and `do{} while(^x );`, `bool` field `x` moves to #1 ahead of `true, false` (because `LOCAL_VARIABLE`/`FIELD` probabilities adjusted relative to `true`/`false` in loop conditions).
  - In `class Foo { int myField = 7; mth() { if (^) ... } }`, non-`bool` `myField` drops behind `false, true` (`FIELD` dropped from `(0.672..1.000)` to `(0.062..0.261)` in `IfStatement_condition`), while `bool x` in `test_013_7` stays #1 via `contextType`.
  - In `var c = ^g();`, method invocation `g()` jumps from #3 to #1 ahead of `const, false, true`.

### 2.3 `await ^`, `new ^` / `const ^`, and Positional Constructor Arguments (24 tests)
- **`await ^` (`imported_reference_test.dart` x1, `local_reference_test.dart` x2):** `AwaitExpression_expression` promoted `METHOD` from `(0.083..0.178)` to `(0.734..1.000)`, moving `Future`-returning methods (`a0, f0, y0`) ahead of bare class names (`A0, B0`):
  ```dart
  class B0 extends A0 {
    Future a0() async => 0;
    f0() async { await ^ }
  }
  // Before: A0 (class), B0 (class), a0, f0, y0 ...
  // After:  a0, f0, y0, A0 (class), B0 (class) ...
  ```
- **`new ^` / `const ^` (`library_prefix_test.dart` x7, `imported_reference_test.dart` x1, `completion_test.dart` x4):** Prefixed constructor invocations (`m0.Point`, `t0.A`, etc.) now rank above bare import prefixes (`m0`, `t0`).
- **Positional argument lists (`completion_test.dart` x3, `imported_reference_test.dart` x2, `local_reference_test.dart` x2, `type_member_test.dart` x2):** `constructorInvocation` (`A0()`, `B0()`) moves above bare `class` (`A0`, `B0`) in `new A0(^)`.

### 2.4 Switch / Case Patterns, Case Bodies & `try`/`catch`/`finally` (23 tests)
- **Pattern `case` & `switch` expressions (`case_clause_test.dart` x5, `switch_pattern_case_test.dart` x4, `if_statement_test.dart` x1, `switch_expression_test.dart` x3):**
  - Classes and top-level constants (`A01(class)`, `A02(topLevelVariable)`) now rank above `constructorInvocation` (`A01()`) in `case A0^` / `switch (p01) { A^ }`.
  - In `[ if (o case ^) ]` and `if (o case ^) {}`, pattern keywords `final, var` rise above `const, false, null, true`.
  - In `switch (p01) { var v01 when ^ }` (`switch_expression_test.dart` `test_body_afterWhen_newVar`), parameter `p01` moves ahead of `false, true`.
  - Inside `case 1: ^`, `break` rises from #7/#9 to #2 directly after `return`, and `var` rises from #19/#21 to #7–#8.
- **`try`/`catch`/`on`/`finally` (`try_statement_test.dart` x8):**
  ```dart
  void f() { try {} catch (e) {} ^ }
  // Before: catch (#10), finally (#15), on (#18)
  // After:  finally (#3), catch (#5), on (#6)
  // Partial `c^`: switch, catch -> catch, const, dynamic, switch
  ```

### 2.5 `if` Elements, Collection Literals & `else` Promotion (37 tests)
- **`else` promotion (`if_element_test.dart` x11, `if_statement_test.dart` x3, `block_test.dart` x3):**
  - In `[if (true) i ^]` and `<int, int>{if (true) 1: 2 ^}`, `else` jumps from #5 to #1 (`[if (true) 1 e^]` moves `else` ahead of `false, true`).
  - In `if (b) {} ^`, `else` rises from #13 to #4 (and ahead of `assert` on `e^`).
- **Collection elements (`list_literal_test.dart` x5, `if_element_test.dart` x2, `for_element_test.dart` x1, `map_literal_test.dart` x4, `set_literal_test.dart` x4, `null_aware_element_test.dart` x4):** `if`, `for`, and `const` move ahead of `false, null, true` in `[...]`, `{...}` sets, and `<K, V>{...}` maps (e.g., `if` and `for` jump #4–#5 → #1–#2 in typed `<int>{^}` and `<String, int>{^?: 0}`).

### 2.6 Primary Constructors, Initializer Lists, Parameter Lists, Extension Types & Member Bodies (67 tests)
- **`primary_constructor_declaration_test.dart` (7):** `class C(^) {}` promotes `final, super, var, this` above `covariant, dynamic` (`class C(v^) {}`: `var, covariant, void`).
- **`constructor_declaration_test.dart` (6):** Initializer lists (`A() : ^;`) rank uninitialized fields `f0, f1` ahead of `super` (4 tests); member modifiers promote `late` #10 → #5 and drop `set` #5 → #12 (2 tests).
- **`parameter_list_test.dart` (5) & `argument_list_test.dart` (2):** `super` and `required` jump ahead of `covariant, dynamic` in constructor/named parameter lists (secondary caveat: `void` drops behind `covariant, dynamic`).
- **`extension_type_declaration_test.dart` (2):** `extension type E(^)` promotes `final, super, var, this` above `covariant, dynamic`; in `void f() { ^ }` for unimported `E0`, `E0(constructorInvocation)` moves ahead of bare `E0(extensionType)`.
- **Class/extension/method keyword promotions (`class_body_test.dart` x5, `extension_body_test.dart` x4, `method_declaration_test.dart` x5, `function_declaration_test.dart` x1, `function_expression_test.dart` x1, `completion_test.dart` x16):** `late` promoted (#10 → #5) and `set` demoted (#5 → #12) in class bodies; `static` promoted #8 → #2 in extension bodies; `async`/`async*` promoted above `true` in `foo(() ^)`; `this` promoted #7 → #2 in `switch (^k)` (`test_013_4`).
- **Body identifiers vs. classes & `@deprecated` (`scope_shadow_test.dart` x2, `imported_reference_test.dart` x7, `local_reference_test.dart` x7, `type_member_test.dart` x4, `completion_test.dart` x5):** In-scope methods/getters (`this.foo`, `C.foo`, `_a0`, `f0`) move ahead of bare class names and `@deprecated` members (`test_methodDeclaration_members`). Also `indexExpression` (`f0[^]`, 3 tests) moves `int` top-level variables `T0, T1` ahead of unrelated constructors.

### 2.7 Compilation Unit Directives & Dot Shorthands (28 tests)
- **`compilation_unit_test.dart` (`test_unknown_part`), `compilation_unit_member_test.dart` (24), `completion_test.dart` (`test_008_1`, `test_008_5`, `test_commentSnippets013_3`):**
  - `par^` in an empty file puts `part of '^';` at #1 ahead of `part '^';`.
  - Empty file `^` replaces old alphabetical ordering after `export` with `import, class, final, const, enum, abstract, part of, void, extension, export, ...`.
  - `import "foo"; c^` promotes `class` to #1 ahead of `abstract`.
- **`dot_shorthand_property_access_test.dart` (2):** `E e = .^` puts enum constant `red` ahead of static field `other`; `// @dart=3.9` `C c = .^` puts `C.named` ahead of constructor `C()`.

---

## 3. Regressions & Concerns (75, including mixed cases)

### 3.1 `ConditionalExpression`, `ArgumentList_function_named`, and `IsExpression` (8 tests)
- **`conditional_expression_test` (`imported_reference_test.dart` x2, `local_reference_test.dart` x2, `type_member_test.dart` x2):** In `return a ? ^` and `return a ? T1 : ^`, bare `class` (`A0`, `C0`) moved **above** `constructorInvocation` (`A0()`, `C0()`), because `ConditionalExpression_{then,else}Expression` flipped `CLASS` above `CONSTRUCTOR`.
- **`local_reference_test.dart` (`test_argumentList_methodInvocation_functionalArg2`):** In `b0(inc: ^)`, bare `class` (`A0`, `B0`) moved **above** `constructorInvocation` (`ArgumentList_function_named` now ranks `CLASS > FUNCTION > METHOD > CONSTRUCTOR`).
- **`imported_reference_test.dart` (`test_isExpression_target`):** In `if (^ is A0)`, `Object (class)` moved ahead of local-library function `f1()`.

### 3.2 `Block_statement` Ordering Concerns (22 tests across location + non-location)
- **Keywords beating fields/functions:**
  - `primary_constructor_declaration_test.dart` (`test_constructorBody_fields`): In `class Primary() { late final String f0; this { f^ } }`, `final` and fuzzy-matched `if` beat own-class prefix-matching field `f0` (`f0` dropped #1 → #3).
  - `block_test.dart` (`MethodBodyTestCases.test_afterLeftBrace_beforeRightBrace`): `final, if` beat all inherited/instance fields (`e1, i1, m1, f1`).
  - `block_test.dart` (`IfStatementTestCases.*_thisPromoted_implicit_shadowed` x2): `for` beats in-scope top-level function `b0`.
  - `completion_test.dart` (`test_commentSnippets061_1..4`, `test_export_ignoreIfThisLibraryExports_1`, `test_library006_1`, `test_013_0`, `test_commentSnippets004_3` — 8 tests): `for`/`if` beat unit functions/fields.
- **`topLevelVariable` beating `functionInvocation` in `{ ^ }` (`imported_reference_test.dart` x2 mixed, `local_reference_test.dart` x1 mixed, `type_member_test.dart` x1 mixed, `library_prefix_test.dart` x1, `local_library_test.dart` x2, `documentation_test.dart` x1):**
  ```dart
  void f() { ^ } // int T0, m0; void F0() {} void a0() {}
  // Before: A0 (class), F0 (func), a0 (func), T0 (topVar), m0 (topVar)
  // After:  A0 (class), T0 (topVar), m0 (topVar), F0 (func), a0 (func)
  ```
  `TOP_LEVEL_VARIABLE (0.117..0.139)` rose above `FUNCTION (0.098..0.117)` in `Block_statement`, placing non-statement variables above valid function call statements.
- **`completion_test.dart` (`test_commentSnippets007_4`):** In `for (int i=0; i<5; i++); A^ x;`, `assert` moved ahead of `Arrays (constructorInvocation)`.

### 3.3 `covariant` & `dynamic` Beating `void` in Parameter Lists (9 tests + 5 secondary)
- **`named_type_test.dart` (2 tests):**
  ```dart
  class A { foo(v^ Function(){}) {} }
  // Before: void, covariant
  // After:  covariant, void   (even though user typed `v` before `Function(){}`!)
  ```
- **`parameter_list_test.dart` (7 tests, plus secondary `void` drop in 5 constructor/`afterCovariant` tests):** In `f(^`, `foo(^)`, `f({required ^})`, `A({required ^ s})`, and `^void Function()`, `void` dropped behind `covariant` and `dynamic`.

### 3.4 `this` Plummeting in Method Bodies & Expressions (14 tests)
- **`block_test.dart` (11 method-context tests beyond the 3 in §3.2):** `this` dropped from #8–#10 to #19–#21 (and #21 → #35 in `MethodBodyTestCases.test_afterLeftBrace_beforeRightBrace`) behind `const, do, dynamic, false, late, null`.
- **`return_statement_test.dart` (`test_afterReturn_beforeEnd`), `if_statement_test.dart` (`test_afterLeftParen_beforeRightParen_inMethod`), `conditional_expression_test.dart` (`test_elseExpression`):** `this` dropped to dead last (#7) in `return ^` and `if (^)`, and #4 → #6 behind `super, switch` in `b == true ? 1 : ^`.

### 3.5 `await` Demoted in `async =>`, `return` Demoted in `else ^`, `throw` in `catch`, Pattern Keywords (9 tests)
- **`method_declaration_test.dart` (3 async arrow tests):** In `class A { foo() async => ^ }`, `const` and `switch` jump to #1–#2, pushing `await` from #4 to #6 behind `const, switch, null, this, true`.
- **`if_statement_test.dart` (`test_afterElse_beforeEnd`):** In `if (true) {} else ^`, `return` fell from #2 to #11 behind `assert, const, do, dynamic, false, final, for, late, null`.
- **`block_test.dart` (`CatchClauseTestCases..._partial`):** In `catch (e) { r^ }`, `throw` dropped #3 → #5 behind `for, var, try`.
- **`function_declaration_test.dart` (`test_afterRightParen_beforeEnd_partial`):** In `void f()a^`, `late` rose above `async, async*`.
- **`if_statement_test.dart` (`test_afterCase`):** In `if (o case ^)`, `final, var` jumped above local class `A1` and top-level constant `c01`.
- **`map_pattern_test.dart` (`test_entry_value`):** In `case <String, int>{c1 : ^}:`, `final` jumped above parameter `o1` while `var` stayed last.
- **`completion_test.dart` (`test_014_D`):** In `^var a;` inside a class, `var` dropped #3 → #9 behind `abstract, covariant, dynamic, external, static` (though `late` moved up to #3).

### 3.6 `InterpolationExpression`, `true` Ties, and Prefix `b^` Quirks (13 tests)
- **`InterpolationExpression` (`imported_reference_test.dart` x2, `local_reference_test.dart` x1, `type_member_test.dart` x2):** In `"hello $^"` and `"hello ${^}"`, `F0, F1 (functionInvocation)` moved above `C0, C1 (class)` (good in `${^}`), but both remain ahead of `int` variables `T0, T1`.
- **`true` separated from `false` (`argument_list_test.dart` x3, `conditional_expression_test.dart` x1, `completion_test.dart` x3):** In `foo(^)`, `func(^)`, `p(^E)`, `true` dropped behind `const, false, null, switch`. In `ArgumentList_function_unnamed`, `true`'s upper bound fell from `0.041` (`relevance: 502`) to `0.006` (`500.33`), so `const`, `false`, `null`, `switch`, and `true` all truncate to `500` in the legacy `CompletionResponsePrinter` and sort alphabetically.
- **`compilation_unit_member_test.dart` (`test_base_prefix`, `test_beforeMixin_prefix_base`):** On `b^`, subsequence-matched `library` moved ahead of exact-prefix `base`.

---

## 4. Neutral Shifts & Score-Only Updates (109)

- **`domain_completion_test.dart` (2):** Hardcoded legacy relevance updates only (`test_unprefixed_sorts_byScore`: `503 → 507`; `test_unprefixed_sorts_byType`: `foo01` `510 → 509`, `foo02` unchanged at `558`). Ordering unchanged.
- **`relevance/locality_test.dart` (21):** All 21 tests preserved identical suggestion ordering; only truncated `int` relevance scores shifted slightly (`-13` to `+10` points, widening local-vs-imported margins).
- **`local_reference_test.dart` (`test_static_field`):** `f0(field)` moved above `A1, A2, B0(class)` (still below constructors).
- **Pure keyword reshuffles (85 tests: 52 in `location/`, 33 in `completion_test.dart`):**
  - Non-method `Block_statement` reorders (`final > if > return`, `for > var > try > throw > assert`, `continue > switch > break`): 20 in `location/` (`block_test.dart` x16, `if_statement_test` x1, `is_expression_test` x1, `named_type_test` x1, `try_statement_test` x1) + 18 in `completion_test.dart`.
  - Expression/argument literal permutations (`const`/`false`/`true`/`null`/`switch` without displacing relevant identifiers): 18 in `location/` + 14 in `completion_test.dart`.
  - Pattern literal / `const` / `final` keyword permutations: 10 in `location/` (`parenthesized_pattern_test`, `switch_expression_test` x3, `switch_pattern_case_test` x6).
  - `for (^)` / `for (final ^)` / record type keyword swaps: 4 in `location/` (`for_statement_test` x2, `record_type_annotation_test`, `variable_declaration_list_test`).
  - `hide ^` combinator tie-shift (`test_completion_combinator_hide_1`): `sin` and `pi` swapped behind `Random`.

---

## 5. Complete 53-File Inventory

| File (relative to `pkg/analysis_server/test/`) | Total | New/Re-en | Imp | Reg/Mixed | Neutral |
|---|---:|---:|---:|---:|---:|
| `domain_completion_test.dart` | 2 | 0 | 0 | 0 | 2 |
| `services/completion/dart/completion_test.dart` | 83 | 0 | 37 | 13 | 33 |
| `services/completion/dart/declaration/documentation_test.dart` | 1 | 0 | 0 | 1 | 0 |
| `services/completion/dart/declaration/extension_member_test.dart` | 1 | 0 | 1 | 0 | 0 |
| `services/completion/dart/declaration/imported_reference_test.dart` | 19 | 0 | 12 | 7 | 0 |
| `services/completion/dart/declaration/library_prefix_test.dart` | 8 | 0 | 7 | 1 | 0 |
| `services/completion/dart/declaration/local_library_test.dart` | 2 | 0 | 0 | 2 | 0 |
| `services/completion/dart/declaration/local_reference_test.dart` | 18 | 0 | 12 | 5 | 1 |
| `services/completion/dart/declaration/type_member_test.dart` | 12 | 0 | 7 | 5 | 0 |
| `services/completion/dart/location/argument_list_test.dart` | 8 | 0 | 2 | 3 | 3 |
| `services/completion/dart/location/assignment_expression_test.dart` | 2 | 0 | 0 | 0 | 2 |
| `services/completion/dart/location/block_test.dart` | 34 | 0 | 3 | 15 | 16 |
| `services/completion/dart/location/case_clause_test.dart` | 7 | 0 | 7 | 0 | 0 |
| `services/completion/dart/location/class_body_test.dart` | 5 | 0 | 5 | 0 | 0 |
| `services/completion/dart/location/compilation_unit_member_test.dart` | 26 | 0 | 24 | 2 | 0 |
| `services/completion/dart/location/compilation_unit_test.dart` | 1 | 0 | 1 | 0 | 0 |
| `services/completion/dart/location/conditional_expression_test.dart` | 2 | 0 | 0 | 2 | 0 |
| `services/completion/dart/location/constructor_declaration_test.dart` | 6 | 0 | 6 | 0 | 0 |
| `services/completion/dart/location/dot_shorthand_property_access_test.dart` | 2 | 0 | 2 | 0 | 0 |
| `services/completion/dart/location/extension_body_test.dart` | 4 | 0 | 4 | 0 | 0 |
| `services/completion/dart/location/extension_type_declaration_test.dart` | 2 | 0 | 2 | 0 | 0 |
| `services/completion/dart/location/field_declaration_test.dart` | 1 | 0 | 0 | 0 | 1 |
| `services/completion/dart/location/for_element_test.dart` | 1 | 0 | 1 | 0 | 0 |
| `services/completion/dart/location/for_statement_test.dart` | 2 | 0 | 0 | 0 | 2 |
| `services/completion/dart/location/function_declaration_test.dart` | 2 | 0 | 1 | 1 | 0 |
| `services/completion/dart/location/function_expression_test.dart` | 3 | 0 | 1 | 0 | 2 |
| `services/completion/dart/location/function_invocation_test.dart` | 1 | 0 | 0 | 0 | 1 |
| `services/completion/dart/location/if_element_test.dart` | 13 | 0 | 13 | 0 | 0 |
| `services/completion/dart/location/if_statement_test.dart` | 8 | 0 | 4 | 3 | 1 |
| `services/completion/dart/location/is_expression_test.dart` | 1 | 0 | 0 | 0 | 1 |
| `services/completion/dart/location/list_literal_test.dart` | 5 | 0 | 5 | 0 | 0 |
| `services/completion/dart/location/map_literal_test.dart` | 5 | 0 | 4 | 0 | 1 |
| `services/completion/dart/location/map_pattern_test.dart` | 1 | 0 | 0 | 1 | 0 |
| `services/completion/dart/location/method_declaration_test.dart` | 12 | 0 | 5 | 3 | 4 |
| `services/completion/dart/location/named_type_test.dart` | 3 | 0 | 0 | 2 | 1 |
| `services/completion/dart/location/null_aware_element_test.dart` | 4 | 0 | 4 | 0 | 0 |
| `services/completion/dart/location/object_pattern_test.dart` | 9 | 0 | 9 | 0 | 0 |
| `services/completion/dart/location/parameter_list_test.dart` | 12 | 0 | 5 | 7 | 0 |
| `services/completion/dart/location/parenthesized_pattern_test.dart` | 1 | 0 | 0 | 0 | 1 |
| `services/completion/dart/location/pattern_variable_declaration_test.dart` | 1 | 0 | 0 | 0 | 1 |
| `services/completion/dart/location/primary_constructor_declaration_test.dart` | 8 | 0 | 7 | 1 | 0 |
| `services/completion/dart/location/record_pattern_test.dart` | 7 | 0 | 4 | 0 | 3 |
| `services/completion/dart/location/record_type_annotation_test.dart` | 1 | 0 | 0 | 0 | 1 |
| `services/completion/dart/location/return_statement_test.dart` | 1 | 0 | 0 | 1 | 0 |
| `services/completion/dart/location/set_literal_test.dart` | 4 | 0 | 4 | 0 | 0 |
| `services/completion/dart/location/switch_expression_test.dart` | 6 | 0 | 3 | 0 | 3 |
| `services/completion/dart/location/switch_pattern_case_test.dart` | 10 | 0 | 4 | 0 | 6 |
| `services/completion/dart/location/try_statement_test.dart` | 9 | 0 | 8 | 0 | 1 |
| `services/completion/dart/location/variable_declaration_list_test.dart` | 1 | 0 | 0 | 0 | 1 |
| `services/completion/dart/relevance/locality_test.dart` | 21 | 0 | 0 | 0 | 21 |
| `services/completion/dart/visibility/scope_shadow_test.dart` | 2 | 0 | 2 | 0 | 0 |
| `src/services/completion/dart/feature_computer_test.dart` | 1 | 1 | 0 | 0 | 0 |
| `src/services/completion/dart/relevance_computer_test.dart` | 1 | 1 | 0 | 0 | 0 |
| **Total (53 files)** | **402** | **2** | **216** | **75** | **109** |
