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

## Anatomy of a Unit

A unit is a vector of `UnitLeaf`s, invariant under sorting and merging, paired with a ratio and an underlying type.

A UnitLeaf is a tuple of symbol and exponent, and comprises a basic indivisible physical quantity in the scientific sense. Meters, seconds, kilograms, would all represent UnitLeafs. A unit like `m/s^2` simply comprises of two UnitLeafs - `(Meter, 1), (Second, -2)`.

If a UnitLeaf vector is already in its sorted and merged form, namely – it is lexographically sorted; there are no duplicate symbols; there are no zero exponents – then it is a `UnitIdentifier`.

Thus, a Unit is uniquely defined by its `UnitIdentifier` (or `UID`) and its ratio. For instance, Kilograms and grams have the same `UID`, as do `km/s^2` and `m/s^2`, or `m^2` and `km^2`. They merely differ in ratios.

Units may only be added, subtracted, assigned, or compared if their UIDs match (though that is a necessary but not sufficient condition, as we must also check if the operation is supported by the underlying type). UIDs impose no restrictions on multiplication or division, although they will generate new UIDs via the operation.

Generally, users do not have to worry about forming valid UIDs. This is handled by library internals. Any units that are defined by users will get turned into their unique forms at templating time, so `Meter, Second` and `Second, Meter` will end up representing the same UID.

A Unit with an empty UID represents a dimensionless scalar quantity, such as the number 2 or the gravitational constant `g`. They are reffered to as **Empty Units** (`EmptyUnit` in code), and should be treated essentially identically to plain types like **double** and **int**.

It is, technically, a potential design choice to coerce Empty Units into plain types. It would not be difficult, for instance, to render a `double` from `Meter / Meter` instead of `Meter<double>`. However, we have made the choice not to do this because Empty Units also hold ratio information. For instance, `Kilometer / Meter` renders an Empty Unit with a ratio of 1000, a "Kilo". This may have no meaningful physical representation, but if one were to, for instance, divide a Kilometer by a meter, and then multiply by a meter, one would probably hope to be returned a Kilometer by the end of that calculation instead of a meter. Therefore, we aim to retain ratio information, and do not coerce Empty Units into plain types (although they are fully interoperable).

## Defining Units

The most straightforward way to define a Unit is with the helper `TypeAtomic<typename Type, StringLiteral Symbol>`.
```
using Meter = TypeAtomic<double, "meter">;
using iMeter = TypeAtomic<int, "meter">;
```
This will generate a unit with a single UnitLeaf of exponent one with the given type and symbol.

`StringLiteral` is a trick to allow for compile-time strings; what's important in the context of using the library is that they can only be used with double quotes (as in the above examples) or with `constexpr char[]`, as below. They cannot be used with `const char*` or `std::string`, even as `constexpr`.
```
constexpr char OBJECTSPACE[] = "objectspace";

using Objectspace = TypeAtomic<double, OBJECTSPACE>;

constexpr char * WORLDSPACE = "worldspace";
using Objectspace = TypeAtomic<double, WORLDSPACE>;  // causes compilation error
```

There are also the shorthand `dAtomic`, `fAtomic`, and `iAtomic` for doubles, floats, and ints respectively.
```
using Meter = dAtomic<"meter">;
using iMeter = iAtomic<"meter">;
```

To build complex units, the most straightforward way is to use arithmetic helpers like `MultiplyType` and `DivideType`. However, you can also use the `Unit` template directly with the `MakeUnitIdentifer` helper. `UnitBase` is a proxy for `UnitLeaf`. (These examples are also shown in the above section.)
```
using Meter = TypeAtomic<double, "meter">;
using Second = TypeAtomic<double, "second">;

// Direct definition
using Meter_per_Second = Unit<double, MakeUnitIdentifier<UnitBase<"meter", std::ratio<1>>, UnitBase<"second", std::ratio<-1>>>, std::ratio<1>>; 
// Omit Ratio = std::ratio<1>, which is defaulted
using Meter_per_Second = Unit<double, MakeUnitIdentifier<UnitBase<"meter", std::ratio<1>>, UnitBase<"second", std::ratio<-1>>>>; 

// More intuitive
using Meter_per_Second = DivideType<Meter, Second>;
```

The underlying value of a unit is accessed with `GetValue()`.

```
assert(( Meter{1.5}.GetValue() == 1.5 ));
```

Units have built-in type traits for inspecting their underlying `Type`, `UID` and `Ratio`:
```
using Meter = TypeAtomic<double, "meter">;
using Meter_Type = typename Meter::type;
using Meter_UID = typename Meter::uid;
using Meter_Ratio = typename Meter::ratio;
```
## Literal Operators

Starting in C++11, it is possible to define literal operators (similar to how `2.0f` specifies a `float`, as opposed to a `double` as `2.0`).

These are useful when used in conjunction with units. It's recommended to define them for often-used units, like so:
```
Meter operator"" _m(long double val)
{
    return Meter{val};
}

Meter x = 1_m;
```

## Unit Constructors

As per usual, unit constructors are defined using underlying constructors. Therefore, a Unit is constructible by:
* Any type its underlying type is also constructible by,
* Or another Unit with the same UID and a type that the underlying type is constructible by (mostly for conversion, especially with ratios)

```
using Meter = TypeAtomic<double, "meter">;
using iMeter = TypeAtomic<int, "meter">;

Meter x1{(double)2.0}; // ok
Meter x2{(int)2};      // ok, since double{int} is ok using uniform initialization syntax
Meter x3{Meter{2.0}}   // ok
Meter x4{iMeter{2}}    // ok, since double{int} is ok
```

## Using User-Defined Types
Units only ever use underlying semantics. This is why we call `UnitLib` a "compile-time metadata system". Therefore, any type can be used as a unit, even regardless of the operations it supports (thanks to C++ concepts). Only the subset of the Unit operations that the underlying type supports are exposed by the resulting type. (The Unit operations are primarily arithmetic operations like `+`, `-`, `*`, `/`; subscript and binary operations are not a concern.)

So, for a degenerate type that only supports addition and not assignment or any other arithmetic operation, a Unit can still be defined. Assignment, subtraction, multiplication, etc. simply will not be exposed.

```
// class DegenerateAdder - overloads operator+ and nothing else

using WeirdMeter = TypeAtomic<DegenerateAdder, "meter">; //totally fine
std::cout << WeirdMeter{1} + WeirdMeter{2}; // OK
auto x = WeirdMeter{1} - WeirdMeter{2}; // compilation error, - is not defined
```
UnitLib still treats these as "meters". It is uninterested in the semantics of what happens in the underlying type. All it cares about is: Units (or UIDs, specifically) stay the same when added or subtracted, and change when multiplied or divided.

One real use-case for it is the `ClippedDouble` type, which represents a "wraparound" double that is clipped to a particular lower bound and upper bound, and which starts from the lower bound when the upper bound is exceeded. For instance, `ClippedDouble` with a lower bound of 0 and an upper bound of 90 should turn into 1 if 91 is assigned to it. This is especially in games that have world-wrapping.

A `ClippedDouble` should be addable and subtractable, but multiplication and division are not really well-defined. They are well-defined on the underlying type - i.e. a `ClippedDouble` and `double` should be multipliable, but there is not really meaningful semantics to multiplying `ClippedDouble` by `ClippedDouble`. However, it also very much can represent a physical quantity with a particular unit. Clipped screen space, for instance, is certainly not object space.

In this use-case, the pattern is as follows:
* Define a unit with `double` as the underlying type and a particular UID. For example, `Meter = TypeAtomic<double, "meter">`.
* Define a unit with `ClippedDouble` as the underlying type and the same UID. For example, `ClippedMeter = TypeAtomic<ClippedDouble, "meter">`.
* Define `ClippedDouble::operator=(double)`. No other overloads are necessary (even addition and subtraction)
* Do arithmetic, conversions with other units, and multiplication/division on the `double` Meter.
* Assign from `Meter` to `ClippedMeter` to obtain clipped quantities.

In this case, even though `ClippedDouble` would appear to be a degenerate type with a single operation, `UnitLib` still helps to catch compilation errors from unit mismatch by, for instance ensuring that the assignment happens only from `Meter` doubles and not `Second` doubles.

Therefore, it is essential that `UnitLib` supports unit annotation on _any_ type, whether it is builtin or user-defined, and regardless of the operations it supports. We do not want to coerce or require a full set of arithmetic operations on an annotated type.

For implementation of the `ClippedDouble` class, see the Appendix.

A code sample illustrating its use-case is given below:
```
using Worldspace = TypeAtomic<double, "worldspace">;
using Objectspace = TypeAtomic<double, "objectspace">;

using ClippedWorld = TypeAtomic<ClippedDouble, "worldspace">;
using World_per_Object = DivideType<Worldspace, Objectspace>;

World_per_Object projection{1};

Objectspace point{1.5};
// compilation error
ClippedWorld ws = point;
// OK
ClippedWorld ws = projection * point;
```

## Units with Ratios

A Unit can be used with a Ratio if it is **ratio compatible**.

A Unit is **ratio-compatible** if it is "mostly closed" under multiplication and division with `intmax_t` (the underlying type of ratio numerators and denominators in `std::ratio`).

In this case "mostly closed" means "the resultant type of the operation is convertible or constructible to the original type". It's fine, for instance, if some `IntegerLike / intmax_t` results in a `double`, as long as `IntegerLike` can be constructed or converted from `double`.

The result of this is that a **ratio-compatible** unit follows the expected semantic for ratios - we should be allowed to assign from units with same UIDs but different ratios (provided underlying assignment is defined), and the expected behavior is that we resolve the ratio and recompute the underlying value. So, assigning a `Kilometer` to `Meter` results in a `Meter` with 1000 times the quantity. "Ratio-compatible" is a definition that ensures this process is well-defined.

Ratio compatibility can be checked using `IsRatioCompatible`:

```
static_assert(( IsRatioCompatible<double> ));
static_assert(( !IsRatioCompatible<ClippedDouble> ));
```

The easiest way to define a ratio on a unit is to define an atomic unit first, then use the helper `UnitMultRatio`.

```
using Meter = dAtomic<"meter">;
using Kilometer = UnitMultRatio<Meter, std::ratio<1000>>;
```

The accessor `GetRealValue()` allows you to get the value of the unit in the underlying type after the ratio has been resolved. So, `Kilometer{1}.GetRealValue()` would be a `double` with value `1000`. Using `GetValue()` on units with ratios gives the value pre-ratio-multiplication.
```
assert(( Kilometer{1.001}.GetRealValue() == 1001 ));
assert(( Kilometer{1.001}.GetValue() == 1.001 ));
```

A simple example of a nontrivial and useful ratio-compatible type that is different from builtin types is `PrimeField<size_t P>`, which defines the set `Z_p` for prime P, the set of positive integers modulo prime P. In a prime field, multiplication and division by arbitrary integers is well-defined, along with addition and multiplication. 

For the implementation of `PrimeField`, see the appendix. Sample code for defining ratios on `PrimeField` is given below:

```
using Z7 = PrimeField<7>;
static_assert(( IsRatioCompatible<Z7> ));

using Z7Unit = TypeAtomic<Z7, "z7">;
using Z7Unit_Double = UnitMultRatio<Z7Unit, std::ratio<2>>;
using Z7Unit_Half = UnitMultRatio<Z7Unit, std::ratio<1, 2>>;
```

## Units with Exponents

It is, obviously, possible to define exponentiated units such as `meter^2` directly by using helpers such as `MultiplyType` or by directly defining the exponents in the Unit Leafs. However, UnitLib offers other helpers for such calculations.

Units can be taken to any rational exponent `n/d`. When a unit is exponentiated, all of its unit leaves are exponentiated.

The ratio of the resultant exponentiated unit is the original ratio exponentiated by `n/d`. So, if `km` has ratio `std::<1'000>`, then `km^2` has ratio `std::<1'000'000>`.

Trying to exponentiate a unit that does not have a rational root will result in a compile-time error. It is not possible, for instance, to define `km^1/2`, because the resulting ratio `1000^1/2` is irrational. However, `meter^1/2` is totally fine. If the siutation truly calls for operating on such units, such as taking the square root of a `km` measurement, the unit should converted to the non-ratio version (i.e. the ratio = 1/1 version) via `GetRealValue()` first.

To check whether or not it is possible to raise a unit to a particular exponent, you can use `UnitExpableRatio<Unit, Ratio>`.

To raise a unit to an exponent, use `UnitExp<Unit, Ratio>`, or the shorthand `UnitExpI<Unit, intmax_t>` for integer exponents only.
```
using Meter = TypeAtomic<double, "meter">;
using Kilometer = UnitMultRatio<Meter, std::ratio<1000>>;

static_assert(UnitExpableRatio<Kilometer, std::ratio<2>>);
// ok
using Kilometer_2 = UnitExp<Kilometer, std::ratio<2>>; 
using Kilometer_2 = UnitExpI<Kilometer, 2>; // also works

static_assert(!UnitExpableRatio<Kilometer, std::ratio<1, 2>);
static_assert(UnitExpableRatio<Meter, std::ratio<1, 2>);

// compilation error
using Kilometer_1_2 = UnitExp<Kilometer, std::ratio<1, 2>>; 
// ok
using Meter_1_2 = UnitExp<Kilometer, std::ratio<1, 2>>; 
```

Note that `UnitExp/I` only checks if this resulting exponent is semantically valid, not if there is actually a way to generate this unit through arithmetic. For instance, on a type that only supports addition and not multiplication (such as the `ClippedMeter` type from previous examples), there might not be any way to actually generate a type of `ClippedMeter^2` from `ClippedMeter * ClippedMeter`.

In situations like these, the purpose of the exponentiated unit is, again, a form of metadata annotation. In particular, it ensures that `ClippedMeter^2` is only assignable from `Meter^2` and not `Meter`, and also that `Meter^2` can be generated from `Meter * Meter`. This might be useful for, for instance, clipping acceleration to a maximum value. This example is shown below:

```
using Meter = TypeAtomic<double, "meter">;
using Meter_2 = UnitExpI<Meter, 2>;

using ClippedMeter = TypeAtomic<ClippedDouble, "meter">;
using ClippedMeter_2 = UnitExpI<ClippedMeter, 2>;

Meter m0{1.2};
// compilation error
ClippedMeter_2 cm = m0; 
// ok
ClippedMeter_2 cm = m0 * m0;
```

## Units and Plaintypes

Units and non-unit types (referred to as "plain types") are totally interoperable.

For instance, units can both be left-multiplied and right-multiplied by plaintypes.
```
using Meter = TypeAtomic<double, "meter">;
Meter m1{1.5};
Meter x = 1.5 * m1; // OK
Meter x = m1 * 2.0; // also OK
```
These operations are, pedantically speaking, _not_ commutative. The reason is that the underlying multiplication might not necessarily be commutative. Specifically, in the above example, the first case left-multiplies `double` with `double`, while the second case right-multiplies `double` with `double`. Obviously, multiplication with `double` is commutative, but that should not be assumed to be the case.

Consider the following degenerate example:
```
using StrangeMeter = TypeAtomic<Matrix2<double>, "meter">;
StrangeMeter x{Matrix2<double>{1, 2, 0, 1}};
Matrix2<double> y{0, 1, 1, 0};
// change to this to make it compile
// StrangeMeter y{Matrix2<double>{0, 1, 1, 0}};
// Outputs different results
std::cout << (x * y) << std::endl;
std::cout << (y * x) << std::endl;
```
In practice, this code does not actually compile because we specifically exclude using container types (Vectors or Matrices) as plain types since doing so would result in semantically correct but bizarre behavior, such as the product of a `Vector3` and `Vector2` being a `Vector3<Vector2>` (whereas one would probably expect a compilation error). However, the non-commutative nature of underlying operations remains the case, and is worth illustrating. To see this, one can wrap the `Matrix y` in another `StrangeMeter`, and observe that the resultant products are non-commutative.

The following operations between units and plaintypes have potential overloads (conditioned on, as per usual, the underlying types supporting the operations).

* `Unit<A> * B`
* `A * Unit<B>`
* `Unit<A> / B`
* `A / Unit<B>`
* `Unit<A>{B}`

In general, these are rightside and leftside multiplication and division, and construction (described more in detail above).

There are additional overloads that apply only to Empty Units. These are covered in the next section.

## Empty Units and Plaintypes

An Empty Unit is a unit that represents a dimensionless scalar like the number 2 or a graviational constant. It has an Empty UID or length 0.

You can check if a unit is empty by using `IsEmptyUnit` or with `IsEmptyUid` with the builitin type trait on `typename Unit::uid`, like so:

```
using Meter = TypeAtomic<double, "meter">;
auto x = Meter{1} / Meter{1};
static_assert(( IsEmptyUnit<decltype(x)> ));
static_assert(( IsEmptyUid<typename decltype(x)::uid> ));
```

The general rule is that Empty Units and plain types are completely interchangeable, i.e. anywhere `EmptyUnit<T>` can be used, `T` can be used, and anywhere `T` can be used, `EmptyUnit<T>` can be used.

It is technically possible, using concepts, to override operations such that the result of, for instance, `Meter / Meter` directly returns `double` instead of `EmptyUnit<double>`. There is some discussion to be had around this, but in general we choose not to do so because an empty unit can still contain some ratio information. 

In particular, the return type of `Kilometer / Meter` is an unusual type which is an empty unit with ratio `1000`, sometimes called a `Kilo`:
```
using Meter = TypeAtomic<double, "meter">;
using Kilometer = UnitMultRatio<Meter, std::ratio<1000>>;
using Kilo = DivideType<Kilometer, Meter>;
static_assert(( Kilo{1} == 1000 ));
```
It is important to retain ratio information, otherwise, for instance, the type of `Kilometer / Meter * Meter` would be `Meter` rather than `Kilometer`: `Kilometer` / `Meter` would first produce a `double`, then `double` * `Meter` would produce `Meter`. This is probably unexpected behavior for anyone doing this kind of operation, as one would hope to have the original quantity retained when inverting an operation like division by a physical quantity.

Empty units can be defined with the helper `EmptyUnit<T>`:

```
using dUEmpty = EmptyUnit<double>;
using dUKilo = UnitMultRatio<dUEmpty, std::ratio<1000>>;
using strEmpty = EmptyUnit<std::string>;
```

The following operations between Empty Units and plain types are available, conditioned as per usual on underlying operations existing, in addition to the universal ones applying to all units as described in the previous section.

* `EmptyUnit<A> + B`
* `A + EmptyUnit<B>`
* `EmptyUnit<A> - B`
* `A - EmptyUnit<B>`
* `EmptyUnit<A> = B` 
* `A = EmptyUnit<B>`
* `EmptyUnit<A> == B` 
* `A == EmptyUnit<B>`
* `EmptyUnit<A> <=> B` 
* `A <=> EmptyUnit<B>`

In general, these are rightside and leftside addition and subtraction, assignment, equality comparison, and `<=>` comparison (meaning `<`, `>`, `<=`, `>=`).


## `UnitMath.h`

`UnitMath.h` contains a small number of general-purpose math functions, mostly wrapping `std` math functions, that can be applied universally to units or plaintypes.

For instance, `unit_sqrt(T val)` can take types `T` that are either plaintypes or units ratios that have rational square roots.
```
unit_sqrt(double)    -> double
unit_sqrt(Meter)     -> Meter^1/2
unit_sqrt(Meter^2)   -> Meter
unit_sqrt(Kilometer) -> compilation error: ratio 1000/1 does not have a rational root
```

Similar to the arithmetic helpers such as `CanMultiply`/`MultiplyType`, many of our math functions provide helpers for verifying and inspecting the types of these functions at compile-time.

```
using Meter = TypeAtomic<double, "meter">;
using Kilometer = UnitMultRatio<Meter, std::ratio<1000>>;

static_assert(( HasSquareRoot<double> ));
static_assert(( HasSquareRoot<Meter> ));
static_assert(( !HasSquareRoot<Kilometer> ));

static_assert(( std::is_same_v<SquareRootType<double>, double> ));
static_assert(( std::is_same_v<SquareRootType<Meter>, UnitExp<Meter, std::ratio<1, 2>>> ));

double x = unit_sqrt(2.0); // 1.414...
auto y = unit_sqrt(Meter{2.0}); // 1.414... Meter^1/2
```

Since type safety is one of our chief concerns, this is in general a common pattern for `UnitLib`: provide a function, provide a concept that verifies the input of the function, and provide a type transformer to inspect the return type of the function.

`unit_ratio_pow` computes the rational exponent of a plaintype or unit, provided the underlying type supports `std::pow`. Its helper concept/types are `HasRatioPow` and `RatioPowTypes`.

```
static_assert(( RatioCanExp<Kilometer, std::ratio<2, 3>> ));
static_assert(( !RatioCanExp<Kilometer, std::ratio<1, 4>> ));

auto z = unit_ratio_pow<std::ratio<2, 3>>( Kilometer{1} ); // 1 Meter^2/3 with ratio 100
double y = unit_ratio_pow<std::ratio<2, 3>>(1000); // 100
```

`unit_abs` computes the absolute value of a plaintype or unit, as long as it is constructible by zero and unary-negatable.
```
assert(( unit_abs(Meter{-1}) == Meter{1} ));
assert(( unit_abs(-2.0) == 2.0 ));
```

# Vector

## Defining Vectors

A `Vector` has a length `N` and an underlying `Type`.

```
using Vec2f = Vector<2, float>;
```

Built-in type traits allow both `N` and `Type` to be inspected:
```
using Vec_Type = typename Vec2f::type;
constexpr size_t Vec_n = Vec2f::n;
```

The shorthands `Vector2`, `Vector3`, and `Vector4` are also available.
```
using Vec2f = Vector2<float>;
```

## Vector Constructors

A vector is constructible by any list of types (of size N or less) that the underlying type is constructible by. So, for instance, a `Vector2<double>` could be constructed by `double`, `int`, since `double` is constructible by `double` and `int`.

The default constructor for a vector simply uses the default constructor of the underlying type. So:
```
Vector2<std::string>{}; // "", ""
Vector2<double>{}; // 0, 0
```

Importantly, when interfacing with units, this means that Vectors can be defined using the underlying type of the unit, instead of having to specify the Unit initializer (or suffix if using literal operators) in every component.
```
using Meter = TypeAtomic<double, "meter">;
Meter operator"" _m(long double val)
  { return Meter{val}; }

Vector2<Meter>{1_m, 2_m}; // ok
Vector2<Meter>{1.0, 2.0}; // but this is easier
```

## Accessors

A variety of accessors are available. The most straightforward is to use subscript `[]`.
```
Vector3<float> v{1, 2, 3};
// non-const
v[1] = 10;
// const
std::cout << v[1] << std::endl; // prints 10
```

In general, this is the fastest access. There is a slightly slower, but safer `.Get()` that adds a range check, available in const and non-const versions:
```
Vector3<float> v{1, 2, 3};
float y = v.Get(4); // compilation error
v.Get(2) = 4;
std::cout << v << std::endl; // v is {1, 2, 4}
```

Vectors use `std::array` under the hood. The underlying array can be accessed with `GetData()`, which might be useful if trying to assign a an entire array at a time instead of componentwise, or for iteration.

```
Vector3<float> v{1, 2, 3};
std::array<float> arr = v.GetData();
```

Syntactic sugar accessors `.x()`, `.y()`, `.z()`, and `.w()` are also available. They are provided based on minimum vector size; `.x()` is available for `N >= 2`, `.y()` is available for `N >= 3`, and so on. So, `Vector<10, float>::x()` is also a fine accessor. They are available in const and non-const versions. 
```
// const version
Vector3<float> v{1, 2, 3};
float x = v.Get(x);

// non-const version
v.y() = 10; // v is now {1, 10, 3}
```

These are provided primarily due to how often they are used in 3D math code, and may make certain code easier to read, as in below:
```
struct Rect {
  float x; float y;
  float width; float height;
};

Vector3<float> v{1, 2, 3};
Rect r = { .x = v.x(), .y = v.y() };
```

## Componentwise Arithmetic

By default, basic arithmetic operations (`+`, `-`, `*`, `/`) on Vectors are all done component-wise. As per usual, an operation is supported if and only if the underlying type supports it.

```
using Meter = TypeAtomic<double, "meter">;
using Meter_2 = UnitExpI<Meter, 2>;

// componentwise addition
assert(( Vector2<double>{1, 2} + Vector2<double>{2, 2} == Vector2<double>{3, 4} ));
// componentwise subtraction
assert(( Vector2<double>{1, 2} - Vector2<int>{2, 2} == Vector2<double>{-1, 0} ));

// componentwise multiplication
assert(( Vector2<Meter>{1, 2} * Vector2<Meter>{2, 2} == Vector2<Meter_2>{2, 4} ));
// componentwise division
assert(( Vector2<Meter>{1, 2} / Vector2<double>{2, 2} == Vector2<double>{0.5, 1} ));
```

These apply even to user-defined types, such as the toy example `AdditiveString` as described in the Appendix and in the Unit section.
```
assert(( Vector2<AdditiveString>{"hellobye", "hellobye"} + Vector2<AdditiveString>{"bye", "bye"}
   == Vector2<AdditiveString>{"hellobyebye", "hellobyebye"} ));
assert(( Vector2<AdditiveString>{"hellobye", "hellobye"} - Vector2<AdditiveString>{"bye", "bye"}
   == Vector2<AdditiveString>{"hellobye", "hellobye"} ));
```

## Scalar Arithmetic

Vectors can be left and right-multiplied, and right-divided only by scalars, provided the underlying types support them.

```
using Meter = TypeAtomic<double, "meter">;
using Meter_2 = UnitExpI<Meter, 2>;
// left and right-multiply
assert(( Meter{1} * Vector2<Meter>{1, 2} == Vector2<Meter_2>{1, 2} ));
assert(( Vector2<Meter>{1, 2} * Meter{1} == Vector2<Meter_2>{1, 2} ));
// divide
assert(( Vector2<Meter>{1, 2} / Meter{1} == Vector2<double>{1, 2} ));
```

## Dot Product, Norm-Squared

For Vectors of any length `N`, the dot product between `Vector<N, A>` and `Vector<N, B>` is defined if `A` and `B` satisfy:
* `A` * `B` is defined
* The resultant type of `A` * `B` is closed under addition
The second clause is to prevent unusual situations where, for instance, the type of `(A * B) + (A * B)` might be different from `(A * B) + (A * B) + (A * B)`.

The dot product is available as a member function as `.Dot()`, and the resultant type is `MultiplyType<A, B>`:

```
using Meter = TypeAtomic<double, "meter">;
Vector2<Meter> v{1, 1};
assert(( v.Dot(Vector2<float>{1, 1}) == Meter{2} ));
```

The norm-squared of a vector of any length `N` and type `T` is defined if the Dot product on `T` with itself is defined. Namely, `T` * `T` is defined and the resultant type is closed under addition.

Norm-squared is available only as a non-member function. Moreover, norm is not available by default, and must be included via `VectorMath.h`.

The reason for this is that `Norm` relies on a generalized notion of square root on the resultant type of `NormSquared`, and this cannot possibly coexist with the maximally general definition of Vectors that UnitLib strives for. Therefore, `Norm` necessarily must be defined as a non-member so that it can handle square root types for Units and the such, and moreover is isolated into a separate header `VectorMath.h`. Since `Norm` must be a non-member, `NormSquared` is made a non-member in order to match syntax, even though the set of types that supports `NormSquared` is far more general.

```
using Meter = TypeAtomic<double, "meter">;
using Meter_2 = UnitExpI<Meter, 2>;
Vector2<Meter> v{2, 0};
assert(( NormSquared(v) == Meter_2{4} ));
```

## Cross Product

For Vectors of length 3 _only_, the cross product between `Vector<3, A>` and `Vector<3, B>` is defined if `A` and `B` satisfy:
* `A` * `B` is defined
* The resultant type of `A` * `B` is closed under addition
* The resultant type of `A` * `B` is closed under subtraction

The return type of the cross product is `Vector<3, MultiplyType<A, B>>`. It is offered as a member function on Vectors of length 3 only (thanks to function specialization with `requires`).
```
using Meter = TypeAtomic<double, "meter">;
assert((Vector3<double>{1, 0, 0}.Cross(Vector3<double>{0, 1, 0}) == Vector3<double>{0, 0, 1}));
assert((Vector3<Meter>{0, 1, 0}.Cross(Vector3<double>{0, 0, 1}) == Vector3<Meter>{1, 0, 0}));
```

## `VectorMath.h`

`VectorMath.h` contains the `Norm` and `Norm_d` functions. `Norm` interfaces with Units to compute a properly-typed norm, enforcing that the square root on the squared type must be defined. `Norm_d` computes the resulting norm as a double, but still necessitates that `Norm` is well-defined.

```
using Meter = TypeAtomic<double, "meter">;
Vector2<double> v{2, 0};
assert((Norm(v) == 2));
assert((Norm(Vector2<Meter>{3, 4}) == Meter{5}));
// using Norm_d
assert((Norm_d(Vector2<double>{3, 4}) == 5));
```

# Matrix

## Defining Matrices

A `Matrix` has a number of rows `M`, a number of columns `N`, and an underlying `Type`, and can be defined as `Matrix<M, N, Type>`.
```
using Mat2f = Matrix<2, 2, float>;
using Mat2x3i = Matrix<2, 3, int>;
```

The shorthands `Matrix2`, `Matrix3`, and `Matrix4` are also available for 2x2, 3x3, and 4x3 matrices respectively.
```
static_assert(( std::is_same_v<Matrix<2, 2, float>, Matrix2<float>> ));
```

The underlying data of an array is stored as `std::array<M, std::array<N, Type>>`.

## Matrix Constructors

Similar to Vectors, a Matrix can be constructed by any list of types that its underlying type can be constructed by.

Constructors are offered in two forms: one, as a two-dimensional initializer list of initializer lists; two, as a one-dimensional initializer list.

```
Matrix2<double> m{{1, 2}, {3, 4}};
Matrix2<double> m2{1, 2, 3, 4};
```

The default constructor just uses the underlying type:
```
Matrix2<std::string> ms{}; // matrix of ""
Matrix2<int> mi{}; // {{0, 0}, {0, 0}}
```

## Accessors

A variety of accessors are available. The fastest and most straightforward is to use double-subscript `[i][j]`. This is available in const and non-const versions (as are almost all accessors).
```
Matrix2<float> m1{};
m1[0][0] = 2.0;
std::cout << m1[0][0]; // 2.0
```
Under the hood, this returns a reference to the row `std::array<N, Type>`, meaning that subscripting can also be used for row access. This is available in `const` versions only.

`.At(i, j)` is essentially equivalent in syntax speed, and may be preferred in situations where one does not want to accidentally store a temporary to the row `std::array`. It is also available `const` and non-const.
```
Matrix2<float> m1{};
m1.At(0, 0) = 2.0;
std::cout << m1.At(0, 0) // 2.0
```

`.Get(i, j)` is a safe, but slightly slower, access that does range checking on both row and column sizes. It is also available `const` and non-const.
```
Matrix2<float> m1{1, 2, 3, 4};
// m1.Get(2, 3) = 0; // compilation error
m1.Get(0, 0) = 2.0;
std::cout << m1.Get(0, 0) // 2.0
```

## Componentwise Addition/Subtraction

Matrices can be added and subtracted componentwise, provided the underlying types support it.
```
Matrix2<double> m1{1.5, 2.5, 3.5, 4.5};
Matrix2<int> m2{1, 1, 1, 1};

assert(( m1 + m2 == Matrix2<double>{2.5, 3.5, 4.5. 6.5} ));
assert(( m1 - m2 == Matrix2<double>{0.5, 1.5, 2.5. 3.5} ));
```

## Scalar Multiplication and Division

Matrices can be left and right-multiplied with scalars, and right-divided with scalars, provided the underlying types support it.
```
using Meter = TypeAtomic<double, "meter">;
using Meter_2 = UnitExpI<Meter, 2>;
Matrix2<Meter> m1{1.0, 2.0, 3.0. 4.0};
// left and right-multiply
assert(( m1 * Meter{1} == Matrix2<Meter_2>{1.0, 2.0, 3.0, 4.0} ));
assert(( Meter{1} * m1 == Matrix2<Meter_2>{1.0, 2.0, 3.0, 4.0} ));
// right-divide
assert(( m1 / Meter{1} == Matrix2<double>{1.0, 2.0, 3.0, 4.0} ));
```

## Zero and Identity

Assuming that zero is well-defined for the underlying type (i.e. it is zero-constructible), you can check if a matrix is all-zeroes by using `.IsZero()`.

```
using Meter = TypeAtomic<double, "meter">;
Matrix2<Meter> m1{0, 0, 0, 0};
assert(( m1.IsZero() ));
```

You can also get the zero matrix of a particular type and dimension with the static function `::IsZero()`.
```
assert(( Matrix2<double>::Zero() == Matrix2<double>{0, 0, 0, 0} ));
assert(( Matrix2<Meter>::Zero() == Matrix2<Meter>{0, 0, 0, 0} ));
```
Similarly, for square matrices only, you can get the identity matrix for a particular size NxN and Type using `::Identity()`.
```
assert(( Matrix2<double>::Identity() == Matrix2<double>{1, 0, 0, 1} ));
assert(( Matrix2<Meter>::Identity() == Matrix2<Meter>{1, 0, 0, 1} ));
```

## Matrix-Vector Multiplication
Matrices and vectors can be multiplied provided their dimensions and types are compatible. Note that only right-multiplication is possible; `MatrixN` * `VectorN` is defined but not `VectorN` * `MatrixN`, in accordance with typical mathematical semantics.
```
using Meter = TypeAtomic<double, "meter">;

Matrix2<double> m{1, 2, 3, 4};
assert(( m * Vector2<double>{1, 0} == Vector2<double>{1, 3} ));
assert(( m * Vector2<Meter>{1, 0} == Vector2<Meter>{1, 3} ));
```

## Matrix Multiplication

Matrices can be multiplied provided their dimensions and types are compatible.
```
using Meter = TypeAtomic<double, "meter">;

Matrix2<double> m{1, 2, 3, 4};
Matrix2<double> id{1, 0, 0, 1};
assert(( m * id == Matrix2<double>{1, 2, 3, 4} ));

Matrix2<Meter> m2{1, 2, 3, 4};
Matrix<2, 4, Meter> m3{1, 2, 3, 4, 5, 6, 7, 8};
auto res = m2 * m3;
static_assert(( std::is_same_v<decltype(res), Matrix<2, 4, UnitExpI<Meter, 2>>> ));
```

## Matrix Determinant

For a square NxN matrix, the matrix determinant is well-defined if the underlying `Type` satisfies:
* The cross product is defined for `Type` on `Type`
* `Type` can be multiplied by itself `N` times

The second condition, checked by `CanExp<N, Type>` differs slightly from the sorts of helpers used for `unit_ratio_exp` in that it those helpers simply check that ratios are compatible without actually affirming the integrity of the underlying operator `*`. `CanExp<N, Type>`, on the other hand, essentially checks that the type `Type * Type ... (N times)` is well-defined.

The reason is that the determinant has the type `Type^N`, representable with the helper `ExpType<N, Type>`. This is perhaps a somewhat little-known fact of matrices, but can be reasoned through by treating the determinant as a sort of generalized area calculation for the underlying linear transformation of the matrix. Therefore, the area of `Matrix2<Meter>` would be `Meter^2`.

The determinant is calculated with the function `Det`.

```
using Meter = TypeAtomic<double, "meter">;
Matrix<3, 3, double> mat = {{1, 7, 3}, {-1, 2, 4}, {2, 2, 1}};
assert((Det(mat) == 39));
Matrix<3, 3, Meter> mat2 = {{1, 7, 3}, {-1, 2, 4}, {2, 2, 1}};
assert((Det(mat2) == UnitExpI<Meter, 3>{39}));
```

## Matrix Inverse

For a square NxN matrix, the matrix inverse is well-defined if the underlying `Type` satisfies:
* The determinant is well-defined
* The type is invertible, i.e. `DivideType<Type, DivideType<Type, Type>>` is well-defined.
* The type of the determinant `ExpType<N, 0>` is zero-constructible

The determinant must be well-defined because the matrix inverse is computed using the cofactor method, which uses the reciprocal of the determinant. The determinant type must be zero-constructible, since a determinant of 0 means that an inverse does not exist. (We return a zero matrix in these cases.)

The type must be invertible, since the unit of the matrix inverse is a matrix with the inverse type, namely the type of the reciprocal. So, the inverse of a `Matrix2<Meter>` is `Matrix2<Meter^-1>`. 

Again, using physical reasoning, this makes sense since a matrix multiplied by its inverse should result in a dimensionless identity matrix.

The inverted type can be access via `InvertType<Type>`. So, the inverse of a `Matrix2<Meter>` is `Matrix2<InvertType<Meter>>`. 

The inverse is calculated with the function `Inv`:
```
// noninvertible matrix
assert((Inv(Matrix<3, 3, double>{{1, 0, 0}, {0, 1, 0}, {0, 0, 0}}) == Matrix<3, 3, double>::Zero()));
// invertible matrix
assert((Inv(Matrix<2, 2, double>{{1.5, 2.5}, {3.5, 4.5}}) == Matrix<2, 2, double>{{-2.25, 1.25}, {1.75, -0.75}}));
// matrix with units
assert((Inv(Matrix<3, 3, Meter>{{1, 0, 0}, {0, 1, 0}, {0, 0, 1}}) == Matrix<3, 3, InverType<Meter>>{{1, 0, 0}, {0, 1, 0}, {0, 0, 1}}));
```

## Transformation Matrices

2D Rotation matrices are computed as dimensionless `Matrix2<double>` using `Get2DRotationMatrix()`:
```
Matrix2<double> Get2DRotationMatrix(double theta)
{
    return Matrix2<double>{
        {std::cos(theta), std::sin(theta)},
        {-std::sin(theta), std::cos(theta)}};
}
```

2D Scale matrices are computed as `Matrix2<Type>` _with dimension_ using `Get2DScaleMatrix<Type>()`:

```
// unitless example
Matrix2<double> scaleUp = Get2DScaleMatrix<double>(3, 3);

// with units projection example
using Worldspace = TypeAtomic<double, "worldspace">;
using Objectspace = TypeAtomic<double, "objectspace">;
using World_per_Object = DivideType<Worldspace, Objectspace>;

auto projection = Get2DScaleMatrix<World_per_Object>({1}, {1});
Vector2<Objectspace> ov{1, 1};
Vector2<Worldspace> = projection * ov;
```

3D transformation matrices, or 4D and homogenous coordinate matrices, have not been implemented yet, but would not be difficult by following a simliar pattern.

# Examples

These examples help to illustrate the use of `UnitLib` in real situations.

These examples will be written with semi-pseudocode (mostly correct syntax but potentially not fully implemented); the full implementation is left to the reader. This is just to illustrate the possible patterns.

## Example - Velocity and Acceleration

As somewhat of a warmup example, consider this extremely common pattern for animating game objects with basic physics:
```
GameObject::Update()
{
  vx += ax;
  vy += ay;
  x += vx;
  y += vy;
}
```
This per-frame update code simply applies velocity and acceleration deltas in the simplest way possible.

The problem, here, is that this kind of error will not easily be caught:
```
BadUpdate()
{
  x += ax; // incorrect right-hand side!
}
```
This kind of error can be somewhat arcane to debug, as the resultant code will compile and may even have somewhat useable behavior, but the resulting physics will not behave exactly as one expects.

The simple solution to solve this is to define any kind of physical unit for distance (the canonical one being `Worldspace`), and to define velocity and acceleration as differentials over time, which could be represented as seconds, but for the purpose of games is represented as a `Frame`.

We can set up our types like so:
```
using Worldspace = TypeAtomic<double, "worldspace">;
using Frame = TypeAtomic<int, "frame">; // double is also OK
```
Then, we can define helpers `VelType` and `AccType` as differentials against `Frame`:
```
template <typename T>
using VelType = DivideType<T, Frame>;

template <typename T>
using AccType = DivideType<DivideType<T, Frame>, Frame>;
```
In this case, we are only using Worldspace, but these can be applied general-purpose for systems with multiple units as well, since they only transform the given underlying type.

They can also be made slightly more typesafe by using `CanDivide`:
```
template <typename T>
  requires CanDivide<T, Frame>
using VelType = DivideType<T, Frame>;

template <typename T>
  requires CanDivide<T, Frame> && CanDivide<DivideType<T, Frame>, Frame>
using AccType = DivideType<DivideType<T, Frame>, Frame>;
```

It's convenient here to also define the literal operator for `Frame`:
```
Frame operator"" _frame(unsigned long long val)
  { return Frame{static_cast<long double>(val)}; }
```

Now, we can define our game objects like this:
```
struct GameObject {
  void Update();
  Vector2<Worldspace> pos;
  Vector2<VelType<Worldspace>> vel;
  Vector2<AccType<Worldspace>> acc;
}
```

And we can make our update loop drastically cleaner like so:

```
GameObject::Update()
{
  vel += acc * 1_frame;
  pos += vel * 1_frame;
}
```

This is not only much cleaner, it is also substantially more type-safe, accomplishing the initial goal.

## Example - Clipped Worldspace

In this example, we will explore a variation on the classic objectspace-worldspace-screenspace projection problem.

Suppose you are making a game where entities are on a square grid that loops both horizontally and vertically. That is, if a character or an enemy or an object goes off the right of the screen, they appear on the left, and vice versa, and similarly for the up and down directions.

To begin with, like in most games, we have three basic coordinate systems: objectspace, within the local transform of a particular entity; worldspace, which represents the position of an entity within the game world; and screenspace, which is the position of a particular pixel or drawn element on the screen. We want to be able to catch compilation errors that might arise from, for instance, trying to pass objectspace coordinates into our draw functions that would expect worldspace coordinates instead. To make matters more complicated, Worldspace is clipped and exhibits looping behavior, while objectspace and screenspace is not.

Traditionally, this is accomplished with some kind of per-frame modulo, like so:
```
x = (x + vx) % max_width;
y = (x + vy) % max_height;
```
However, this is extremely error-prone, and does not really have any real typechecking on, for instance, unit mismatches between `x` and `vx`.

Fortunately, with UnitLib, it is straightforward to handle the complexity of these different projections and assignments while maintaining type safety.

To illustrate this example, we will design an `Asteroid` class that has some potential number of `Orbiters` which are children of it, i.e. have coordinates represented in local objectspace.

First, we define our basic types:
```
using Objectspace = TypeAtomic<double, "objectspace">;
using Worldspace = TypeAtomic<double, "worldspace">;
using Screenspace = TypeAtomic<double, "screenspace">;
```
Using the `ClippedDouble` type (defined in the Appendix), we can define our `ClippedWorld` type, which represents the physical unit of worldspace, but is restricted to the coordinates 0 to 100:
```
struct Bounds
{
    inline static double upperBound = 0;
    inline static double lowerBound = 100;
};
using Clipped = ClippedDouble<Bounds>;
using ClippedWorld = TypeAtomic<Clipped, "worldspace">;
```
We define the drawing API projecting from Worldspace to Screenspace like so:
```
DivideType<Screenspace, Worldspace> screenRatio = 16; // 16 pixels per unit
Matrix2<DivideType<Screenspace, Worldspace>> projectionMatrix{ screenRatio, 0, 0, screenRatio };
void DrawCircle(Vector2<ClippedWorld> pos, Worldspace radius)
{
  Vector2<Screenspace> screenPos = projectionMatrix * pos;
  Screenspace radScreen = screenRatio * radius;
  // draw a circle at screenPos with radius radScreen using an API like OpenGL
}
```

We can define our Asteroid like so:
```
struct Asteroid {
  void Draw(); // to implement

  // resolve an objectspace coord to worldspace in the coordinate space of the asteroid
  Vector2<Worldspace> GetWorldpos(Vector2<Objectspace>& cpos)
  {
    Matrix2<DivideType<Worldspace, Objectspace>> projection{1, 0, 0, 1};
    return projection * cpos + pos;
  };

  Worldspace radius;
  std::vector<Orbiter> children;
  Vector2<ClippedWorld> pos;
};
```
We define `Orbiter`, in the units of `Asteroid` like so:
```
struct Orbiter {
  Worldspace radius;
  Vector2<Objectspace> pos;
};
```
Now, it is straightforward to draw our asteroid with all its orbiters:
```
void Asteroid::Draw() {
  // draw the parent
  DrawCircle(pos, radius);
  // draw the children
  for (const auto& orbit : children)
  {
    DrawCircle(GetWorldpos(orbit.pos), orbit.radius);
  }
}
```
That's all it takes! Now, any number of relative positions for the children `Orbiter`s can be defined, and they will all respect the clipping boundaries when converted to worldspace. All the magic is handled by the underlying types - the argument to `DrawCircle` will convert the result of `GetWorldpos()` from plain `Worldspace` to `ClippedWorld`, and thus no manual clipping via modulo operations is necessary.

## Example - Scenegraph Resolution

Consider a modification of the previous example where we are rendering objects with an entire scenegraph. That is, we can have infinitely nested objects within a tree-like structure, so that the parent node has children, and those children can have children, and so on. Each child node is represented in the coordinate space of its parent, so that a child of depth 2 will requires 2 projections to resolve its worldspace before it can be drawn.

A simple mistake we'd like to avoid is passing the wrong depth of child coordinates into the wrong function. It would be very easy to accidentally pass the coordinates of a child with depth 3 into a function expecting coordinates from a child with depth 2. Traditionally, these would all be represented as `Vector2<float>` or the like and it would be difficult to differentiate.

Fortunately, this problem is easily solved with UnitLib. For our reduced example, suppose that our draw function only takes coordinates in Worldspace. We'd like to implement a draw function for our nested game objects so that they can be looped over in a polymorphic way, like so:
```
for (uint i = 0; i < MAX_GAME_OBJECTS; i++)
{
  if (gameObjects[i] != nullptr)
  {
    gameObjects[i]->Draw();
  }
}
```
Each `Draw()` call requires a different number of matrix projections depending on the depth of the underlying object.

First, let's define our basic types:
```
using Objectspace = TypeAtomic<double, "objectspace">;
using Worldspace = TypeAtomic<double, "worldspace">;
```
Also, let's assume we have access to a `Worldspace` draw function, like:

```
void DrawCircle(Vector2<Worldspace> pos, Worldspace radius);
```

Our general model will be that top-level GameObjects have depth 0, and their depth increases by 1 for each layer of parenting. Depth-0 GameObjects are represented in Worldspace, whereas children depth `D` use `Worldspace/Objectspace^D`. Thus, a depth 3 object will requires 3 layers of projection (each Matrix being in units of `Objectspace`), and will resolve to an ultimate position in `Worldspace`.

We can represent our game object like so. For the purpose of our example, suppose that all GameObjects are simply circles drawn to the screen, and that each GameObject can have a scale and position (but not a rotation).
```
template <size_t Depth> requires Depth >= 0
using ObjectCoords = DivideType<Worldspace, ExpType<Depth, Objectspace>>

template <size_t Depth = 0>
struct GameObject
{
  using Coord = ObjectCoords<Depth>;
  void Draw() {
    DrawCircle(GetWorldspace(), GetLength(radius)); 
  }
  // Get the position of this object, represented in local units, in global units
  Vector2<Worldspace> GetWorldspace() { /* ... */ }; 
  // Convert a length from local units to global units
  Worldspace GetLength(Coord& len);

  // apply a transform from this object's childspace to a position in this object's coordinate space
  inline Vector2<Coord>> ApplyTransform(const Vector2<ObjCoords<Depth + 1>> &vec)
  {
        Vector2<Coord> scaled = Get2DScaleMatrix<Objectspace>(scale.x(), 0, 0, scale.y()) * vec;
        scaled += this->pos;
        return scaled;
  };

  Vector2<Objectspace> scale;
  Vector2<Coord> pos;
  Coord radius;
  GameObject<Depth-1>* parent = nullptr;
};
```

All that remains is to actually implement the function `GetWorldspace()`. We can accomplish this recursively:
```
// within struct GameObject...

Vector2<Worldspace> GetWorldspace()
{
  return _GetWorldpos<Depth>(this, this->pos);
}

template <size_t PDepth>
  requires(PDepth >= 0)
inline auto _GetWorldspace(GameObject<PDepth> *go, Vector2<ObjCoord<PDepth>> &ppos)
{
  if constexpr (PDepth == 0)
    { return ppos; }
  else
  {
    GameObject<PDepth - 1> *parent = go->parent;
    Vector2<ObjCoord<PDepth - 1>> res = parent->ApplyTransform(ppos);
    return _GetWorldspace<PDepth - 1>(parent, res);
  }
}
```

Now, with the magic of the type utils provided by `UnitLib`, the `GetWorldspace()` function can be called polymorphically on GameObjects or different depth, while maintaining type safety.

# Appendix

## ClippedDouble
```
// Represents the interval [lowerBound, upperBound]
template <typename T>
concept ClipBounds = requires {
    { T::lowerBound } -> std::convertible_to<double>;
    { T::upperBound } -> std::convertible_to<double>;
};

template <ClipBounds Bounds>
double clip(double val)
{
    double width = Bounds::upperBound - Bounds::lowerBound;
    double offsetVal = val - Bounds::lowerBound;

    double rem = std::fmod(offsetVal, width);
    return Bounds::lowerBound + (rem < 0 ? rem + width : rem);
}

// Clips values to [Bounds::lowerBound, Bounds::upperBound]
template <ClipBounds Bounds>
class ClippedDouble
{
public:
    ClippedDouble() : value{0} {};
    ClippedDouble(double val) : value(clip<Bounds>(val)) {};

    inline ClippedDouble<Bounds> &operator=(double other)
    {
        value = clip<Bounds>(other);
        return *this;
    }

    inline operator double() const
    {
        return value;
    }

private:
    double value;
};
```

## PrimeField

```
template <uint P>
constexpr uint PositiveMod(const intmax_t &val)
{
    intmax_t rem = (val % P);
    return rem < 0 ? static_cast<uint>(rem + P) : static_cast<uint>(rem);
}

// Example class that supports add and subtract and ALSO ratio
template <uint P>
class PrimeField
{
public:
    static constexpr uint p = P;
    inline PrimeField(intmax_t val) : value(PositiveMod<P>(val)) {};

    // Add/subtract operations
    inline PrimeField<P> operator+(const PrimeField<P> &other) const
    {
        return PrimeField(PositiveMod<P>(value + other.value));
    }

    inline PrimeField<P> operator-(const PrimeField<P> &other) const
    {
        return PrimeField(PositiveMod<P>(static_cast<int>(value) - static_cast<int>(other.value)));
    }
    // Mult/divide
    inline PrimeField<P> operator*(const PrimeField<P> &other) const
    {
        return PrimeField(PositiveMod<P>(value * other.value));
    }

    inline PrimeField<P> MultInv() const
    {
        // Use fermat's little theorem
        // x = a^(P-2), so need to multiply P-3 times
        uint res = value;
        for (uint i = 0; i < P - 3; i++)
        {
            res = (res * value) % P;
        }

        return res;
    }

    inline PrimeField<P> operator/(const PrimeField<P> &other) const
    {
        if (other.value == 0)
        {
            throw std::runtime_error("Divide by zero");
        }
        return (*this) * other.MultInv();
    }

    // Ratio operations
    inline PrimeField<P> operator*(const intmax_t &other) const
    {
        return PrimeField(PositiveMod<P>(value * other));
    }

    inline PrimeField<P> operator/(const intmax_t &other) const
    {
        if (other % P == 0)
        {
            throw std::runtime_error("Divide by zero");
        }
        return (*this) * PrimeField<P>{PositiveMod<P>(other)}.MultInv();
    }

    inline bool operator==(const PrimeField<P> &other) const
    {
        return value == other.value;
    }

    // Value holder
    uint value;
};
```