# Developer Test Design: `Extern<T>` and `ForeignRuntime<T>`

* Architecture: [extern_architecture.md](extern_architecture.md)
* Test location: `cangjie_test/testsuites/LLT/Runtime/CJNative/extern`
* Test list: `cangjie_test/testsuites/LLT/extern_testlist`

## 1. Scope

In scope:

- `std.core`: the `Extern<T>` struct, the `ForeignRuntime<T>` interface and the new exceptions (architecture §3.1).
- Sema: the typing rules for implicit conversions and dynamic operations (§3.2.1, §4.1).
- `DesugarExtern`: the translation to `ForeignRuntime` calls, including compound assignment (§3.2.2, §3.2.3, §4.3).
- CHIR: the dereferencing of mapped values in compound assignment (§4.3.3).
- How the feature interacts with existing language features: generics, type inference, overloads, `const`, `unsafe`,
  global initialization, effect handlers, `??`, pipelines and multi-package builds.

Out of scope:

- Real foreign runtimes such as ArkTS or Python. The compiler only emits calls to `ForeignRuntime<T>`, so mock runtimes
  are enough to test it.
- The forced cast `(U)e` from Appendix A, which is not implemented.
- Performance, and the runtime optimizations from §5.

## 2. Approach

Each test is a self-contained `.cj` file with its own mock runtime `class RT <: ForeignRuntime<RT>`. Depending on the
test, the mock does one of the following:

- **Records calls.** It logs or counts each `memberAccess`, `functionCall`, `toExtern` and so on, so that a test can
  check which calls the desugaring produced, how many there were and in what order.
- **Models a small object system.** It stores maps, arrays or numbers in the payload, so that `fromExtern` can check
  the resulting values.
- **Throws.** It raises the `Extern*Exception` types, to test the exception contract.

The tests are run by `cangjie_test_framework`, using the `cjnative_test.cfg` configuration. There are three kinds of
test:

| Kind | Directives | Pass criterion |
|---|---|---|
| Positive run | `EXEC-0` compile, then `RUN-EXEC` | Compiles, and the program exits with code 0. `main` throws on any wrong value. |
| Positive with output check | `RUN-EXEC-PIPE ... \| compare` with `ASSERT: scan` | The output contains the expected call trace, for example to check evaluation order, or the expected warnings. |
| Negative | `EXEC-PIPE-1` / `RUN-EXEC-PIPE-1` compile with `ASSERT: scan-N` | Compilation fails, with exactly `N` occurrences of each expected diagnostic. `scan-not Assertion` / `Internal Compiler Error` rules out compiler crashes. |

Using exact `scan-N` counts in negative tests also checks that each error is reported only once.

## 3. Test areas

| # | Area | Architecture | What to verify | Positive | Negative |
|---|---|---|---|---|---|
| 1 | `std.core` API | §3.1 | `getPayload(Extern(v)) == v`, including generic payloads; each exception type and its message; minimal programs that use `Extern<T>` | ✓ | |
| 2 | Extending `Extern` | §3.2.1, §4.1.1 | `extend Extern<T>` is rejected, directly and through a type alias; aliases are otherwise usable | ✓ | ✓ |
| 3 | Member access and update | §3.2.1–2 | `e.f`, `e.f.g.h`, `e.f = v`; the field name passed to the runtime; type arguments on `e.f<A>` rejected | ✓ | ✓ |
| 4 | Index access and update | §3.2.1–2 | `e[i]`, `e[i][j]`, a tuple index, `e[i] = v`, mixed with member access; multiple indices rejected; out-of-range literal indices | ✓ | ✓ |
| 5 | Dynamic calls | §3.2.1–2, §4.1.3 | `e(...)`, `e.f(...)`, a trailing lambda, nested Externs, `x \|> e` as `e(x)`; named and `inout` arguments rejected | ✓ | ✓ |
| 6 | Operators and assignment | §3.2.3, §4.3.3 | binary operators as dynamic calls; `op=` on variables, fields, dynamic members and indices; the receiver and index evaluated once; multiple assignment; evaluation order; `++`, `--`, `&&=`, `\|\|=` rejected | ✓ | ✓ |
| 7 | Implicit conversion | §3.2.1, §4.1.2, §4.3.2 | every context in the table in §3.2.1; whole `if`/`match`/`try` blocks; unit values; `??` conversion only when `None`; no conversion into `?Extern`, `Array<Extern>` or function types; overload ambiguity | ✓ | ✓ |
| 8 | Generic inference | §4.1.2 (solver) | the runtime `R` inferred only from `Extern` arguments; mixed, nested and supertype parameter shapes; conversion direction; cases that need explicit type arguments | ✓ | ✓ |
| 9 | Runtime types | §3.1, §4.4 | generic runtime `T`; runtime functions inherited from a superclass or interface; overloads of runtime functions; abstract interface runtimes; `Extern<Nothing>` rejected | ✓ | ✓ |
| 10 | `const` code | §4.1.4 | `Extern` values allowed; conversions and dynamic operations rejected, including in desugared forms | ✓ | ✓ |
| 11 | Global init and `unsafe` | §4.3.1 | generated runtime calls checked for use before initialization and for an `unsafe` context, the same way as hand-written calls | ✓ | ✓ |

## 4. Design guidelines

- **Check the desugaring, not only that the code compiles.** Positive tests check the calls the runtime receives and
  the values that come back.
- **One feature per file.** The file name says what is tested, and negative files end in `Negative`. Each file starts
  with a short comment stating the rule it checks.
- **Cover the examples in the architecture.** Every example in §3.2 has a test, with the same expected result.
- **Test generic code twice.** Each operation is tested with a concrete runtime (`RT`) and with a generic runtime
  `T <: ForeignRuntime<T>`, in the `generics/` directory.
- **Add generated stress tests.** `*LLMGen.cj` files are large generated combinations of chained operations, used to
  catch desugaring corner cases.
- **Test across packages.** At least one test compiles a library and an application separately, so that conversions
  are kept in generic and `@Frozen` code imported from another package.

## 5. Running

```bash
source cangjie_main/software/cangjie/envsetup.sh
cd cangjie_main/cangjie_test_framework
python3 main.py --test_cfg=../cangjie_test/testsuites/LLT/configs/cjnative/cjnative_test.cfg \
    --test_list=../cangjie_test/testsuites/LLT/extern_testlist \
    ../cangjie_test/testsuites/LLT -j 16 -pFAIL
```

Exit criterion: every test in `extern_testlist` passes on Linux x86_64 (CJNative), and the rest of the LLT suite
shows no regressions.
