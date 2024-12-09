1. Read "Getting Started"
2. To dive in quickly, just read ["TLDR Quickstart Guide"](#tldr-quickstart-guide)
3. To learn more about the details of the library, work through the remaining tutorials (from `Type Utils` onwards).

# Getting Started

To get started, simply include the UnitLib headers into your project.

The entrypoints into the library consist of three headers, like so:
* `UnitLib/Unit.h`
* `UnitLib/Vector.h`
* `UnitLib/Matrix.h`

`Unit.h` and `Vector.h` can be used on their own. They are totally separable from one another. `Matrix.h` is totally separable from `Unit.h`, but includes `Vector.h`. Feel free to delete unused headers.

`UnitLib/Print.h` is a useful utility file for printing structured information about Units, Vectors, and Matrices in a sensible way. It will include `Unit.h`, `Vector.h`, and `Matrix.h` under the hood, so it's best to be used during debugging only. An example output looks like this:
```
#include "UnitLib/Print.h"

// in main function:
using Worldspace = TypeAtomic<double, "worldspace">;
using Objectspace = TypeAtomic<double, "objectspace">;
using World_per_Object = DivideType<Worldspace, Objectspace>;
Worldspace ws{2.3};
World_per_Object wps{4.5};
std::cout << ws << std::endl;
std::cout << wps << std::endl;

// output:
// u{ double ( worldspace 1; ) X1;  2.3 }
// u{ double ( objectspace -1; worldspace 1; ) X1;  4.5 }

Vector3<double> dvec{1.0, 2.0, 3.0};
Vector3<World_per_Object> wvec{1.0, 2.0, 3.0};
std::cout << dvec << std::endl;
std::cout << wvec << std::endl;
// output:
// v{ double; [N=3]; (1 2 3) }
// v{ double ( objectspace -1; worldspace 1; ) X1; [N=3]; (1 2 3) }


Matrix2<double> dmat{{1.0, 2.0}, {3.0, 4.0}};
Matrix2<World_per_Object> wmat{{1.0, 2.0}, {3.0, 4.0}};
std::cout << dmat << std::endl;
std::cout << wmat << std::endl;
// output:
// m{{ double; [M=2, N=2];
//  1 2
//  3 4 }}
// m{{ double ( objectspace -1; worldspace 1; ) X1; [M=2, N=2];
//  1 2
//  3 4 }}

```

# TLDR Quickstart Guide

## Units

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

## Vectors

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

## Matrix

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

These are all the basics! More in-depth guides can be found below.

# Type Utilities

This section covers a handful of type utilities that are offered by UnitLib. Feel free to skip this section or return to it; it is placed here because some of these are useful or illustrative for explaining other sections.

The following arithmetic type utilities exist. They are part of the base functionality of the library and are accessible via any header.

* `CanMultiply<A, B>` / `MultiplyType<A, B>`
* `CanDivide<A, B>` / `DivideType<A, B>`
* `CanAdd<A, B>` / `AddType<A, B>`
* `CanSubtract<A, B>` / `SubtractType<A, B>`

As the names suggest, `CanMultiply<typename A, typename B>` checks whether `A` and `B` can be multiplied, and is paired with `MultiplyType<A, B>` which is the resultant type of the multiplication. `CanMultiply` uses `MultiplyType` under the hood, so it provides the guarantee that `MultiplyType<A, B>` can be used safely. This is what makes it somewhat more powerful and useful than simply directly checking for this with a concept.

For instance, suppose we want to implement some kind of componentwise matrix multiplication; a feature that is not offered by default.
```
template <typename A, typename B>
  requires requires (A a, B b) {
    {a * b}; // enforces that a + b results in a value but doesn't specify the type of the result
  }
auto DoThing(Matrix2<A>, Matrix2<B>) { ... };

template <typename A, typename B>
  requires CanMultiply<A, B>
auto DoThing(Matrix2<A>, Matrix2<B>) { ... }; // MultiplyType<A, B> can be used safely
```

The same is of course true for the other operations `Divide`, `Add`, and `Subtract`.

Out of these, `MultiplyType` and `DivideType` will probably be the most widely used. These are particularly useful when defining units using arithmetic, instead of having to do so directly.

```
using Meter = TypeAtomic<double, "meter">;
using Second = TypeAtomic<double, "second">;

// Direct definition
using Meter_per_Second = MakeUnitIdentifier<UnitBase<"meter", std::ratio<1>>, UnitBase<"second", std::ratio<-1>>>

// More intuitive
using Meter_per_Second = DivideType<Meter, Second>;

// Combining Multiply and Divide
static_assert(( CanDivide<Meter_per_Second, Second> ));
using Meter_per_Second_2 = DivideType<Meter_per_Second, Second>;
using Kilogram = TypeAtomic<double, "kg">;
using Newton = MultiplyType<Kilogram, Meter_per_Second_2>;
```

Note the use of `static_assert(( CanDivide<Meter_per_Second, Second> ))` - this is a good usecase for these arithmetic type helpers, as there are certain situations when dealing with complex types where the type wants to be known (as opposed to `auto`) but is not easily expressible. Pairing `CanDivide` with `DivideType` provides a good solution.

`AddType` and `SubtractType` are also helpful for inspecting the result of operations that might seem semantically ambiguous - for instance, if `Kilometer{1} + Meter{1}` renders `Kilometer{1.001}` or `Meter{1001}`. Another such example is for resolving the common type of `double` + `int`. (These are, of course, totally deterministic and unambiguous in practice, but the resolution heuristic may not be obvious at first glance.)

```
using Meter = TypeAtomic<double, "meter">;
using Kilometer = UnitMultRatio<Meter, std::ratio<1000>>;
static_assert(( std::is_same_v<AddType<Meter, Kilometer>, Kilometer> ));

using iMeter = TypeAtomic<int, "meter">;
static_assert(( std::is_same_v<AddType<Meter, iMeter>, Meter> ));
```

For Vectors and Matrices, these utilities may also be helpful as static assertions on dimension checks, especially when using `auto` or when working with user-defined types.

```
auto m1 = Get_3x4_Matrix();
auto m2 = Get_4x1_Matrix();
atatic_assert(( CanMultiply<decltype(m1), decltype(m2)> ));
auto m3 = m1 * m2;
atatic_assert(( std::is_same_v<decltype(m3), MultiplyType<decltype(m1), decltype(m2)>> ));

```

There's also `ExpType` and `InvertType` which give the types for integer exponents and reciprocals, respectively. These are particularly useful for getting the unit of a determinant (which is the underlying unit to the power of N), or the unit of the matrix inverse (which is the reciprocal of the underlying unit).
```
Matrix4<Meter> myMat = Matrix4<Meter>::Identity();
auto d = Det(myMat);
static_assert(( std::is_same_v<decltype(d), ExpType<4, Meter>> ));

auto d1 = Inv(mymat);
static_assert(( std::is_same_v<decltype(d1), InvertType<Meter>> ));
```

# Unit

## Defining Units

## Units with Ratios

## Units with Exponents

## Units with Rational Exponents

## Using User-Defined Types

## `UnitMath.h`

# Vector

## Defining Vectors

## Ve

# Matrix