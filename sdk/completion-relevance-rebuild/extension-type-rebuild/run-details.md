# Completion Relevance Table Rebuild: Run Details & Full Outputs

> **Interim results note:** These metrics come from the initial 4-repo + `saber/packages/*` run comparing 9be66f8e5ae → d123700d6fe (`110,646` completion sites, with `438` files skipped in `krille-chan_fluffychat` and `saber-notes_saber` because their older pinned commits failed `flutter pub get`). Commit d123700d6fe on `yoshi/rebuild-completion-tables` has since been amended to bf78a27edc3 to update those two `testing.txt` hashes (`relevance_tables.g.dart` and all tests are unchanged), and a full 6-repo Before vs. After `completion_metrics` re-run is currently in progress.

**Detailed Results:** [detailed-results.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/detailed-results.md)  
**Test Diff Audit:** [test-diff-review.md](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/test-diff-review.md)

**Raw Captured Logs:**
- Verbose table rebuild output: [rebuild-tables-verbose.log](https://github.com/DanTupBot/issue-assets/blob/main/sdk/completion-relevance-rebuild/extension-type-rebuild/rebuild-tables-verbose.log)
- Before / After `completion_metrics` outputs: *Full 6-repo raw logs are currently regenerating after fixing corpus pub resolution in bf78a27edc3.*

---

## 1. Environment & Corpus Details

- **Before commit:** 9be66f8e5ae (`yoshi/local-variable-distance`, corresponding to CL 586981)
- **After commit:** d123700d6fe (`yoshi/rebuild-completion-tables`, `[analysis_server] Enable EXTENSION_TYPE and rebuild completion relevance tables`)
- **Dart SDK:** `Dart SDK version: 3.15.0-40.0.dev (dev) (Fri Oct 16 09:02:58 2026 -0700) on "linux_x64"` (`./tools/sdks/dart-sdk/bin/dart`)
- **Sequential benchmarking:** Both `completion_metrics.dart` runs executed back-to-back on an otherwise idle container with identical CLI arguments so CPU contention did not skew completion latency.

### Training Corpus (`/home/ubuntu/completion_metrics/third_party/training`)
All 20 repositories listed in `pkg/analysis_server/tool/code_completion/data/training.txt` were present (12,301 `.dart` files total):

- `ImranR98_Obtainium` (177), `TomBursch_kitchenowl` (331), `X-Wei_flutter_catalog` (157), `bostrot_wslmanager` (351), `dart-lang_dart_style` (104), `dart-lang_pub-dev` (688), `edde746_plezy` (1,758), `flame-engine_flame` (2,007), `flutter_devtools` (1,088), `flutter_games` (184), `flutter_genui` (342), `flutter_samples` (498), `gokadzev_Musify` (377), `imaNNeo_fl_chart` (246), `kevmoo_slide_puzzle` (40), `nank1ro_flutter-shadcn-ui` (403), `openfoodfacts_smooth-app` (899), `pounat_absorb` (619), `rrousselGit_riverpod` (1,654), `wanghongenpin_proxypin` (378).

### Testing Corpus (`/home/ubuntu/completion_metrics/third_party/testing`)
All 6 repositories listed in `pkg/analysis_server/tool/code_completion/data/testing.txt` were present (1,434 `.dart` files total):

| Repository | `.dart` Files | Skipped (Before & After) | Notes |
|---|---:|---:|---|
| `dart-lang_shelf` | 104 | 0 | Resolved as 9 sub-packages |
| `finamp-app_finamp` | 403 | 0 | Resolved cleanly (`Resolving 600 files...`) |
| `gskinnerTeam_flutter-wonderous-app` | 194 | 0 | Resolved cleanly (`Resolving 657 files...`) |
| `simplezhli_flutter_deer` | 232 | 0 | Resolved cleanly (`Resolving 385 files...`) |
| `saber-notes_saber` | 251 | 197 | `packages/sbn` (12), `packages/onyxsdk_pen` (13), `packages/onyxsdk_pen/example` (5) resolved; root app lacks `.dart_tool/package_config.json` |
| `krille-chan_fluffychat` | 250 | 241 | Lacks `.dart_tool/package_config.json`; only 9 standalone files without missing package URIs were analyzed |
| **Total** | **1,434** | **438** | Identical 110,646 completions evaluated in both runs |

---

## 2. Exact Commands & Verification Results

### Table Rebuild
```bash
./tools/sdks/dart-sdk/bin/dart pkg/analysis_server/tool/code_completion/relevance_table_generator.dart --verbose /home/ubuntu/completion_metrics/third_party/training > /home/ubuntu/.gemini/antigravity-cli/brain/17e7e0fe-488f-4c15-b657-5f7db80dd0e8/scratch/rebuild_tables_verbose.log 2>&1
```
- Duration: `0:07:42.555000` (exit code 0).
- Skipped files: **2** of 12,301:
  1. `bostrot_wslmanager/test/layer_processor_test.dart`: `Target of URI doesn't exist: 'package:test/test.dart'` + undefined test names (`setUp`, `tearDown`, `test`, `expect`, etc.).
  2. `flutter_samples/add_to_app/ios_content_resizing/ios_content_resizing/flutter_module/test/widget_test.dart`: undefined types `CounterModel`, `Contents` and invalid `implements`.

### Phase 1 Verification Commands (all passed after final edit, exit code 0)
1. `./tools/sdks/dart-sdk/bin/dart analyze pkg/analysis_server` → `No issues found!`
2. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/services/completion/dart/test_all.dart` → `+2812: All tests passed!`
3. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/src/services/completion/test_all.dart` → `+359: All tests passed!`
4. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/domain_completion_test.dart` → `+60: All tests passed!`
5. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/lsp/completion_dart_test.dart` → `+240: All tests passed!`
6. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/tool/completion_metrics/test_all.dart` → `+68: All tests passed!`
7. `./tools/sdks/dart-sdk/bin/dart --enable-asserts pkg/analysis_server/test/verify_sorted_test.dart` → `+4410: All tests passed!`

*(Note: `TextExpectationsCollector.updatingIsEnabled` verified as `false` with empty `git diff` on `text_expectations.dart`.)*

### Phase 2 `completion_metrics` Command
```bash
./tools/sdks/dart-sdk/bin/dart pkg/analysis_server/tool/code_completion/completion_metrics.dart \
  --print-mrr-by-location \
  --print-missing-information \
  --print-missed-completion-summary \
  --print-worst-results \
  --print-slowest-results \
  /home/ubuntu/completion_metrics/third_party/testing
```
- **Before (9be66f8e5ae):** `0:53:14.442000` (exit code 0)
- **After (d123700d6fe):** `0:52:22.376000` (exit code 0)

---

## 3. Structural Diff of `relevance_tables.g.dart`

File diff: `+3,845 / -1,311` lines (`relevance_tables.g.dart` grew from 1,864 lines to 4,398 lines because `defaultTestElementKindRelevance` and `defaultTestKeywordRelevance` are now emitted as separate tables rather than aliases of `defaultElementKindRelevance` / `defaultKeywordRelevance`).

| Table | Before Locs | After Locs | Added | Removed | `EXTENSION_TYPE` Entries |
|---|---:|---:|---:|---:|---:|
| `defaultElementKindRelevance` | 115 | 136 | 31 | 10 | 51 locations (34 non-zero) |
| `defaultTestElementKindRelevance` | 115 (alias) | 135 | 31 | 11 | 24 locations |
| `defaultKeywordRelevance` | 94 | 112 | 27 | 9 | — |
| `defaultTestKeywordRelevance` | 94 (alias) | 108 | 26 | 12 | — |

**Top non-zero `EXTENSION_TYPE` probability ranges in `defaultElementKindRelevance`:**
- `ExtensionTypeDeclaration_member`: `(0.054, 0.126)`
- `ImplementsClause_interface`: `(0.025, 0.096)`
- `HideCombinator_hiddenName`: `(0.045, 0.065)`
- `ExtensionOnClause_extendedType`: `(0.029, 0.046)`
- `PrimaryConstructorDeclaration_fieldType`: `(0.021, 0.031)`
- `RecordTypeAnnotation_fields`: `(0.014, 0.021)`
- `AsExpression_type`: `(0.011, 0.017)`
- `SimpleFormalParameter_type`: `(0.006, 0.011)`
- `NullAwareElement_value`: `(0.005, 0.016)`
- `FormalParameterList_parameter`: `(0.006, 0.009)`

---

## 4. Detailed `completion_metrics` Comparisons

### Top 15 Location Improvements

*(Weighted by `count * delta_MRR`.)*

| Location | Count | Before Inv MRR | After Inv MRR | Before MRR | After MRR | RR Delta | Result |
|---|---:|---:|---:|---:|---:|---:|---|
| `IfStatement_condition` | 2,720 | 6.551 | **2.109** | 0.1526 | **0.4742** | **+874.51** | **better** |
| `SwitchPatternCase_pattern` | 683 | 4.288 | **1.207** | 0.2332 | **0.8285** | **+406.58** | **better** |
| `ArgumentList_constructor_named` | 8,184 | 3.381 | **2.974** | 0.2958 | **0.3362** | **+331.26** | **better** |
| `SwitchExpression_pattern` | 527 | 2.860 | **1.029** | 0.3497 | **0.9718** | **+327.88** | **better** |
| `PropertyAccess_propertyName` | 27,664 | 2.364 | **2.348** | 0.4230 | **0.4259** | **+79.74** | **better** |
| `ArgumentList_annotation_named` | 125 | 51.699 | **1.641** | 0.0193 | **0.6094** | **+73.76** | **better** |
| `ArgumentList_method_unnamed` | 11,681 | 1.976 | **1.960** | 0.5061 | **0.5102** | **+48.26** | **better** |
| `ArgumentList_constructor_unnamed` | 2,648 | 3.457 | **3.281** | 0.2893 | **0.3048** | **+41.09** | **better** |
| `ArgumentList_method_named` | 2,085 | 2.070 | **1.990** | 0.4831 | **0.5025** | **+40.49** | **better** |
| `VariableDeclaration_initializer` | 3,221 | 4.607 | **4.386** | 0.2171 | **0.2280** | **+35.23** | **better** |
| `ConstructorDeclaration_initializer` | 123 | 1.434 | **1.059** | 0.6974 | **0.9443** | **+30.37** | **better** |
| `ExpressionFunctionBody_expression` | 1,914 | 4.725 | **4.396** | 0.2116 | **0.2275** | **+30.32** | **better** |
| `AssignmentExpression_rightHandSide` | 1,519 | 2.487 | **2.384** | 0.4021 | **0.4195** | **+26.39** | **better** |
| `AwaitExpression_expression` | 2,061 | 3.494 | **3.347** | 0.2862 | **0.2988** | **+25.91** | **better** |
| `ArgumentList_function_unnamed` | 388 | 1.543 | **1.400** | 0.6481 | **0.7143** | **+25.68** | **better** |

### Top 15 Location Regressions

*(Weighted by `count * delta_MRR`.)*

| Location | Count | Before Inv MRR | After Inv MRR | Before MRR | After MRR | RR Delta | Result |
|---|---:|---:|---:|---:|---:|---:|---|
| `Block_statement` | 8,008 | 4.228 | 4.422 | 0.2365 | 0.2261 | **-83.09** | **worse** |
| `DefaultFormalParameter_defaultValue` | 58 | 1.147 | 2.418 | 0.8718 | 0.4136 | **-26.58** | **worse** |
| `ParenthesizedExpression_expression` | 858 | 2.727 | 2.811 | 0.3667 | 0.3557 | **-9.40** | **worse** |
| `InterpolationExpression_expression` | 1,727 | 1.997 | 2.018 | 0.5008 | 0.4955 | **-9.00** | **worse** |
| `MapLiteralEntry_value` | 183 | 3.115 | 3.487 | 0.3210 | 0.2868 | **-6.27** | **worse** |
| `BinaryExpression_&&_rightOperand` | 716 | 2.174 | 2.204 | 0.4600 | 0.4537 | **-4.48** | **worse** |
| `SwitchMember_statement` | 301 | 2.459 | 2.539 | 0.4067 | 0.3939 | **-3.86** | **worse** |
| `SwitchExpressionCase_expression` | 22 | 1.938 | 2.634 | 0.5160 | 0.3797 | **-3.00** | **worse** |
| `SpreadElement_expression` | 79 | 1.914 | 2.045 | 0.5225 | 0.4890 | **-2.64** | **worse** |
| `BinaryExpression_==_rightOperand` | 1,044 | 9.483 | 9.686 | 0.1055 | 0.1032 | **-2.31** | **worse** |
| `BinaryExpression_-_rightOperand` | 259 | 2.424 | 2.477 | 0.4125 | 0.4037 | **-2.29** | **worse** |
| `BinaryExpression_*_rightOperand` | 167 | 2.468 | 2.554 | 0.4052 | 0.3915 | **-2.28** | **worse** |
| `BinaryExpression_>=_rightOperand` | 49 | 3.088 | 3.435 | 0.3238 | 0.2911 | **-1.60** | **worse** |
| `ReturnStatement_expression` | 1,312 | 2.581 | 2.589 | 0.3874 | 0.3862 | **-1.57** | **worse** |
| `BinaryExpression_<_rightOperand` | 147 | 3.652 | 3.776 | 0.2738 | 0.2648 | **-1.32** | **worse** |

*(Notable small-sample drop outside top 15 by RR weight: `ForElement_body` with `count=7` moved from inv MRR `5.453` to `20.166`, RR delta `-0.94`.)*

### Missing Information Summary

- **Missing completion locations (unchanged, 17):** `ArgumentList/{AsExpression,ConditionalExpression,FunctionExpressionInvocation,FunctionReference,PrefixedIdentifier,PropertyAccess}`, `ConstructorName/SimpleIdentifier`, `ListLiteral/{AsExpression,ConditionalExpression,FunctionExpressionInvocation,PrefixedIdentifier,PropertyAccess}`, `MethodInvocation/SimpleIdentifier`, `RecordLiteral/{ConditionalExpression,PrefixedIdentifier,PropertyAccess}`, `SetOrMapLiteral/PrefixedIdentifier`.
- **Missing tables resolved (16):** `ArgumentList_enumConstantArguments_unnamed`, `ConstantPattern_expression`, `DotShorthandConstructorInvocation_constructorName`, `DotShorthandPropertyAccess_propertyName`, `ForEachPartsWithPattern_iterable`, `LogicalOrPattern_rightOperand`, `NullAwareElement_value`, `PatternField_pattern`, `PatternVariableDeclaration_expression`, `RecordLiteral_fields`, `SwitchExpressionCase_expression`, `SwitchExpressionCase_expression_withPatternVariables`, `SwitchExpression_expression`, `SwitchExpression_pattern`, `SwitchPatternCase_pattern`, `WhenClause_expression`.
- **Missing tables added (2):** `AssertStatement_message`, `PrefixExpression_--_operand` (only 1 and 2 test occurrences respectively; too rare in the training corpus to retain table entries).
- **Missing tables remaining (3):** `AssertStatement_message`, `PatternAssignment_expression`, `PrefixExpression_--_operand`.

### Unsuccessful Completions, Latency Distribution & Worst/Slowest Highlights

- **Unsuccessful completions (identical Before & After, 1,763 / 1.59%):** By element kind: `CLASS` 706 (40.05%), `METHOD` 497 (28.19%), `LOCAL_VARIABLE` 194 (11.00%), `null` 134 (7.60%), `PARAMETER` 110 (6.24%), `ENUM` 95 (5.39%), `CONSTRUCTOR` 18 (1.02%), `FUNCTION` 5 (0.28%), `EXTENSION_TYPE` 4 (0.23%). Top missed tokens: `setState` (254), `DefaultSettings` (251), `TablerIcons` (104), `Icons` (68), `l10n` (58), `Colors` (57).
- **Completion ms distribution:**
  - Before: `[0] 47116 [10] 5817 [20] 5792 [30] 10084 [40] 18982 [50] 9893 [60] 5577 [70] 2437 [80] 1024 [90] 533 [100] 1628`
  - After: `[0] 47083 [10] 6298 [20] 7084 [30] 8938 [40] 19262 [50] 9541 [60] 5338 [70] 2217 [80] 894 [90] 500 [100] 1728`
- **Slowest completion:** Both runs hit their single `> 2s` outlier at `dart-lang_shelf/pkgs/_shelf_compliance/bin/shelf_echo.dart:10:24` (`shelf_io`, `prefix` group): 2,251 ms Before vs. 2,299 ms After.
- **Worst results shifts:**
  - `parameter` worst rank improved dramatically from **9,392 → 2,766**.
  - `static member` worst rank improved from **14,063 → 12,171**.
  - `local variable` worst rank improved from **16,912 → 14,555**.
  - `local function` worst rank improved slightly from **2,233 → 2,077** (`item_collection_list_tile.dart:140` where local variables outrank local function `buildAdditionalInfoIcon`).
  - `class` worst entries shifted from `finamp/lib/main.dart:1217` (rank 21,263) to `finamp/lib/menus/track_menu.dart:316` (rank 20,078, `TablerIcons` behind 14,542 `IconData` constants).
