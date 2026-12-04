# Completion Relevance Table Rebuild v2 Run Details

**Detailed Results:** [detailed-results.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/detailed-results.md)  
**Test Diff Audit:** [test-diff-review.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/test-diff-review.md)

**Raw Captured Logs:**
- Verbose table rebuild output: [rebuild-tables-verbose.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/rebuild-tables-verbose.log)
- Before `completion_metrics` output (2fa2d7ed23a): [completion-metrics-before-2fa2d7ed23a.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/completion-metrics-before-2fa2d7ed23a.log)
- After `completion_metrics` output (9bc8bb065eb): [completion-metrics-after-9bc8bb065eb.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild-v2/completion-metrics-after-9bc8bb065eb.log)

---

## Environment and Corpus Details

- **Before commit:** 2fa2d7ed23acf28bc2f179e96449d949f4f7aa45 (`yoshi/const-fix`, includes c91ede4998c corpus updates and the `const`/`new` constructor/prefix table-generator fix)
- **After commit:** 9bc8bb065ebd11cb013e3637792ce2bf8fce3c8a (`yoshi/rebuild-completion-tables-v2`, `[analysis_server] Enable EXTENSION_TYPE and rebuild completion relevance tables`)
- **Dart SDK:** `Dart SDK version: 3.15.0-40.0.dev (dev) (Fri Oct 16 09:02:58 2026 -0700) on "linux_x64"` (`./tools/sdks/dart-sdk/bin/dart`)
- **Sequential benchmarking:** Both `completion_metrics.dart` runs executed back-to-back on an otherwise idle container with identical CLI flags so CPU contention did not skew latency.

### Training Corpus
All 20 repositories listed in `pkg/analysis_server/tool/code_completion/data/training.txt` were checked out at their pinned commits with 0 broken `rootUri`s and 0 analysis errors (**10,633** analyzed `.dart` files across **72** context roots; **12,005** raw `.dart` files before `shouldSkipFile`):

| Repository | Context Roots | Analyzed `.dart` Files | Skipped (Errors) |
|---|---:|---:|---:|
| `ImranR98_Obtainium` | 1 | 177 | 0 |
| `TomBursch_kitchenowl` | 1 | 283 | 0 |
| `X-Wei_flutter_catalog` | 4 | 151 | 0 |
| `bostrot_wslmanager` | 1 | 57 | 0 |
| `dart-lang_dart_style` | 1 | 104 | 0 |
| `dart-lang_pub-dev` | 1 | 650 | 0 |
| `edde746_plezy` | 5 | 1,681 | 0 |
| `flame-engine_flame` | 1 | 2,001 | 0 |
| `flutter_devtools` | 16 | 1,062 | 0 |
| `flutter_games` | 6 | 178 | 0 |
| `flutter_genui` | 3 | 323 | 0 |
| `flutter_samples` | 2 | 416 | 0 |
| `gokadzev_Musify` | 1 | 172 | 0 |
| `imaNNeo_fl_chart` | 2 | 200 | 0 |
| `kevmoo_slide_puzzle` | 1 | 39 | 0 |
| `nank1ro_flutter-shadcn-ui` | 4 | 319 | 0 |
| `openfoodfacts_smooth-app` | 8 | 772 | 0 |
| `pounat_absorb` | 11 | 586 | 0 |
| `rrousselGit_riverpod` | 1 | 1,092 | 0 |
| `wanghongenpin_proxypin` | 1 | 370 | 0 |
| **Total (plus 1 outer root)** | **72** | **10,633** | **0** |

### Testing Corpus
All 6 repositories listed in `pkg/analysis_server/tool/code_completion/data/testing.txt` were checked out at their pinned commits with 0 broken `rootUri`s and 0 analysis errors (**1,304** analyzed `.dart` files across **18** context roots; **1,500** raw `.dart` files before `shouldSkipFile`):

| Repository | Context Roots | Analyzed `.dart` Files | Skipped (Before & After) |
|---|---:|---:|---:|
| `dart-lang_shelf` | 9 | 101 | 0 |
| `finamp-app_finamp` | 1 | 341 | 0 |
| `gskinnerTeam_flutter-wonderous-app` | 1 | 190 | 0 |
| `krille-chan_fluffychat` | 1 | 253 | 0 |
| `saber-notes_saber` | 4 | 224 | 0 |
| `simplezhli_flutter_deer` | 1 | 195 | 0 |
| **Total (plus 1 outer root)** | **18** | **1,304** | **0** |

---

## Exact Commands and Verification Results

### Table Rebuild
```bash
./tools/sdks/dart-sdk/bin/dart pkg/analysis_server/tool/code_completion/relevance_table_generator.dart --verbose /home/ubuntu/completion_metrics/third_party/training
```
- Duration: `0:07:33.092000` (exit code 0).
- Skipped files due to errors: **0** of 10,633.

### Phase 1 Verification Commands
All 7 checks passed after the final edit with `--enable-asserts` (exit code 0, `TextExpectationsCollector.updatingIsEnabled = false` verified):
1. `./tools/sdks/dart-sdk/bin/dart analyze pkg/analysis_server` → `No issues found!` (`12.55s`)
2. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/services/completion/dart/test_all.dart` → `+2812: All tests passed!` (`55.76s`)
3. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/src/services/completion/test_all.dart` → `+359: All tests passed!` (`12.56s`)
4. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/domain_completion_test.dart` → `+60: All tests passed!` (`9.91s`)
5. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/lsp/completion_dart_test.dart` → `+240: All tests passed!` (`20.52s`)
6. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/tool/completion_metrics/test_all.dart` → `+74: All tests passed!` (`7.20s`)
7. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/verify_sorted_test.dart` → `+4410: All tests passed!` (`12.91s`)

### Sequential Before vs. After Benchmark Commands
```bash
./tools/sdks/dart-sdk/bin/dart pkg/analysis_server/tool/code_completion/completion_metrics.dart \
  --print-mrr-by-location \
  --print-missing-information \
  --print-missed-completion-summary \
  --print-worst-results \
  --print-slowest-results \
  /home/ubuntu/completion_metrics/third_party/testing
```
- **Before (2fa2d7ed23a):** `1:38:46.661000`, exit code 0, **0** skipped files, **0** exceptions, **175,553** completion sites (`172,612` successful, `2,941` unsuccessful).
- **After (9bc8bb065eb):** `1:36:40.317000`, exit code 0, **0** skipped files, **0** exceptions, **175,553** completion sites (`172,612` successful, `2,941` unsuccessful).

---

## Structural Diff of Relevance Tables

- **File size:** `1,864 → 4,401` lines in `pkg/analysis_server/lib/src/services/completion/dart/relevance_tables.g.dart` (`+5,165` / `-2,628` diff hunk lines).
- **Shipping vs. test split:** `defaultTestElementKindRelevance` and `defaultTestKeywordRelevance` are now populated independently from the corpus rather than aliased to the shipping tables.

| Table | Before (2fa2d7ed23a) | After (9bc8bb065eb) | Added | Removed |
|---|---:|---:|---:|---:|
| `defaultElementKindRelevance` | 115 | 136 | +31 | -10 |
| `defaultKeywordRelevance` | 94 | 112 | +27 | -9 |
| `defaultTestElementKindRelevance` | 115 (aliased) | 135 (distinct) | +31 | -11 |
| `defaultTestKeywordRelevance` | 94 (aliased) | 108 (distinct) | +25 | -11 |

- **Added shipping ElementKind locations (31):** `ArgumentList_enumConstantArguments_named`, `ArgumentList_enumConstantArguments_unnamed`, `AssignedVariablePattern_identifier`, `CaseClause_pattern`, `CompilationUnit_directive`, `CompilationUnit_start`, `ConstantPattern_expression`, `DeclaredVariablePattern_type`, `DotShorthandConstructorInvocation_constructorName`, `DotShorthandPropertyAccess_propertyName`, `EnumDeclaration_member`, `ExtensionOnClause_extendedType`, `ExtensionTypeDeclaration_member`, `ForEachPartsWithPattern_iterable`, `ForEachPartsWithPattern_pattern`, `LogicalOrPattern_rightOperand`, `MapPatternEntry_value`, `NullAwareElement_value`, `ObjectPattern_type`, `PatternField_pattern`, `PatternVariableDeclaration_expression`, `PrimaryConstructorDeclaration_fieldType`, `RecordLiteral_fields`, `RecordTypeAnnotation_fields`, `SimpleFormalParameter_type`, `SwitchExpressionCase_expression`, `SwitchExpressionCase_expression_withPatternVariables`, `SwitchExpression_expression`, `SwitchExpression_pattern`, `SwitchPatternCase_pattern`, `WhenClause_expression`.
- **Removed shipping ElementKind locations (10):** `AssertInitializer_message`, `AssertStatement_message`, `BinaryExpression_>>_rightOperand`, `ClassTypeAlias_superclass`, `ExtensionDeclaration_extendedType`, `ForStatement_body`, `IfElement_afterThen`, `PrefixExpression_--_operand`, `PrefixExpression_~_operand`, `WhileStatement_body`.

### Verification of the const and CONSTRUCTOR Fix

| Location | Before (2fa2d7ed23a) | v1 Rebuild (bf78a27edc3, pre-fix) | After v2 Rebuild (9bc8bb065eb) |
|---|---|---|---|
| `DefaultFormalParameter_defaultValue` | `CLASS` `0.719..1.000`, `CONSTRUCTOR` `0.199..0.307`; `const` `0.307..0.452` | `CONSTRUCTOR` **missing**; `CLASS` `0.046..0.090`; `const` `0.345..0.587` | `CONSTRUCTOR` **restored #1 kind** (`0.132..0.256` shipping, `0.145..0.254` test) > `CLASS` `0.039..0.079`; `const` `0.430..0.640` |
| `ConditionalExpression_thenExpression` | `CONSTRUCTOR` `0.703..1.000` > `CLASS` `0.513..0.703`; `const` `0.048..0.069` | `CLASS` `0.366..0.475` > `CONSTRUCTOR` `0.277..0.366`; `const` `0.150..0.192` | `CONSTRUCTOR` `0.377..0.499` > `CLASS` `0.269..0.377`; `const` `0.146..0.187` |
| `ConditionalExpression_elseExpression` | `CONSTRUCTOR` `0.722..1.000` > `CLASS` `0.544..0.722`; `const` `0.055..0.071` | `CLASS` `0.342..0.437` > `CONSTRUCTOR` `0.178..0.255`; `const` `0.099..0.134` | `CONSTRUCTOR` `0.351..0.451` > `CLASS` `0.257..0.351`; `const` `0.096..0.130` |
| `ArgumentList_function_named` | `FIELD` `0.500..1.000`, `PARAM`, `LOCAL`, `FUNCTION` (no `CONSTRUCTOR`/`CLASS`) | `CLASS` `0.077..0.095` > `CONSTRUCTOR` `0.018..0.031`; `const` `0.118..0.156` | `CONSTRUCTOR` `0.112..0.138` > `CLASS` `0.087..0.112`; `const` `0.169..0.199` |
| `ArgumentList_constructor_named` | `LOCAL`, `CLASS` `0.321..0.492` > `CONSTRUCTOR` `0.192..0.321`; `const` `0.031..0.042` | `PARAM`, `LOCAL`, `FIELD`, `CONSTRUCTOR` `0.339..0.462` > `CLASS` `0.230..0.339` | `PARAM`, `LOCAL`, `CONSTRUCTOR` `0.457..0.606` > `FIELD` `0.325..0.457` > `CLASS` `0.218..0.325`; `const` `0.144..0.177` |
| `BinaryExpression_??_rightOperand` | `CONSTRUCTOR` `0.731..1.000` > `CLASS` `0.467..0.578`; `const` `0.009..0.017` | `CLASS` `0.231..0.299` > `CONSTRUCTOR` `0.174..0.231`; `const` `0.463..0.558` | `CONSTRUCTOR` `0.268..0.353` > `CLASS` `0.121..0.189`; `const` `0.541..0.639` |

### ElementKind.EXTENSION_TYPE Coverage
- **Shipping (`defaultElementKindRelevance`):** **51** locations populated (top weights: `ExtensionTypeDeclaration_member` `0.054..0.126`, `ImplementsClause_interface` `0.026..0.098`, `HideCombinator_hiddenName` `0.045..0.065`, `ExtensionOnClause_extendedType` `0.029..0.047`, `RecordTypeAnnotation_fields` `0.024..0.034`, `PrimaryConstructorDeclaration_fieldType` `0.021..0.031`).
- **Test (`defaultTestElementKindRelevance`):** **24** locations populated (top weights: `SetOrMapLiteral_element` `0.092..0.138`, `ExtensionTypeDeclaration_member` `0.054..0.126`, `ClassDeclaration_member` `0.018..0.025`, `PrimaryConstructorDeclaration_fieldType` `0.014..0.022`).

---

## Top 15 Location Improvements

*(Ranked by `RR Delta = count * (After MRR - Before MRR)` where `MRR = 1 / Inv MRR`.)*

| Location | Count | Before Inv MRR | After Inv MRR | Before MRR | After MRR | RR Delta | Result |
|---|---:|---:|---:|---:|---:|---:|---|
| `IfStatement_condition` | 4,532 | 7.052 | **2.025** | 0.1418 | **0.4938** | **+1,595.37** | **better** |
| `ArgumentList_constructor_named` | 13,312 | 3.676 | **3.153** | 0.2720 | **0.3172** | **+600.68** | **better** |
| `SwitchPatternCase_pattern` | 901 | 4.266 | **1.228** | 0.2344 | **0.8143** | **+522.51** | **better** |
| `SwitchExpression_pattern` | 585 | 2.836 | **1.049** | 0.3526 | **0.9533** | **+351.40** | **better** |
| `ArgumentList_method_unnamed` | 17,948 | 1.866 | **1.845** | 0.5359 | **0.5420** | **+109.48** | **better** |
| `ArgumentList_annotation_named` | 125 | 51.699 | **1.641** | 0.0193 | **0.6094** | **+73.76** | **better** |
| `ArgumentList_method_named` | 3,533 | 2.130 | **2.040** | 0.4695 | **0.4902** | **+73.18** | **better** |
| `PropertyAccess_propertyName` | 45,303 | 2.452 | **2.443** | 0.4078 | **0.4093** | **+68.07** | **better** |
| `ArgumentList_constructor_unnamed` | 4,596 | 3.822 | **3.644** | 0.2616 | **0.2744** | **+58.74** | **better** |
| `AssignmentExpression_rightHandSide` | 2,308 | 2.471 | **2.357** | 0.4047 | **0.4243** | **+45.18** | **better** |
| `IfElement_condition` | 591 | 6.916 | **4.635** | 0.1446 | **0.2157** | **+42.05** | **better** |
| <code>BinaryExpression_&#124;&#124;_rightOperand</code> | 785 | 2.586 | **2.278** | 0.3867 | **0.4390** | **+41.04** | **better** |
| `VariableDeclaration_initializer` | 5,232 | 4.328 | **4.192** | 0.2311 | **0.2385** | **+39.22** | **better** |
| `ExpressionFunctionBody_expression` | 3,112 | 4.946 | **4.656** | 0.2022 | **0.2148** | **+39.19** | **better** |
| `AwaitExpression_expression` | 3,493 | 3.784 | **3.634** | 0.2643 | **0.2752** | **+38.10** | **better** |

*(Notable `const`/`CONSTRUCTOR` locations outside Top 15: `ConstructorDeclaration_initializer` count=172, `1.441 → 1.099`, `+37.14` RR; `ConditionalExpression_elseExpression` count=1,141, `5.450 → 4.746`, `+31.06` RR; `ConditionalExpression_thenExpression` count=1,210, `5.810 → 5.360`, `+17.48` RR; `ArgumentList_function_named` count=136, `2.487 → 2.229`, `+6.33` RR; `BinaryExpression_??_rightOperand` count=649, `5.725 → 5.588`, `+2.78` RR.)*

---

## Top 15 Location Regressions

*(Ranked by `RR Delta = count * (After MRR - Before MRR)`.)*

| Location | Count | Before Inv MRR | After Inv MRR | Before MRR | After MRR | RR Delta | Result |
|---|---:|---:|---:|---:|---:|---:|---|
| `Block_statement` | 11,761 | 4.379 | 4.562 | 0.2284 | 0.2192 | **-107.74** | **worse** |
| `DefaultFormalParameter_defaultValue` | 82 | 1.267 | 2.165 | 0.7893 | 0.4619 | **-26.84** | **worse** |
| `BinaryExpression_&&_rightOperand` | 1,129 | 2.117 | 2.206 | 0.4724 | 0.4533 | **-21.52** | **worse** |
| `InterpolationExpression_expression` | 2,567 | 2.028 | 2.047 | 0.4931 | 0.4885 | **-11.75** | **worse** |
| `SwitchMember_statement` | 434 | 2.728 | 2.883 | 0.3666 | 0.3469 | **-8.55** | **worse** |
| `SpreadElement_expression` | 136 | 2.034 | 2.165 | 0.4916 | 0.4619 | **-4.05** | **worse** |
| `SwitchExpressionCase_expression` | 37 | 2.016 | 2.482 | 0.4960 | 0.4029 | **-3.45** | **worse** |
| `BinaryExpression_-_rightOperand` | 392 | 2.520 | 2.567 | 0.3968 | 0.3896 | **-2.85** | **worse** |
| `ReturnStatement_expression` | 1,995 | 2.688 | 2.698 | 0.3720 | 0.3706 | **-2.75** | **worse** |
| `BinaryExpression_*_rightOperand` | 271 | 2.183 | 2.229 | 0.4581 | 0.4486 | **-2.56** | **worse** |
| `IfStatement_thenStatement` | 167 | 2.898 | 3.020 | 0.3451 | 0.3311 | **-2.33** | **worse** |
| `BinaryExpression_<_rightOperand` | 246 | 3.614 | 3.698 | 0.2767 | 0.2704 | **-1.55** | **worse** |
| `IndexExpression_index` | 962 | 1.390 | 1.393 | 0.7194 | 0.7179 | **-1.49** | **worse** |
| `ForElement_body` | 15 | 3.658 | 5.260 | 0.2734 | 0.1901 | **-1.25** | **worse** |
| `RecordLiteral_fields` | 153 | 1.482 | 1.496 | 0.6748 | 0.6684 | **-0.97** | **worse** |

---

## Missing Information Summary

- **Missing completion locations (unchanged, 17):** `ArgumentList/{AsExpression,ConditionalExpression,FunctionExpressionInvocation,FunctionReference,PrefixedIdentifier,PropertyAccess}`, `ConstructorName/SimpleIdentifier`, `ListLiteral/{AsExpression,ConditionalExpression,FunctionExpressionInvocation,PrefixedIdentifier,PropertyAccess}`, `MethodInvocation/SimpleIdentifier`, `RecordLiteral/{ConditionalExpression,PrefixedIdentifier,PropertyAccess}`, `SetOrMapLiteral/PrefixedIdentifier`.
- **Missing tables before → after (`21 → 8`):**
  - **Resolved (16):** `ArgumentList_enumConstantArguments_unnamed`, `ConstantPattern_expression`, `DotShorthandConstructorInvocation_constructorName`, `DotShorthandPropertyAccess_propertyName`, `ForEachPartsWithPattern_iterable`, `LogicalOrPattern_rightOperand`, `NullAwareElement_value`, `PatternField_pattern`, `PatternVariableDeclaration_expression`, `RecordLiteral_fields`, `SwitchExpressionCase_expression`, `SwitchExpressionCase_expression_withPatternVariables`, `SwitchExpression_expression`, `SwitchExpression_pattern`, `SwitchPatternCase_pattern`, `WhenClause_expression`.
  - **Added (3):** `AssertStatement_message` (1 test site), `ForStatement_body` (8 test sites), `PrefixExpression_--_operand` (3 test sites) — dropped from the training tables as too rare to retain entries.
  - **Remaining (8):** `ArgumentList__unnamed`, `AssertStatement_message`, `CascadeExpression_cascadeSection`, `DotShorthandInvocation_memberName`, `ForStatement_body`, `PatternAssignment_expression`, `PrefixExpression_--_operand`, `RelationalPattern_<_operand`.

---

## Unsuccessful Completions Latency Distribution and Highlights

- **Unsuccessful completions (identical Before & After: 2,941 / 1.68%):**
  - By element kind: `CLASS` 1,199 (40.77%), `METHOD` 874 (29.72%), `null` 353 (12.00%), `LOCAL_VARIABLE` 253 (8.60%), `PARAMETER` 117 (3.98%), `ENUM` 95 (3.23%), `CONSTRUCTOR` 33 (1.12%), `FUNCTION` 10 (0.34%), `EXTENSION_TYPE` 4 (0.14%), `EXTENSION` 2 (0.07%), `LIBRARY` 1 (0.03%).
  - Top missed tokens: `setState` (606, 20.61%), `Icons` (390, 13.26%), `DefaultSettings` (251, 8.53%), `TablerIcons` (104, 3.54%), `Colors` (95, 3.23%), `stows` (94, 3.20%), `l10n` (60, 2.04%), `Dimens` (52, 1.77%).

### Latency Metrics Comparison

| Latency Metric | Before (2fa2d7ed23a) | After (9bc8bb065eb) | Delta | Result |
|---|---:|---:|---:|---|
| **Mean (ms)** | 32.190 | **31.589** | **-0.601 ms (-1.87%)** | **better** |
| **p50 (ms)** | 29 | 29 | 0 ms | unchanged |
| **p90 (ms)** | 70 | **69** | **-1 ms** | **better** |
| **p95 (ms)** | 83 | **81** | **-2 ms** | **better** |
| **Count > 2s** | 3 | 3 | 0 | unchanged |
| **Max (ms)** | 4,144 | **3,148** | **-996 ms (-24.03%)** | **better** |

- **Completion ms bucket distribution (`[bucket ms]: count`):**
  - **Before:** `[0] 71,815`, `[10] 8,892`, `[20] 5,881`, `[30] 9,775`, `[40] 25,053`, `[50] 21,478`, `[60] 11,697`, `[70] 7,422`, `[80] 3,997`, `[90] 1,722`, `[100+] 4,880`.
  - **After:** `[0] 71,855`, `[10] 8,843`, `[20] 6,188`, `[30] 10,958`, `[40] 27,694`, `[50] 18,188`, `[60] 11,724`, `[70] 7,188`, `[80] 3,715`, `[90] 1,635`, `[100+] 4,624`.
- **Slowest sites:**
  - Before top 3: `LmsTranslator` (`saber/scripts/translate_missing_translations.dart:16:20`, 4,144 ms), `IntegrationTestWidgetsFlutterBinding` (`fluffychat/integration_test/mobile_test.dart:16:3`, 2,975 ms), `shelf_io` (`shelf/_shelf_compliance/bin/shelf_echo.dart:10:24`, 2,511 ms).
  - After top 3: `LmsTranslator` (3,148 ms), `IntegrationTestWidgetsFlutterBinding` (2,970 ms), `WebSocketHandler` (`shelf_web_socket/lib/src/web_socket_handler.dart:33:3`, 2,267 ms).
- **Worst-ranked completion highlights:**
  - `In class`: `saber/lib/pages/home/settings.dart:554:27` (`Icons`) improved rank `40,305 → 38,583`.
  - `In local variable`: `finamp/lib/menus/track_menu.dart:387:23` improved rank `16,912 → 14,556`.
  - `In prefix`: `saber/lib/components/canvas/image/png_editor_image.dart:119:29` regressed rank `54,049 → 62,230`.
