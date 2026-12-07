# Developer Test Report: `Extern<T>` and `ForeignRuntime<T>`

* Test design: [developers_test_design.md](developers_test_design.md)
* Date: 2026-12-07

## 1. Summary

**121 / 121 test cases passed. There were no failures, crashes or timeouts.**

| Total | PASS | FAIL | Positive | Negative |
|---|---|---|---|---|
| 121 | 121 | 0 | 80 | 41 |

The positive tests are 77 compile-and-run tests and 3 compile-only tests. One of the run tests compares the program
output against an expected evaluation trace, and one of the compile-only tests checks the compiler warnings.

## 2. Environment

| Item | Value |
|---|---|
| Host | Linux 5.15.0-185-generic, x86_64, 96 cores |
| Compiler | `cjc` 0.0.1 (cjnative), target `x86_64-unknown-linux-gnu` |
| `cangjie_compiler` | `03625601` (2026-12-04) |
| `cangjie_runtime` | `55bdb82f` (2026-12-04) |
| `cangjie_test` | `412f68c2da` (2026-11-27) |
| `cangjie_test_framework` | `08c5fa0` (2026-11-16), Python 3.10.12 |
| Config | `LLT/configs/cjnative/cjnative_test.cfg` |

Command:

```bash
source /home/claudio/cangjie_main/software/cangjie/envsetup.sh
cd /home/claudio/cangjie_main/cangjie_test_framework
python3 main.py --test_cfg=.../LLT/configs/cjnative/cjnative_test.cfg \
    --test_list=.../LLT/extern_testlist .../LLT -j 16 --timeout 300 -pFAIL
```

Output:

```text
Running test cases: 100.00% (121/121)
TestSuiteTask: cangjie_cjnative_test, Total: 121, PASS: 121, FAIL: 0,
  cjnative_test_cfg, total: 121, PASS: 121, FAIL: 0,
```

The whole run took about 14 s of wall time with 16 jobs. Each case took about 5 s, which is mostly the time to compile
and link it.

## 3. Results by area

The areas are the ones defined in the [test design](developers_test_design.md#3-test-areas).

| # | Area | Tests | Positive | Negative | Result |
|---|---|---|---|---|---|
| 1 | `std.core` API | 5 | 5 | 0 | PASS |
| 2 | Extending `Extern` | 3 | 1 | 2 | PASS |
| 3 | Member access and update | 5 | 4 | 1 | PASS |
| 4 | Index access and update | 10 | 8 | 2 | PASS |
| 5 | Dynamic calls | 6 | 5 | 1 | PASS |
| 6 | Operators and assignment | 13 | 10 | 3 | PASS |
| 7 | Implicit conversion | 31 | 22 | 9 | PASS |
| 8 | Generic inference | 18 | 8 | 10 | PASS |
| 9 | Runtime types | 16 | 12 | 4 | PASS |
| 10 | `const` code | 6 | 2 | 4 | PASS |
| 11 | Global init and `unsafe` | 8 | 3 | 5 | PASS |
| | **Total** | **121** | **80** | **41** | **PASS** |

Tests and results that need a closer look:

- **Evaluation order** (`evaluationOrder.cj`). The traces match §3.2.2. For example, the compound assignment
  `e[i] += v` produces the trace `expr4() expr5() [] .+ expr6() .+() []=`, which shows that the receiver and the index
  are evaluated only once.
- **Compound index sharing** (`compoundIndex*.cj`, `compoundControlFlowIndexSharing.cj`). These pass, which confirms
  the CHIR `ProcessMapExpr` change: the index is evaluated once and converted once for each operator that takes
  `Extern<T>`.
- **Multi-package** (`toExtern/coalescingPackages`). The conversion in `o ?? v` is kept in generic and `@Frozen` code
  imported from a library package.
- **Negative tests.** All 41 report their expected diagnostics with the exact counts, and none of them crashes the
  compiler: every one also checks for the absence of `Assertion` or `Internal Compiler Error`.
- **Generated stress tests** (`*LLMGen.cj`, 7 files, about 3,400 lines in total). All of them pass.

## 4. Notes

- The framework reports `coalescingPackages/src/lib/lib.cj` as `UNRESOLVED`. This is expected: it is a library
  compiled by `coalescingPackages/src/main.cj`, not a test case.
- The forced cast from Appendix A (`forced_cast`) is excluded in `extern_testlist`, because it is not implemented.
- This run covers Linux x86_64 only. Other platforms, and the full LLT regression run required by the exit criterion,
  are not part of this report.

## 5. Conclusion

All the areas in the test design are covered, and every test passes. As far as this suite can show, the implementation
of `Extern<T>` and `ForeignRuntime<T>` matches the architecture document on Linux x86_64. A full LLT run on all target
platforms is still needed to meet the exit criterion.
