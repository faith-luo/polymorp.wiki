# UnitLib

## Overview

UnitLib is a **zero-overhead**, **compile-time metadata** system, for **arbitrary types** in **arbitrary rectangular shapes** with **arbitrary integral ratios**.
* **Zero-overhead**: No overhead in space or time.
  * **Space**: Easily testable with `sizeof(TypeAtomic<double, "meter">) == sizeof(double)`
  * **Time**: `Meter{1} + Meter{1}` should take the same amount of time as `double{1} + double{1}`. This is accomplished with generous use of `constexpr` and inlining.
* **Compile-time metadata**:
* **Arbitrary types**: Support all built-in types, and allow specification of user-defined types
* **Arbitrary rectangular shapes**: Support vectors and matrices in any dimension
* **Arbitrary integral ratios**: Understand Kilometers vs Meters and similar notions

It features:
* Header-only so no compilation needed
* No differentiation between user-defined types and builtin types
* Use underlying semantics for all operations
* Natural integration between empty units and plain types
* No forced specialization of types
  * Don't superimpose division on types where it's not well-defined
* Type annotation of math operations on scalars and vectors/matrices
  * `sqrt(Meter) -> Meter^1/2`
  * `NormSquared(Vector2<Meter>) -> Meter^2`
  * `Det(Matrix<N, N, Meter>) -> Meter^N`
  * `Inv(Matrix<N, N, Meter>) -> Matrix<N, N, Meter^-1>`



### Structure

![](https://i.imgur.com/uYDf1yo.png)

UnitLib is comprised of the following:
* `TypeUtils.h` - Shared type utils
* `Unit.h`, and helpers `UnitIdentifier.h`, `UnitLeaf.h`, `StringLiteral.h`, and `Ratio.h`, `_Consts.h`
* `Vector.h` (useable without `Unit.h` or `Matrix.h`)
* `Matrix.h` (which includes `Vector.h` and is useable without `Unit.h`)

Importantly:
* `Unit.h` can be used without `Vector.h` and `Matrix.h`
* `Vector.h` can be used without `Unit.h` and `Matrix.h`
* `Matrix.h` can be used without `Unit.h` (but includes `Vector.h`, since matrix semantics are a little meaningless without vectors)
Simply delete the unneeded headers and the project will compile sensibly.

There is also a utility file `Print.h` which overrides `operator>>` for all builtin UnitLib types, and which includes the whole library. This is because we make prescriptive decisions on how to format the iostream data that other projects might not want to follow. Therefore, we assume that any project including `Print.h` is still in a debug/development state and has not yet reached production, and separability is not as much of a concern. Users are encouraged to override and implement their own print functions.

### Design pillars

* No differentiation between user-defined types and builtin types
* Use underlying semantics for all operations
* Natural integration between units and plain types (i.e. dimensionless constants)
* No forced specialization of types

See also the [Code Style guidelines](code-style-guidelines), where some implementation details are explored more in-depth.


### Performance

Benchmarking against [glm](https://github.com/g-truc/glm), the industry-standard for matrix operations, we find that we are competitive and even slightly faster in some cases for matrix multiplication, matrix inverse, and matrix determinant.

![](https://i.imgur.com/Y5rbg1C.png)


## Getting Started




## UnitLib API