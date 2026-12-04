# Testing plan: language-level dynamic interoperability via `Extern<T>` and `ForeignRuntime<T>`

This document describes the `Extern<T>` feature, the existing tests, and the features to test.

The feature was added in [cangjie_compiler PR #2317](https://gitcode.com/Cangjie/cangjie_compiler/pull/2317/),
[cangjie_runtime PR #1919](https://gitcode.com/Cangjie/cangjie_runtime/pull/1919) (the `std.core` declarations) and
[cangjie_test PR #2416](https://gitcode.com/Cangjie/cangjie_test/pull/2416) (the tests). The design is described in the
architecture document [`extern_architecture.md`](https://gitcode.com/Cangjie/proposal/blob/main/proposals/team_compiler/extern_feature/extern_architecture.md).
This plan only repeats what is needed to test the feature.

**Out of scope**

- The proposed forced cast `(U)e` in Appendix A of the architecture document. Use `T.fromExtern<U>(e)` to test
  conversion of a foreign value to a Cangjie value.
- Integration with real foreign runtimes such as ArkTS and Python. Exercise the language mechanism with Cangjie types
  that implement `ForeignRuntime<T>`.
- OHOS. On OHOS, `std.core` excludes `Extern<T>`, `ForeignRuntime<T>` and the exceptions in `cangjie_runtime/stdlib/libs/std/core/extern_runtime.cj`.

**Contents**

1. [The new feature](#1-the-new-feature)
2. [Existing extern tests](#2-existing-extern-tests)
3. [Features to test](#3-features-to-test)

---

## 1. The new feature

### 1.1 Motivation

The ArkTS interop API uses explicit member lookup and conversion. For example, for an ArkTS `add` function that does
not use `this`:

```cangjie
let calculator = callInfo[0].asObject()
let addF = calculator["add"].asFunction()
let args = [runtime.number(2).toJSValue(), runtime.number(3.5).toJSValue()]
let result = addF.call(args, thisArg: runtime.null().toJSValue()).asNumber().toFloat64()
```

With `Extern<T>`, a foreign value can be used with ordinary Cangjie syntax:

```cangjie
func testCJ<T>(vm: Extern<T>): Unit where T <: ForeignRuntime<T> {
    let calculator: Extern<T> = vm.calculator
    let result: Float64 = T.fromExtern<Float64>(calculator.add(2, 3.5))
    println("Result: ${result}")
}
```

### 1.2 New declarations in `std.core`

The new file `stdlib/libs/std/core/extern_runtime.cj` declares:

- `public struct Extern<T> where T <: ForeignRuntime<T>`: a foreign value with a runtime-defined opaque representation.
  - `public Extern(payload: Any)` creates a foreign value represented by `payload`.
  - `public static func getPayload(e: Extern<T>): Any` returns that representation, so
    `Extern<T>.getPayload(Extern<T>(v))` returns the original `Any` payload.
- `public interface ForeignRuntime<T> where T <: ForeignRuntime<T>`: implemented by each foreign runtime, with seven
  static functions:

  ```cangjie
  static func memberAccess(e: Extern<T>, field: String): Extern<T>          // e.f
  static func indexedAccess(e: Extern<T>, index: Any): Extern<T>            // e[i]
  static func memberUpdate(e: Extern<T>, field: String, value: Any): Unit   // e.f = v
  static func indexedUpdate(e: Extern<T>, index: Any, value: Any): Unit     // e[i] = v
  static func functionCall(e: Extern<T>, args: Array<Any>): Extern<T>       // e(a1, ..., an)
  static func fromExtern<R>(h: Extern<T>): R                                // explicit conversion to Cangjie
  static func toExtern<R>(v: R): Extern<T>                                  // implicit conversion to Extern<T>
  ```

- Six exceptions, all subclasses of `Exception` with constructors `init()` and `init(message: String)`. The
  `ForeignRuntime` API specifies the following exceptions for runtime implementations to throw. The dynamic
  `Extern<T>` lowering forwards the call to the runtime and propagates any exception it throws.

  | Exception | Meant for |
  | --- | --- |
  | `ExternMemberAccessException` | a missing member or a member that cannot be set |
  | `ExternFunctionAccessException` | call of a value that is not callable |
  | `ExternFunctionCallException` | call with wrong arguments |
  | `ExternIndexedAccessException` | wrong or out-of-bounds index, or an element that cannot be set |
  | `ExternConversionException` | failure of `fromExtern` or `toExtern` |
  | `ForeignRuntimeException` | exception thrown inside the foreign runtime |

### 1.3 What the compiler does

The compiler rewrites ("desugars") dynamic operations on `Extern<T>` and implicit conversions to `Extern<T>` into
calls to the corresponding static functions of `T`. The lowering uses ordinary Cangjie call.

| Source, with `e: Extern<T>` | Rewritten into |
| --- | --- |
| `let x: Extern<T> = 42` (value of another type where `Extern<T>` is expected) | `let x: Extern<T> = T.toExtern<Int64>(42)` |
| `e.f` | `T.memberAccess(e, "f")` |
| `e[i]` | `T.indexedAccess(e, i)` |
| `e(a, b)` | `T.functionCall(e, [a, b])` |
| `e.f(a, b)` | `T.functionCall(T.memberAccess(e, "f"), [a, b])` |
| `e.f = v` | `T.memberUpdate(e, "f", v)` |
| `e[i] = v` | `T.indexedUpdate(e, i, v)` |
| `e.f += v` | `let t = e; T.memberUpdate(t, "f", T.functionCall(T.memberAccess(T.memberAccess(t, "f"), "+"), [v]))` |
| `e[i] += v` | `let t = e; let j = i; T.indexedUpdate(t, j, T.functionCall(T.memberAccess(T.indexedAccess(t, j), "+"), [v]))` |
| `x += v`, with `x: Extern<T>` a variable or a field | `x = T.functionCall(T.memberAccess(x, "+"), [v])`, `x` evaluated once |
| `e + v`, `-e`, `e < v`, `e == v` | dynamic calls of the operator members `"+"`, `"-"`, `"<"`, `"=="` |
| `v \|> e` | evaluate `v` first, then `e`, then call `T.functionCall(e, [v])` |
| `T.fromExtern<Int64>(e)` | unchanged: an ordinary static call |

The most important typing rules:

- **Implicit conversion** to `Extern<T>` happens only where `Extern<T>` itself is expected, in these contexts:
  variable initializer, assignment, call argument, `return`, last expression of a function or lambda body, default
  parameter value, array and tuple literal element, right operand of `??`, and `resume with` in an effect handler.
  An `if`, `match` or `try` expression whose value is expected as `Extern<T>` must type-check on its own and is
  converted as a whole. See [section 3.3](#33-implicit-conversion-to-externt) for examples.
- **No conversion** where only a type containing `Extern<T>` is expected (`?Extern<T>`, `Array<Extern<T>>`,
  `() -> Extern<T>`). Array and tuple literals can supply `Extern<T>` as the expected type of each element, and a
  lambda can supply it as the expected return type. For example, `let a: Array<Extern<T>> = [1, 2]` converts each
  element. `let a: Array<Extern<T>> = ints` with `ints: Array<Int64>` is a type error.
- **Conversion back is explicit**. Use `T.fromExtern<Int64>(e.f)`. `let i: Int64 = e.f` is a type error.
- **Arguments, indices and update values of dynamic operations are not converted**: they are passed as `Any`.
- **Overload ranking does not prefer an exact argument over an implicit `toExtern` conversion**. With `k(p: Int64)`
  and `k(p: Extern<T>)`, `k(1)` is ambiguous.
- **Dynamic operations have type `Extern<T>`**, updates have type `Unit`. So `if (e < 1)` is a type error: the
  condition has type `Extern<T>`, not `Bool`.
- **Rejected forms**: `extend Extern<T>` (also through a type alias), `e.f<A>` (type arguments on a dynamic member),
  `e[i, j]` (multi-index subscripts), named and `inout` arguments in dynamic calls, `e++`/`e.f--` (integers only),
  `&&=`/`||=` on `Extern<T>` (`Bool` only), dynamic operations and implicit conversions in `const` code, and dynamic
  operations and implicit conversions targeting `Extern<Nothing>`.

---

## 2. Existing extern tests

The upstream tests are in `cangjie_test/testsuites/LLT/Runtime/CJNative/extern`. The test list
`cangjie_test/testsuites/LLT/extern_testlist` selects that directory.

Most tests are standalone `.cj` files. Use the `EXEC`, `RUN-EXEC` and `ASSERT` directives to determine each case's
expected result and dependencies. Negative cases require a failed compilation and check the diagnostics.
`assignmentBaseWarnings.cj` requires successful compilation with the specified warnings.
`toExtern/coalescingPackages` builds a separate package, and the effect-handler cases require the experimental
effect-handler flags and `stdx`.

From the directory containing the `cangjie_test` and `cangjie_test_framework` checkouts, source the `envsetup.sh` of
the Cangjie SDK and run the selected suite.

```bash
python3 cangjie_test_framework/main.py \
    --test_cfg=cangjie_test/testsuites/LLT/configs/cjnative/cjnative_test.cfg \
    --test_list=cangjie_test/testsuites/LLT/extern_testlist \
    -pFAIL -j20 cangjie_test/testsuites/LLT/
```

The expected result is as follows:

```text
TestSuiteTask: cangjie_cjnative_test, Total: 121, PASS: 121, FAIL: 0,
```

Each test can also be compiled on its own with `cjc` and, if compilation succeeds, run like any other program.

---

## 3. Features to test

In the examples below, `RT` is a class implementing `ForeignRuntime<RT>`, `e`, `e1`, `e2` have type `Extern<RT>`, and
`x` has type `Int64`.

### 3.1 `Extern<T>` and the exceptions

- `Extern<T>`, `ForeignRuntime<T>` and the six exceptions are part of `std.core`, available without `import`.
- `Extern<RT>(v)` wraps any value `v`, and `Extern<RT>.getPayload(Extern<RT>(v))` returns `v` (the same reference
  for class instances). `getPayload` is an ordinary static call, not a dynamic operation.
- `Extern<T>` is a struct. A copy carries the same `Any` payload and preserves the identity of a class instance.
- The payload field is private: `e.payload` is a dynamic member access like any other `e.f`.
- In `Extern<T>`, `T` must satisfy the bound `T <: ForeignRuntime<T>`. `Extern<Int64>` and `Extern<A>` for a class
  `A` without that conformance produce type errors.
- Each exception can be created with or without a message, and its `toString()` starts with its class name, e.g.
  `ExternConversionException: boom`.
- Exceptions thrown by the runtime functions propagate out of the operation that called them unchanged.

### 3.2 Runtime implementations

A runtime is any type implementing `ForeignRuntime<T>`. The dynamic operations and conversions must call its
implementations of the seven functions in all these cases:

- the runtime is a class (including `open`, `abstract` and `sealed abstract` classes), a struct, or an interface
  that provides implementations of the required static functions;
- the functions are inherited from a superclass, or from default implementations of an interface that extends
  `ForeignRuntime<T>`;
- the runtime also declares other overloads of the same functions (`memberAccess`, `toExtern`, ...): the overloads are
  never called by the desugaring;
- the runtime is declared in another package;
- the runtime is a generic type parameter `T <: ForeignRuntime<T>`, in generic functions and in generic classes with
  fields of type `Extern<T>`.

Rejected:

- A dynamic operation or conversion that needs an unimplemented static function of an interface runtime reports
  "static invocation contains unimplemented static function '...'".
- `Extern<Nothing>` is allowed in type positions and in code that passes through a value of that type. Constructing it,
  implicitly converting to it, calling `Extern<Nothing>.getPayload(e)`, or using it as a dynamic receiver reports
  "can not instantiate 'Generics-T' by 'Nothing' for it has unimplemented static member".

### 3.3 Implicit conversion to `Extern<T>`

A well-typed expression `v` of type `U` used in a conversion context becomes `T.toExtern<U>(v)` when a conversion is
needed. The compiler types `v` independently of `Extern<T>`. Literals, variables, `()`, typed lambdas, class and struct
instances, and `Option` values can all be converted. For example, `{ n: Int64 => n }` and `Option<Int64>.None` can be
converted, while `{ n => n }` and bare `None` need type information that `Extern<T>` does not supply.

| Context | Example |
| --- | --- |
| Variable initializer, also with a pattern | `let a: Extern<RT> = 1`, `let _: Extern<RT> = 1` |
| Assignment to a variable, a field or an element | `a = "s"`, `obj.f = 1`, `arr[0] = 1` |
| Call argument: functions, methods, constructors, operator overloads, named, default and variadic parameters | `f(x + 1)` with `func f(p: Extern<RT>)` |
| `return` | `return 1` in `func g(): Extern<RT>` |
| Last expression of a function, method, lambda or property getter | `func g(): Extern<RT> { x }`, `{ => x }` |
| Empty body, or body ending with a declaration (value `()`) | `func g(): Extern<RT> {}` |
| Default parameter value | `func g(p!: Extern<RT> = 1) {}` |
| Array and tuple literal elements, also nested | `let b: Array<Extern<RT>> = [x, "s"]`, `let n: Array<Array<Extern<RT>>> = [[1], ["s"]]` |
| Right operand of `??`, converted only when the left operand is `None` | `o ?? 1` with `o: ?Extern<RT>` |
| `if`, `match`, `try`, and expressions such as `unsafe` and `synchronized` blocks, converted as a whole after evaluation | `let d: Extern<RT> = if (x > 0) { 1 } else { 2 }` |
| `resume with v` in an effect handler for a command with result type `Extern<T>` (requires experimental effect-handler support) | `resume with 1` |

A value already of type `Extern<T>`, and a value of type `Nothing` (`throw`, `return`), are not converted. A value of
another runtime, of type `Extern<RT2>`, is converted with `RT.toExtern<Extern<RT2>>`.

Each inserted conversion runs once per evaluation of the corresponding expression. A conversion in an untaken branch
or an unused `??` fallback is skipped.

Rejected (type errors):

- where only a type containing `Extern<T>` is expected: `let o: ?Extern<RT> = 1`, `p(1)` with `func p(q: ?Extern<RT>)`,
  `let a: Array<Extern<RT>> = ints` with `ints: Array<Int64>`, `let f: () -> Extern<RT> = g` with `g: () -> Int64`;
- implicit conversion of an `Extern<T>` to its foreign payload type, as in `let i: Int64 = e`;
- control flow that fails ordinary type checking, as in `if (x > 0) { 1 } else { "s" }`, even when the result is
  expected to be `Extern<RT>`;
- `case 5` in a `match` on `e`;
- ordinary type errors next to a conversion are still reported, e.g. `f(1, 2)` with `func f(p: Extern<RT>, s: String)`.

`Some<Extern<RT>>(1)` supplies an `Extern<RT>` parameter and converts `1`. An existing `Extern<RT>` value can be
boxed into `?Extern<RT>` by the usual `Option` rules. A trailing `Array<Extern<RT>>` parameter can also use variadic
packing: an existing array can be converted as a single `Extern<RT>` argument and packed into a singleton array.

### 3.4 Overload resolution

The compiler checks whether each candidate accepts the arguments, including any permitted conversions. It ranks
applicable candidates by the usual most-specific rule, with no preference based on whether a conversion was needed.

- with `func k(p: Int64)` and `func k(p: Extern<RT>)`, `k(1)` is ambiguous, and `k(e)` calls the second;
- with `func m(p: Any)` and `func m(p: Extern<RT>)`, `m(1)` calls the second, more specific, and converts `1`;
- the same holds for methods, constructors, and functions with several parameters where only some arguments are
  converted.

### 3.5 Dynamic operations

| Operation | Expected behaviour |
| --- | --- |
| Member access `e.f`, `e.f.g.h` | One `memberAccess` per member, with the member name as written |
| Index access `e[i]`, `e[0]["k"]`, `e[(0, "k")]` | One `indexedAccess` per subscript; the index has any type and is passed as is |
| Call `e(a, b)`, `e.f(a, b)`, `e.f(1)(2)`, `e.f { => 1 }` | `functionCall` with the arguments in an `Array<Any>`, in source order, not converted; a trailing lambda is an argument |
| Updates `e.f = v`, `e[i] = v`, `e.f.g[0] = v` | `memberUpdate` or `indexedUpdate`; `v` is passed as is; the expression has type `Unit` |
| Operators `e + 1`, `-e`, `!e`, `e < 1`, `e == e2`, `e ** 2`, `e << 1`, ... | Dynamic call of the operator member, e.g. `functionCall(memberAccess(e, "+"), [1])`. Unary calls receive an empty argument array. The result has type `Extern<T>`. |
| Pipeline `v \|> e`, `v \|> e.f` | Evaluate `v`, then resolve `e` or `e.f` and call it with `v`. |
| Multiple assignment `(e.x, e[0], y) = (1, "a", 2)` | One update per dynamic element |
| Lambda arguments `e.f({ e2: Extern<RT> => e2.g })` | The operations in the lambda body run only when the lambda is called |
| Nested values: `Extern<A>` stored in an `Extern<B>` payload | Operations on the outer value call `B`. After explicitly extracting the inner `Extern<A>`, operations on it call `A`. |

Exercise dynamic operations in generic functions, methods, properties, constructors, `spawn` and `synchronized`
blocks, `finally` blocks, and default parameter values. For string interpolation, use a suitable Cangjie value, as in
`"${RT.fromExtern<String>(e.f)}"`.

Rejected:

- `e.f<Int64>`, `e.f<Int64>(1)`, `e.f<Int64> = v`: "type arguments are not allowed on a dynamic member access of
  'Extern'";
- `e[0, 1]`, also in updates and compound assignments: "a dynamic subscript of 'Extern' takes a single index";
- named arguments `e.f(p: 1)` ("named argument cannot be used in variable function call") and `inout` arguments
  `e.f(inout x)` ("'inout' can only be used in a 'CFunc' calling");
- `if (e < 1)`, `while (e)`: the condition has type `Extern<T>`, not `Bool`;
- `e && x`, `e || x`: "invalid binary operator" for `&&` or `||`;
- direct interpolation `"${e.f}"`, since `Extern<T>` does not implement `ToString`;
- an unsuffixed integer literal index out of the default `Int64` range, e.g. `e[0x8000000000000000]`.
  `e[0x8000000000000000u64]` passes a `UInt64` index.

### 3.6 Compound assignment

For each operator `+=`, `-=`, `*=`, `/=`, `%=`, `**=`, `<<=`, `>>=`, `&=`, `|=`, `^=`:

- `e.f op= v` reads `e.f`, calls its operator member `op` with `v`, and writes the result back with `memberUpdate`;
  `e` is evaluated once.
- `e[i] op= v` does the same with `indexedAccess` and `indexedUpdate`; `e` and `i` are evaluated once.
- `a op= v`, with `a: Extern<T>` a `var` variable, a field or a static field, assigns to `a` the result of the dynamic
  call `a.op(v)`. The receiver of a field (`getObj().a op= v`) is evaluated once. This read/call/write also applies
  to an ordinary subscript that reads and writes an `Extern<T>` element, such as `arrayOfExterns[i] += v`.
- In these dynamic compound assignments the result has type `Unit`, and the runtime receives `v` as `Any`.
- In `c[i] op= v`, `c[i]++` and `c[i]--` with ordinary overloaded subscripts, evaluate `i` once before converting the
  whole value separately for each getter or setter that needs an `Extern<T>` index. This also holds for control-flow
  expressions, pipelines, interpolated strings and scalar literals used as `i`.

Rejected:

- `e &&= v`, `e.f ||= v`, `e[i] &&= v`: "type incompatible in this compound assignment expression";
- `e++`, `e.f--`, `e[0]++`: "expected 'integer type', found 'Struct-Extern<...>'".

### 3.7 Evaluation order

Check the order of operand evaluation and runtime calls with a trace:

- `f1()[f2()] = f3()` evaluates `f1()`, `f2()`, `f3()`, then calls `indexedUpdate`;
- `f1().m(f2(), f3())` evaluates `f1()`, the member `m`, then `f2()` and `f3()`, then calls `functionCall`;
- `f1().m += f2()` evaluates `f1()`, reads `m` and its operator `+`, evaluates `f2()`, calls the operator, then calls
  `memberUpdate`;
- `f1() |> f2().m` evaluates `f1()`, `f2()`, the member `m`, then calls `functionCall`;
- `(f1().a, f2()[i()]) = (v1(), v2())` evaluates both right-hand values first, then each target and update in order;
- when a runtime function throws, subsequent operands and runtime calls in the expression are skipped. Ordinary
  exception handling such as `finally` still applies.

### 3.8 Generics and type argument inference

- `func f<T>(x: T, p: Extern<RT>)` called as `f(1, 2)` infers `T = Int64` and converts `2`.
- For `func g<R>(p: Extern<R>) where R <: ForeignRuntime<R>`, `g(e)` infers `R = RT`, while `g(1)` leaves `R`
  unconstrained. Another parameter can supply that constraint. For example, with
  `func g<R>(runtime: R, p: Extern<R>) where R <: ForeignRuntime<R>`, `g(RT(), 1)` infers `R = RT` and converts `1`.
- Inference can coexist with conversions at checked tuple literal elements and lambda results, including a tuple
  literal that is then boxed in `Option`. The restrictions on existing values and on `?Extern<RT>` in section 3.3
  still apply.
- A conversion within an invariant generic type argument involving an unsolved type variable can require explicit
  type arguments. With
  `func firstOfPairs<T>(p: Array<(T, Extern<RT>)>): T`, `firstOfPairs([("a", 1)])` is an error
  ("unable to infer generic argument"), and `firstOfPairs<String>([("a", 1)])` is accepted. When the parameter type
  is already concrete, as in `func f<T>(x: T, p: Array<Extern<RT>>)`, `f(0, [1, 2])` can infer `T` and convert the
  literal elements.
- A parameter of type `Extern<RT>` accepts a value of type `Extern<RT2>`, which is converted, without affecting the
  inferred type arguments.
- Lambdas passed for parameters of function type with `Extern<T>` parameters must have annotated parameters of type
  `Extern<T>`, or no annotation.

### 3.9 Restrictions

- **`extend`**: `extend Extern<RT> {}`, `extend<T> Extern<T> where T <: ForeignRuntime<T> {}`, and the same through a
  type alias, report "extending type 'Struct-Extern<...>' is not allowed". Type aliases of `Extern` are allowed.
- **`const` code**. A `const` function can accept, bind and return `Extern<T>` values. An implicit conversion reports
  "implicit conversion to 'Extern' is not allowed in 'const' code", and a dynamic operation reports "dynamic operation
  on 'Extern' is not allowed in 'const' code". The `Extern<T>` constructor and `getPayload` are subject to the
  ordinary `const` rules and cannot be called inside `const` code. At a non-`const` call site, a `const` function can
  be called with a converted argument.
- **`unsafe` runtime functions**. Conversions and dynamic operations that call an `unsafe` runtime function require
  an `unsafe` context. Otherwise they report "unsafe function or native function should be invoked in unsafe context".
- **Initialization order**: the implicit runtime calls may read global and static variables initialized before them;
  reading one initialized later reports "global/static variable '...' is used before initialization", once.

### 3.10 Diagnostics

The feature adds four error messages:

| Message | Example |
| --- | --- |
| `dynamic operation on 'Extern' is not allowed in 'const' code` | `e.f` in a `const` function |
| `implicit conversion to 'Extern' is not allowed in 'const' code` | `let a: Extern<RT> = 1` in a `const` function |
| `type arguments are not allowed on a dynamic member access of 'Extern'` | `e.f<Int64>(1)` |
| `a dynamic subscript of 'Extern' takes a single index` | `e[0, 1]` |

The other errors reuse existing messages, listed in the sections above. For each negative test, verify that the
expected diagnostic points to the relevant source and that compilation fails without crashing. Check diagnostic counts
where a case targets duplicate reporting, for example in `globalInitializationReportedOnceNegative.cj` and
`assignmentBaseWarnings.cj`.

