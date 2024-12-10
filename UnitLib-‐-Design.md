As a reminder, the specification of UnitLib is as follows:
* Zero-overhead
* Compile-time metadata
* Arbitrary types: Support all built-in types, and allow specification of user-defined types
* Arbitrary rectangular shapes: Support vectors and matrices in any dimension
* Arbitrary integral ratios: Understand Kilometers vs Meters and similar notions

The core design pillars are:
* No differentiation between user-defined types and builtin types
* Use underlying semantics for all operations
* Do not over-specialize types
* Natural integration between units and plain types (i.e. dimensionless constants)
* Backwards compatibility: it should be easy to remove UnitLib from a project

Some secondary design goals and concerns:
* Header-only
* Separability
* Type annotation of math operations on scalars and vectors/matrices


We will explore all of these points in-depth.

# Core features
## Zero-overhead
There are three major components to maintaining zero-overhead - space, time, and compilation.

**Space** - a `Unit` should not take up more memory than its underlying type. A `Vector<N, Type>` should not take up more space than `N * sizeof(Type)`. A `Matrix<M, N, Type>` should not take up more memory than `M * N * sizeof(Type)`. These are all easily checked:
```
static_assert( sizeof(TypeAtomic<double, "meter">) == sizeof(double) );
static_assert( sizeof(Vector<3, double>) == 3 * sizeof(double) );
static_assert( sizeof(Matrix<2, 3, double>) == 6 * sizeof(double) );
```

**Time** - Unit operations should incur overhead versus underlying operations. `TypeAtomic<double, "meter"> * TypeAtomic<double, "meter">` should not incur overhead versus `double * double`. This applies to constructors, as well. In practice, what this means is that we seek to use brace-initialization when possible, and use underlying operations in almost all cases.

**Compilation** - This is to be considered primarily in comparison to other libraries that make extensive use of template or metaprogramming (or template metaprogramming), where either compilation times can increases exponentially or binary sizes can blow up as symbol tables are generated for all of the new classes that are generated. We should try to either of these cases in general. This is, in theory, accomplished through extensive use of inlining, but more benchmarking and testing is needed here.

## Compile-time metadata

Type information only exists at compile-time, and is completely stripped out by runtime. All operations on, for instance, `TypeAtomic<double, "meter">` should be precisely the operations on `double`. The sole purpose of `Unit` as a class is to catch compile-time unit mismatch, such as trying to add `Second` to `Meter`.

## Arbitrary types

Units, Vectors, and Matrices should be definable on any underlying type, not just typical arithmetic types like `int` and `double`, and not restricted even to builtin types alone.

Users should be able to annotate _any_ type with a Unit, including their own defined types. This is essential to the design philosophy of `UnitLib`, as users can leverage the semantics of underlying assignment and arithmetic operations between other types that share the same Units.

## Arbitrary rectangular shapes

Units and plain types can be defined in Vectors and Matrices of any length and dimension. Vectors and Matrices are not restricted only to sizes 2, 3, and 4.

## Arbitrary integral ratios

Units support understand and support ratio types such as `Kilometer`, which is a `Meter` with ratio 1000.

# Design pillars
## No differentiation between user-defined types and builtin types

All three of UnitLib's core classes, i.e. `Unit`, `Vector`, and `Matrix`, should strive to be maximally general so that they can support _any_ user-defined type, provided it has the necessary underlying semantics (even the bare minimum is OK). Therefore, we should strive to avoid specializations that exist only for builtin types such as using `std::common_type_t<A, B>` to resolve type mismatches. In that example, it would instead be better to resolve the type directly using something like `decltype(declval<A> * declval<B>)`.

In situations where builtin type utilities are necessary or helpful, we should provide fallbacks for user-defined types. The main place this shows up is in equality comparison `==`, where `std::numeric_limits` is used to inspect the value of builtin epsilon.

## Use underlying semantics for all operations

All operations, from construction, to arithmetic, to assignment, etc. - Regardless of the operation, and regardless of the wrapping class (whether it is `Unit`, `Vector`, or `Matrix`), UnitLib operator overloads should always seek to use underlying semantics.

The best way to illustrate an anti-pattern here is to consider an ostensibly commutative operation such as multiplying a Unit by a plaintype. Consider, for instance, `Meter * double` and `double * Meter`. One possible way to implement this is like so:
```
// member function inside class Unit
template <typename T>
auto operator*(R &rhs) { /* implementation */ };

// non-member "commutativity" operator
template <typename T, IsUnit MyUnit>
auto operator*(T lhs, MyUnit rhs)
{ return rhs.operator*(lhs); }
```

Although this might be tempting, and at first glance might make semantic sense due to reasoning along the apparent commutativity, this is in truth bad practice because the left-hand multiplication prescribes specifically that `A::operator*(B)` is the underlying overload, as opposed to `operator*(B, A)`. We don't actually know for sure how the compiler selects a function to resolve the expression `a * b`; it's case-by-case and highly variable. Therefore, we should use the underlying semantics for `a * b` instead, rather than prescribing a particular kind of operator overload.

The actual approach we use for this exact situation is more like this:
```
template <typename Type, UnitIdentifier UID, IsRatio Ratio, typename RHS>
    requires((!IsUnitOrContainerLike<RHS>) &&
             CanMultiply<Type, RHS>)
inline Unit<MultiplyType<Type, RHS>, UID, Ratio> operator*(const Unit<Type, UID, Ratio> &lhs_unit, const RHS &rhs)
{
    return Unit<MultiplyType<Type, RHS>, UID, Ratio>{lhs_unit.GetValue() * rhs};
}

/** @brief Left-multiply by plain type */
template <typename LHS, typename RHS_Type, UnitIdentifier RHS_UID, IsRatio RHS_Ratio>
    requires((!IsUnitOrContainerLike<LHS>) &&
             CanMultiply<LHS, RHS_Type>)
inline Unit<MultiplyType<LHS, RHS_Type>, RHS_UID, RHS_Ratio> operator*(const LHS &lhs, const Unit<RHS_Type, RHS_UID, RHS_Ratio> &rhs_unit)
{
    return Unit<MultiplyType<LHS, RHS_Type>, RHS_UID, RHS_Ratio>{lhs * rhs_unit.GetValue()};
}
```

## Do not over-specialize types

Semantics for Units, Vectors, or Matrices should not enforce a particular set of operations or restrictions on compatible types. They should be as general as possible. It should be allowable to annotate a type that supports only assignment and no arithmetic operations as a Unit, even if it seems degenerate at first. The same should be true for a type that supports only division and nothing else, for instance. This applies to every operation: construction, assignment, equality, arithmetic, etc.

Another, perhaps more explicit, way to phrase this is: an operator on wrapper is defined _if and only if_ the operator on the underlying type(s) is defined. (Perhaps we should rename this principle "operators iff operators.")

One important reason why this is the case is that overspecializing types might severely restrict user flexibility. For instance, it is not actually that difficult to come up with a useful but seemingly degenerate type. Consider the `ClippedDouble` type, which can be assigned from a `Double` and clips the given value to a given lower and upper bound. This type does not necessarily have meaningful semantics for multiplication or division; and is useful even without defining addition and multiplication. However, it is very useful to be able to annotate `ClippedDouble` with types, since a `Meter<ClippedDouble>` and `Second<ClippedDouble>` are meaningfully different notions.

## Natural integration between units and plain types

Units should interoperate seamlessly with plain types. In particular, empty units should be treated nearly identically to plaintypes, so that users can think of the number `2.0` as syntactically and semantically identical to the expression `EmptyUnit<double>{2.0}`. This means that airthmetic, assignment, equality, etc. between empty units and plaintypes are all supported.

## Backwards compatibility

Code written with Units should be easily convertible to code without Units, especially given the limited support for C++20 on certain platforms. Functional UnitLib code should be runnable on older compilers with no more than a `using Unit<T> = T`, i.e. for `Meter = TypeAtomic<double>` we should be able to write `using Meter = double` and the code will simply run as expected.

Notably, this is, in a way, an expression of the culmination of UnitLib's other design principles, including not over-specializing types and using underlying operations. Specifically, Units should be thought of as **purely a means of compile-time type annotation**. Units should NOT add any additional runtime functionality to codee. It should be possible to strip them out of the code **as if they never existed**, and the code should run nearly identically (or completely identically if possible).

# Secondary goals
## Header-only

To avoid complex integration processes, we strive to keep the library header-only and keep the code size small so that it does not incur a major compilation overhead.

In the future, as C++20 modules gain compiler support, we can also port to using modules for even faster compilation.

## Separability

* `Unit.h` should be useable without `Vector.h` and `Matrix.h`.
* `Vector.h` should be useable without `Unit.h` and `Matrix.h`.
* `Matrix.h` should be useable without `Unit.h` (but not `Matrix.h`).
* In situations where joint features are truly needed (such as defining the vector Norm), a joint header (such as `VectorMath.h`) should be created

This principle is inline with our usual design philosophy and goals of being as unprescriptive as possible on underlying types. In particular, the shape and functionality of `Vector` and `Matrix` know nothing about `Unit`s. In a sense, the way in which `Vector`/`Matrix` differ from more traditional libraries such as `glm` is less so in functionality, and more so in flexibility and generality. It is not that `Vector`/`Matrix` directly integrate with `Unit`; rather, `Vector` and `Matrix` and their corresponding operations are defined carefully with type helpers in such a way that they are able to make use of the built-in semantics of `Unit`. For instance, the determinant of `Matrix3<Meter>` is indeed `Meter^3`, but this is not defined via the Unit library itself, but rather via recursive `decltype`.

Separability allows for users to easily delete parts of the library that they are not using. In practice, the library is small enough that this might be an uncommon scenario. However, separability as an objective enforces a particular kind of coding style and helps to streamline the implementation of our other design principles, which generally center on this notion of generality.

## Type annotation of math operations on scalars and vectors/matrices

We also strive to offer type annotation for common math operations on Vectors and Matrices that technically have underlying dimensional effects, but don't tend to be reflected in traditional implementations. For instance, the norm-squared of a vector is the underlying unit squared. The unit of the cross product is also the underlying unit squared. The unit of a determinant is the underlying unit exponentiated by the size of the matrix.

Consciousness of types when using these sorts of operations is probably uncommon; even advanced users of linear algebra probably don't often consider what the unit of the matrix determinant or matrix inverse are. However, we seek to specify them for precision's sake.