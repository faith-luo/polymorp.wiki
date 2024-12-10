# Overview

UnitLib is a **zero-overhead**, **compile-time metadata** system, for **arbitrary types** in **arbitrary rectangular shapes** with **arbitrary integral ratios**.
* **Zero-overhead**: No overhead in space or time.
  * **Space**: Easily testable with `sizeof(TypeAtomic<double, "meter">) == sizeof(double)`
  * **Time**: `Meter{1} + Meter{1}` should take the same amount of time as `double{1} + double{1}`. This is accomplished with generous use of `constexpr` and inlining.
* **Compile-time metadata**: A `Unit` is simply a way of annotating metadata at compile-time. Their functionality is essentially entirely stripped out by compile time; runtime operations should have zero awareness of if something is a unit or a plain type. `Units` only use underlying operations of types and do not define any additional functionality.
* **Arbitrary types**: Support all built-in types, and allow specification of user-defined types
* **Arbitrary rectangular shapes**: Support vectors and matrices in any dimension
* **Arbitrary integral ratios**: Understand Kilometers vs Meters and similar notions

It features:
* Header-only so no compilation needed
* No macros. (Not a single one.)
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

## Existing work

`UnitLib` combines unit annotation and vector/matrix operations into a unified system. (This is important so that, for instance, `NormSquared(Vector<Meter>)` can be interpreted as `Meter^2`.

There is a long history existing work in both of these domains. For units:
* [nholthaus/units](https://github.com/nholthaus/units)
* [bernedom/SI](https://github.com/bernedom/SI)

However, nearly all of these are written pre-C++20 and therefore lack much of the functionality that C++20 concepts can offer. Therefore, they tend to:
* Use extensive macros
* Only support predefined types like `double` and `int`
* Tend to assert the use of specific sets of operations such as `+`,`-`,`*`,`/`
* Only support predefined units, such as SI length, time, mass, etc

By contrast, UnitLib:
* Does not use a single macro
* Can be defined for any underlying type
* Can be used on units that define any underlying set of operations, such as only `+-` or only `*/`
* Can support any arbitrary combination of underlying units

Similarly, for matrices and vectors, there are existing libraries
* [glm](https://github.com/g-truc/glm)
* [Eigen](http://eigen.tuxfamily.org)

These existing libraries, also built pre-C++20, tend to:
* Also use extensive macros
* Only support dimensions of 2, 3 or 4 (for both Vectors and Matrices)
* Only support predefined types like `double` and `int`
* Require different definitions for every matrix dimension and type (`matrix_int2x2`, `matrix_float3x4`, etc)

By contrast, UnitLib:
* (Still) Does not use macros
* Supports arbitrary dimensions
* Supports arbitrary types, including user-defined types
* Has a single universal definition for Vector, and a single definition for Matrix

In short, `UnitLib` offers:
* Equivalent functionality to both existing Unit and matrix/vector libraries,
* and unifies them,
* without using macros,
* using a fraction of the amount of code in a way that is much more easily maintainable (and therefore modifiable per-usecase),
* while supporting a vastly more general set of features (arbitrary dimensions, types, and units)
* with essentially zero performance overhead against widely-used libraries.

UnitLib thusly demonstrates the power of C++20. This, however, is also its major drawback, as C++20 is not as widely supported in compilers. In addition, it is not nearly as battle-tested and optimized as widely-used libraries, many of which have stood the test of millions of users over decades of use, and have implemented every possible micro-optimization, such as SIMD, parallelization, and so on.

In general, you SHOULD use UnitLib if:
* Your project can support C++20
* You want to be able to define your own types
* Performance is important, but microsecond optimizations are not essential
* You're interested in modifying library internals in a way that's easily understandable and maintainable

You should NOT use UnitLib if:
* Your project needs to prioritize compatibility with older devices or compilers
* You don't mind using builtin types like `double`
* Performance is absolutely essential, and microsecond optimizations count
* You don't need to modify library internals (and are OK with indecipherable macros)

## Structure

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

## Design pillars

* No differentiation between user-defined types and builtin types
* Use underlying semantics for all operations
* Natural integration between units and plain types (i.e. dimensionless constants)
* No forced specialization of types
* Backwards compatibility: it should be easy to _remove_ UnitLib from a project

See also the [UnitLib - Design](UnitLib---Design) page, where these principles are the reasons behind them are explored more in-depth, along with some implementation and code style details.


## Performance

Benchmarking against [glm](https://github.com/g-truc/glm), the industry-standard for matrix operations, we find that we are competitive and even slightly faster in some cases for matrix multiplication, matrix inverse, and matrix determinant.

![](https://i.imgur.com/Y5rbg1C.png)


# Getting Started

To get started, simply include the UnitLib headers into your project.

The entrypoints into the library consist of three headers, like so:
* `UnitLib/Unit.h`
* `UnitLib/Vector.h`
* 'UnitLib/Matrix.h`

See the [UnitLib - Tutorial](UnitLib---Tutorial) page for more info.

# Future Work
* `UnitWithPrecision`- a type that tracks precision loss if units are converted between ratios (e.g. 1000x loss when converting from Meter to Kilometer)
* `MultiVector` - a type that allows for a vector with multiple underlying types but the same annotated Unit UID. This is useful for, for instance, defining clipped vectors where the x-axis and y-axis have different clip bounds.
* `SoftUnit` - for certain kinds of highly interactive code, it's often beneficial to prototyping to be able to quickly test different values. For instance, one might want to type `acc.x() += 0.1` without worrying too hard about the Units. A `SoftUnit` would allow for this kind of syntax and somewhat relax type strictness, while still maintaining safety in key situations like assignment and comparison.