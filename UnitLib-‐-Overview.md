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
* Backwards compatibility: it should be easy to _remove_ UnitLib from a project

See also the [UnitLib - Design](UnitLib---Design) page, where these principles are the reasons behind them are explored more in-depth, along with some implementation and code style details.


### Performance

Benchmarking against [glm](https://github.com/g-truc/glm), the industry-standard for matrix operations, we find that we are competitive and even slightly faster in some cases for matrix multiplication, matrix inverse, and matrix determinant.

![](https://i.imgur.com/Y5rbg1C.png)


## Getting Started

To get started, simply include the UnitLib headers into your project.

The entrypoints into the library consist of three headers, like so:
* `UnitLib/Unit.h`
* `UnitLib/Vector.h`
* 'UnitLib/Matrix.h`

### Units

Units are defined like so:
```
// using string literal
using Meter = TypeAtomic<double, "meter">;
// using constexpr char literal
constexpr char OBJECTSPACE[] = "objectspace";
using Worldspace = TypeAtomic<double, OBJECTSPACE>;
```
`TypeAtomic` a helper that defines a unit with the given symbol and type with an exponent and ratio of one, i.e. the atomic form of the unit. By contrast, Kilometers use the same dimensional unit as Meters but with a different ratio, and Meter^2 is the atomic Meter raised to the second exponent.

You can define exponents and ratios like so:
```
// integral exponents
using Meter_2 = UnitExpI<Meter, 2>;
// also works
using Meter_2 = UnitExp<Meter, std::ratio<2>>;
using Meter_2 = UnitExp<Meter, std::ratio<2, 1>>;

// fractional exponents
using Meter_1_2 = UnitExp<Meter, std::ratio<1, 2>>;

// ratios
using Kilometer = UnitMultRatio<Meter, std::ratio<1000>>;
```
Or, you can also use the `MultiplyType` and `DivideType` helpers (which just use `decltype` under the hood) to define them with arithmetic:
```
using Meter_2 = MultiplyType<Meter, Meter>;
using Worldspace_per_Objectspace = DivideType<Worldspace, Objectspace>;
```

### Vectors

Vectors are defined as `Vector<N, Type>`. For 2, 3, or 4 dimensional vectors, the proxies `Vector2`, `Vector3`, and `Vector4` can also be used.

Any builtin or user-defined type can be used.
```
using Vec2f = Vector<2, float>;
// also works
using Vec2f = Vector2<float>;

// user-defined types
class AdditiveString;
using WordVec = Vector<10, AdditiveString>;
```
A variety of accessors are available:
```
Vector2<float> myVec{1.0, 1.0};
// operator[] - fastest
myVec[0] = 10;
// Get(size_t index) - safe access with out-of-range check
std::cout << myVec.Get(3);        // throws an error
// .x(), y(), .z(), .w() - named proxies
myVec.y() = 20;
```

### Matrix.h

Matrices are defined as `Matrix<Rows, Cols, Type>`. The shorthands `Matrix2<Type> = Matrix<2, 2, Type>`, and similar for `Matrix3` and `Matrix4`, are also available.

Any builtin or user-defined type can be used.
```
using Mat2f = Matrix<2, 2, float>;
// also works
using Mat2f = Matrix2<float>;

// Makes a 3x4 matrix
using RectMat = Matrix<3, 4, float>;

// user-defined types
class AdditiveString;
using WordMatrix = Matrix3<AdditiveString>;
```
One-dimensional variadic constructors and two-dimensional `std::initializer_list` constructors are available:
```
Matrix2<float> m1{1.0, 2.0, 3.0, 4.0};  // Becomes {1.0, 2.0}, {3.0, 4.0}
Matrix2<float> id{{1f, 0f}, {0f, 1f};
```
A variety of accessors are available:
```
Matrix2<float> m1{};
// almost exactly the same in speed and implementation
m1[0][0] = 2.0;
m1.At(0, 0) = 2.0;
// type-safe version with range checks
float v = m1.Get(2, 3); // throws an error
```

Matrices and vectors of compatible dimensions and types can be multiplied. Type promotion and resolution is done using `decltype` on underlying operations. For instance, since `int * float` gives a `float`, `Matrix4<int> * Vector4<float>` gives `Vector4<float>`.
```
Matrix<3, 4, float> m1{};
Matrix<4, 4, int> m2{};

auto m3 = m1 * m2;   // Matrix<4, 4, float>;

auto m4 = m2 * Vector4<double>{}; // Vector<4, double>;
```

