# Completion Test Expectation Diff Review

**Detailed Results:** [detailed-results.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/detailed-results.md)  
**Run Details:** [run-details.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/run-details.md)

## Summary Breakdown

Across **52 modified test files**, **392 test methods** changed between 2fa2d7ed23a and 9bc8bb065eb (`221` across 39 files in `services/completion/dart/location/`, `171` across 13 other test files):

| Category | `location/` (39 files) | Non-`location/` (13 files) | Total (52 files) |
|---|---:|---:|---:|
| **New / Re-enabled Unit Tests** | 0 | 2 | **2** |
| **Improvements** | 125 | 57 | **182** |
| **Regressions / Concerns (incl. mixed)** | 50 | 31 | **81** |
| **Neutral / Score-Only Updates** | 46 | 81 | **127** |
| **Total** | **221** | **171** | **392** |

> **Impact of the `const`/`CONSTRUCTOR` fix (2fa2d7ed23a):** In the v1 rebuild (bf78a27edc3), recording only `const` for `const Foo()` dropped `CONSTRUCTOR` behind `CLASS` in `ConditionalExpression_*` and caused 6 `test_conditionalExpression_*` test regressions across `imported_reference_test.dart`, `local_reference_test.dart`, and `type_member_test.dart`. With 2fa2d7ed23a included in v2, `CONSTRUCTOR` stays ahead of `CLASS` in both `ConditionalExpression_thenExpression` and `ConditionalExpression_elseExpression`, and **all 6 of those test regressions are completely resolved**.

---

## New and Re-enabled Unit Tests

1. **`feature_computer_test.dart` — `ElementKindTest.test_extensionType`:** Added test verifying `computeElementKind` and `computeElementKind2` return `protocol.ElementKind.EXTENSION_TYPE` for `extension type ET(int i) {}`.
2. **`relevance_computer_test.dart` — `RelevanceComputerTest.test_elementKind_entry_missing`:** Uncommented `extension type ET(int i) {}`, `ExtensionTypeSuggestion(...)`, and the `('TestLocation', protocol.ElementKind.EXTENSION_TYPE)` missing-entry expectation.

---

## Improvements

### Object and record pattern field suggestions
- **`object_pattern_test.dart` (9), `record_pattern_test.dart` (4), `extension_member_test.dart` (1):**
  - Newly generated `PatternField_pattern` enables `inheritanceDistance`, putting direct subclass fields/getters (`f11`, `g11`) ahead of inherited superclass members (`f01`, `g01`) across 6 `object_pattern_test.dart` tests (`var A1(: ^) = x0;`).
  - Field/getter pattern destructuring bindings (`var f01`, `String f02`, `int f01`) rank ahead of `final`/`var` keywords across `object_pattern_test.dart` (3) and `record_pattern_test.dart` (4), eliminating `final` splitting typed record fields.
  - In `extension_member_test.dart` (`test_propertyAccess_noSetterSuggestion`), `b0` (`getter`) moved ahead of `a0` (`method`) in `var int(: ^) = p;`.
  ```dart
  void f(({int f01, String f02, double g01}) x0) {
    if (x0 case (: ^)) {}
  }
  // Before: String f02, double g01, final, int f01, var
  // After:  String f02, double g01, int f01, final, var
  ```

### Boolean conditions and expression initializers
- **`completion_test.dart` (6: `test_013_1`, `test_013_2`, `test_completion_ifStmt_field1_1`, `test_completion_ifStmt_field1a_1`, `test_025_3`, `test_025_6`), `pattern_variable_declaration_test.dart` (1), `local_reference_test.dart` (`test_static_field`, `test_static_method`):**
  - `while (^x )` and `do{} while(^x )` put `bool` field `x` at #1 ahead of `true`/`false`; `if (^) {}` with only non-`bool` `int myField` puts `false`/`true` ahead of `myField`.
  - `var c = ^g();` promotes `g` (`methodInvocation`) to #1 ahead of `const`/`false`; `var (a, b) = ^;` promotes `switch` from #5 to #2 right after `r01`.
  - `static f0 = ^` and `static f0() {^}` put `f0` ahead of bare classes `A1, A2, B0`.

### Constructor invocations await Future methods and prefixed constructors
- **Unnamed constructor arguments (`completion_test.dart` x3, `imported_reference_test.dart` x2, `local_reference_test.dart` x2, `type_member_test.dart` x2):** `ArgumentList_constructor_unnamed` promotes `CONSTRUCTOR` (`0.233..0.319`) over `CLASS` (`0.192..0.233`), ranking `A0()`, `B0()`, `A.first()`, `int.fromEnvironment()` ahead of bare classes in `new A0(^)`.
- **`new ^` and `const ^` (`library_prefix_test.dart` x7, `imported_reference_test.dart` x1, `completion_test.dart` x4):** Qualified constructor invocations (`m0.Point`, `t0.A`, `json.JsonCodec`) outrank bare prefixes (`m0`, `t0`, `json`).
- **`await ^` (`imported_reference_test.dart` x1, `local_reference_test.dart` x2):** `AwaitExpression_expression` promotes `METHOD` (`0.737..1.000`) over `CLASS` (`0.578..0.737`), placing `Future` methods ahead of bare classes.
  ```dart
  class A0 { Future<int> y0() async => 0; }
  void f() async {
    await ^;
    // Before: A0 (class), y0 (methodInvocation)
    // After:  y0 (methodInvocation), A0 (class)
  }
  ```

### Switch cases pattern clauses try catch and post-if else
- **`case_clause_test.dart` (7), `switch_pattern_case_test.dart` (4), `switch_expression_test.dart` (4), `if_statement_test.dart` (4), `if_element_test.dart` (13), `block_test.dart` (3), `try_statement_test.dart` (8):**
  - `CaseClause_pattern`, `SwitchPatternCase_pattern`, and `SwitchExpression_pattern` promote `final`/`var` above literals and keep `CLASS` (`A01`, `A02`) above invalid non-const `A01()`, while `WhenClause_expression` promotes scrutinee parameter `p01` ahead of `false`/`true`.
  - `IfElement_afterThen` promotes `else` to #1 (`[if (true) i ^]`); `IfStatement_afterThen` promotes `else` from #13/#14 to #4 (and #2 on `e^`).
  - `TryStatement_catch` promotes `finally` (#15 → #3), `catch` (#10 → #5, #2 → #1 on partial), and `on` (#18 → #6); `SwitchMember_statement` promotes `break` (#7 → #2) right after `return`.
  ```dart
  void f() {
    try {} catch (e) {} ^
    // Before: return, if, final, var, throw, for, switch, try, assert, catch, ..., finally, ..., on
    // After:  return, if, finally, final, catch, on, try, for, var
  }
  ```

### Collection elements class and extension bodies constructor initializers and parameters
- **Collection control flow (`list_literal_test.dart` x5, `set_literal_test.dart` x4, `map_literal_test.dart` x4, `null_aware_element_test.dart` x4, `for_element_test.dart` x1):** `if` and `for` (plus `const` in lists) rank above type-incompatible `false`/`null`/`true`.
- **Body and parameter keywords (`class_body_test.dart` x5, `extension_body_test.dart` x4, `constructor_declaration_test.dart` x6, `method_declaration_test.dart` x9, `parameter_list_test.dart` x5, `argument_list_test.dart` x3, `primary_constructor_declaration_test.dart` x7):**
  - `ClassDeclaration_member`: `void` > `static`, `late` #10 → #5; `ExtensionDeclaration_member`: `static` #8 → #2 right after `void`.
  - `ConstructorDeclaration_initializer`: uninitialized fields `f0, f1` now rank #1 ahead of `super`.
  - `FormalParameterList_parameter` & `PrimaryConstructorDeclaration_fieldType`: `super` and `required` (and `final`/`var`/`this` in primary constructors) promoted above `covariant`/`dynamic`/`void`.
- **Directives, dot shorthands, record literals, and body identifiers (`compilation_unit_member_test.dart` x6, `compilation_unit_test.dart` x1, `dot_shorthand_property_access_test.dart` x1, `function_expression_test.dart` x2, `imported_reference_test.dart` x10, `local_reference_test.dart` x9, `type_member_test.dart` x6, `scope_shadow_test.dart` x2):**
  - `par^` at BOF puts `part of '^';` #1 ahead of `part '^';`; `CompilationUnit_directive` ranks `class, export, final, part` cleanly; `CompilationUnit_declaration` separates declaration keywords above `covariant/base`.
  - `E e = .^` puts enum constant `red` ahead of static field `other`; `RecordLiteral_fields` orders `null, false, true, const, switch` inside named record arguments.
  - Local/inherited methods and `this.foo`/`C.foo` outrank bare classes and `@deprecated` members in expression statements, interpolations, and catch blocks.

---

## Regressions and Concerns

### Block statement keywords and top-level variables
- **`Block_statement` keywords beating fields, functions, and constructors (`primary_constructor_declaration_test.dart` x1, `completion_test.dart` x16, `if_statement_test.dart` x1 mixed, `switch_pattern_case_test.dart` x1 mixed):**
  - In `this { f^ }`, `final` (#1) and fuzzy-matched `if` (#2) outrank prefix-matching field `f0` (#3).
  - In `{ ^ }`, `final`/`if` beat class fields, `for` beats unit functions, and `assert`/`const` beat `constructorInvocation` (`Caster`, `Arrays`, `List`, `Q`).
- **`topLevelVariable` beating `functionInvocation` in `Block_statement` (`documentation_test.dart` x1, `imported_reference_test.dart` x2, `library_prefix_test.dart` x1, `local_library_test.dart` x2, `local_reference_test.dart` x1, `type_member_test.dart` x1):** `TOP_LEVEL_VARIABLE` (`0.118..0.140`) rose above `FUNCTION` (`0.098..0.118`), putting bare variables (`T0`, `v0`) above function calls (`F0()`, `f0()`, `D0()`).
- **`this` dropping in `Block_statement` (`block_test.dart` x14):** `'this'` dropped from `0.041..0.050` (#7/#8) to `0.003..0.004` (#17–#19, below `null` in `500`), including 5 mixed cases where member invocations improved (`methodInvocation > class` and shadowed functions) while `this` dropped.
  ```dart
  class Primary() {
    late final String f0;
    this { f^ }
    // Before: f0 (field), if, final, for, false
    // After:  final, if, f0 (field), for, false
  }
  ```

### Top-level declarations partial prefixes and extension type representation fields
- **`CompilationUnit_start` & `CompilationUnit_declaration` (`compilation_unit_member_test.dart` x16, `completion_test.dart` x2, `function_declaration_test.dart` x2):**
  - At BOF (`^`), declaration keywords (`class..abstract`) and `part of '^';` moved ahead of `export '^';`, `library`, and `part '^';`. In `CompilationUnit_declaration`, `void` dropped behind `final` and `enum`.
  - On partial prefixes (`b^`, `i^`, `void f() a^`), high-frequency fuzzy matches (`abstract`/`library` over `base`, `final`/`void` over `interface`, `enum` over `mixin`, `late` over `async`/`async*`) beat exact prefixes.
- **`extension type E(^)` (`extension_type_declaration_test.dart` x1 mixed):** `PrimaryConstructorDeclaration_fieldType` brings `final`/`var` up, but also ranks invalid `super`/`this` ahead of `covariant`/`dynamic`/`void`.
  ```dart
  b^             // Before: abstract, base, library        -> After: abstract, library, base
  void f()a^     // Before: class, ..., abstract, async    -> After: class, ..., abstract, late, async
  ```

### Named method arguments index expressions is targets async arrows and pattern fallback
- **`ArgumentList_method_named` (`local_reference_test.dart` `test_argumentList_methodInvocation_functionalArg2`):** Because AST parses top-level `b0(inc: ^)` as `MethodInvocation`, `CLASS` (`0.190..0.257`) slightly beats `CONSTRUCTOR` (`0.142..0.190`).
- **`IndexExpression_index` (`imported_reference_test.dart` x1, `local_reference_test.dart` x1, `type_member_test.dart` x1):** In `f0[^]`, bare `A0, C0` (`class`) beat `int T0, T1` (`topLevelVariable`).
- **`IsExpression_target` (`imported_reference_test.dart` `test_isExpression_target`):** In `if (^ is A0)`, `Object (class)` moved ahead of `f1()`.
- **`ExpressionFunctionBody_expression` (`method_declaration_test.dart` x3):** In `async => ^`, `await` fell #4 → #6 behind `const, switch, null, true, this`.
- **`ConstantPattern_expression` (`if_statement_test.dart` `test_afterCase_partial`, `switch_expression_test.dart` x2):** Non-const `final A03` top-level variable moved alongside `const A02` above invalid `A01()`.
  ```dart
  class A { foo() async => ^ }
  // Before: null, false, this, await, const, super, switch, true
  // After:  const, switch, null, true, this, await, false, super
  ```

### Low-probability keyword truncation in 500 bucket
- **`argument_list_test.dart` (5), `conditional_expression_test.dart` (2), `function_expression_test.dart` (1), `if_statement_test.dart` (`test_afterElse_beforeEnd`), `switch_pattern_case_test.dart` (`test_afterColon` mixed):**
  - Probabilities below `~0.018` truncate to integer `500` via `PreciseRelevance.truncate()`, dropping `true` behind `false, null, switch` (`foo(^)`, `b == true ? ^`), `return` from #2 to #11 behind `assert..null` (`if (true) {} else ^`), and `for` from #5 to #16 behind `dynamic, false` (`case 'a': ^`).
  ```dart
  void f() { if (true) {} else ^ }
  // Before: if, return (508), assert, const, ...
  // After:  if, assert, const, ..., null, return (500), switch
  ```

---

## Neutral and Score-Only Updates

- **`relevance/locality_test.dart` (21) & `domain_completion_test.dart` (2):** Exact numeric `relevance:` updates only (e.g. `575 → 574`, `503 → 507`), with 100% unchanged suggestion order.
- **Keyword-only and tie-breaking updates (`completion_test.dart` x48, `block_test.dart` x17, `switch_pattern_case_test.dart` x5, `compilation_unit_member_test.dart` x4, `record_pattern_test.dart` x3, `assignment_expression_test.dart` x2, `for_statement_test.dart` x2, `imported_reference_test.dart` x2, `local_reference_test.dart` x6, `type_member_test.dart` x2, `dot_shorthand_property_access_test.dart` x1, `extension_type_declaration_test.dart` x1, `field_declaration_test.dart` x1, `function_invocation_test.dart` x1, `if_statement_test.dart` x1, `is_expression_test.dart` x1, `map_literal_test.dart` x1, `named_type_test.dart` x1, `parenthesized_pattern_test.dart` x1, `return_statement_test.dart` x1, `try_statement_test.dart` x1, `variable_declaration_list_test.dart` x1):**
  - `Block_statement`, `VariableDeclaration_initializer`, `ReturnStatement_expression`, `ForStatement_forLoopParts`, `ClassDeclaration_member`, `CompilationUnit_start`, `PatternField_pattern`, `HideCombinator_hiddenName` keyword/tie rebalancing below unchanged top items.
  - 10 legacy `int`-truncation tie-breaking cases (`525.50` and `525.21` both truncate to `525`, sorting alphabetically `e0, f0, f1, f2, i0, m0`, while `PreciseRelevance` still distinguishes inheritance depth).

---

## Complete Per-File Inventory

| File (relative to `pkg/analysis_server/test/`) | Group | New / Re-enabled | Improvements | Regressions / Concerns | Neutral / Score-Only | Total |
|---|---|---:|---:|---:|---:|---:|
| `services/completion/dart/location/argument_list_test.dart` | `location/` | 0 | 3 | 5 | 0 | **8** |
| `services/completion/dart/location/assignment_expression_test.dart` | `location/` | 0 | 0 | 0 | 2 | **2** |
| `services/completion/dart/location/block_test.dart` | `location/` | 0 | 3 | 14 | 17 | **34** |
| `services/completion/dart/location/case_clause_test.dart` | `location/` | 0 | 7 | 0 | 0 | **7** |
| `services/completion/dart/location/class_body_test.dart` | `location/` | 0 | 5 | 0 | 0 | **5** |
| `services/completion/dart/location/compilation_unit_member_test.dart` | `location/` | 0 | 6 | 16 | 4 | **26** |
| `services/completion/dart/location/compilation_unit_test.dart` | `location/` | 0 | 1 | 0 | 0 | **1** |
| `services/completion/dart/location/conditional_expression_test.dart` | `location/` | 0 | 0 | 2 | 0 | **2** |
| `services/completion/dart/location/constructor_declaration_test.dart` | `location/` | 0 | 6 | 0 | 0 | **6** |
| `services/completion/dart/location/dot_shorthand_property_access_test.dart` | `location/` | 0 | 1 | 0 | 1 | **2** |
| `services/completion/dart/location/extension_body_test.dart` | `location/` | 0 | 4 | 0 | 0 | **4** |
| `services/completion/dart/location/extension_type_declaration_test.dart` | `location/` | 0 | 0 | 1 | 1 | **2** |
| `services/completion/dart/location/field_declaration_test.dart` | `location/` | 0 | 0 | 0 | 1 | **1** |
| `services/completion/dart/location/for_element_test.dart` | `location/` | 0 | 1 | 0 | 0 | **1** |
| `services/completion/dart/location/for_statement_test.dart` | `location/` | 0 | 0 | 0 | 2 | **2** |
| `services/completion/dart/location/function_declaration_test.dart` | `location/` | 0 | 0 | 2 | 0 | **2** |
| `services/completion/dart/location/function_expression_test.dart` | `location/` | 0 | 2 | 1 | 0 | **3** |
| `services/completion/dart/location/function_invocation_test.dart` | `location/` | 0 | 0 | 0 | 1 | **1** |
| `services/completion/dart/location/if_element_test.dart` | `location/` | 0 | 13 | 0 | 0 | **13** |
| `services/completion/dart/location/if_statement_test.dart` | `location/` | 0 | 4 | 2 | 2 | **8** |
| `services/completion/dart/location/is_expression_test.dart` | `location/` | 0 | 0 | 0 | 1 | **1** |
| `services/completion/dart/location/list_literal_test.dart` | `location/` | 0 | 5 | 0 | 0 | **5** |
| `services/completion/dart/location/map_literal_test.dart` | `location/` | 0 | 4 | 0 | 1 | **5** |
| `services/completion/dart/location/map_pattern_test.dart` | `location/` | 0 | 1 | 0 | 0 | **1** |
| `services/completion/dart/location/method_declaration_test.dart` | `location/` | 0 | 9 | 3 | 0 | **12** |
| `services/completion/dart/location/named_type_test.dart` | `location/` | 0 | 0 | 0 | 1 | **1** |
| `services/completion/dart/location/null_aware_element_test.dart` | `location/` | 0 | 4 | 0 | 0 | **4** |
| `services/completion/dart/location/object_pattern_test.dart` | `location/` | 0 | 9 | 0 | 0 | **9** |
| `services/completion/dart/location/parameter_list_test.dart` | `location/` | 0 | 5 | 0 | 0 | **5** |
| `services/completion/dart/location/parenthesized_pattern_test.dart` | `location/` | 0 | 0 | 0 | 1 | **1** |
| `services/completion/dart/location/pattern_variable_declaration_test.dart` | `location/` | 0 | 1 | 0 | 0 | **1** |
| `services/completion/dart/location/primary_constructor_declaration_test.dart` | `location/` | 0 | 7 | 1 | 0 | **8** |
| `services/completion/dart/location/record_pattern_test.dart` | `location/` | 0 | 4 | 0 | 3 | **7** |
| `services/completion/dart/location/return_statement_test.dart` | `location/` | 0 | 0 | 0 | 1 | **1** |
| `services/completion/dart/location/set_literal_test.dart` | `location/` | 0 | 4 | 0 | 0 | **4** |
| `services/completion/dart/location/switch_expression_test.dart` | `location/` | 0 | 4 | 2 | 0 | **6** |
| `services/completion/dart/location/switch_pattern_case_test.dart` | `location/` | 0 | 4 | 1 | 5 | **10** |
| `services/completion/dart/location/try_statement_test.dart` | `location/` | 0 | 8 | 0 | 1 | **9** |
| `services/completion/dart/location/variable_declaration_list_test.dart` | `location/` | 0 | 0 | 0 | 1 | **1** |
| `domain_completion_test.dart` | non-`location/` | 0 | 0 | 0 | 2 | **2** |
| `services/completion/dart/completion_test.dart` | non-`location/` | 0 | 13 | 18 | 48 | **79** |
| `services/completion/dart/declaration/documentation_test.dart` | non-`location/` | 0 | 0 | 1 | 0 | **1** |
| `services/completion/dart/declaration/extension_member_test.dart` | non-`location/` | 0 | 1 | 0 | 0 | **1** |
| `services/completion/dart/declaration/imported_reference_test.dart` | non-`location/` | 0 | 13 | 4 | 2 | **19** |
| `services/completion/dart/declaration/library_prefix_test.dart` | non-`location/` | 0 | 7 | 1 | 0 | **8** |
| `services/completion/dart/declaration/local_library_test.dart` | non-`location/` | 0 | 0 | 2 | 0 | **2** |
| `services/completion/dart/declaration/local_reference_test.dart` | non-`location/` | 0 | 13 | 3 | 6 | **22** |
| `services/completion/dart/declaration/type_member_test.dart` | non-`location/` | 0 | 8 | 2 | 2 | **12** |
| `services/completion/dart/relevance/locality_test.dart` | non-`location/` | 0 | 0 | 0 | 21 | **21** |
| `services/completion/dart/visibility/scope_shadow_test.dart` | non-`location/` | 0 | 2 | 0 | 0 | **2** |
| `src/services/completion/dart/feature_computer_test.dart` | non-`location/` | 1 | 0 | 0 | 0 | **1** |
| `src/services/completion/dart/relevance_computer_test.dart` | non-`location/` | 1 | 0 | 0 | 0 | **1** |
| **Total (52 files)** | | **2** | **182** | **81** | **127** | **392** |
