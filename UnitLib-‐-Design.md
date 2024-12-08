As a reminder, the specification of UnitLib is as follows:
* Zero-overhead
* Compile-time metadata
* Arbitrary types: Support all built-in types, and allow specification of user-defined types
* Arbitrary rectangular shapes: Support vectors and matrices in any dimension
* Arbitrary integral ratios: Understand Kilometers vs Meters and similar notions

The core design pillars are:
* No differentiation between user-defined types and builtin types
* Use underlying semantics for all operations
* Natural integration between units and plain types (i.e. dimensionless constants)
* Do not over-specialize types
* Backwards compatibility: it should be easy to remove UnitLib from a project

Some secondary design goals and concerns:
* Header-only
* Separability
* Natural integration between empty units and plain types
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



## Arbitrary rectangular shapes
## Arbitrary integral ratios

# Design pillars
## No differentiation between user-defined types and builtin types
## Use underlying semantics for all operations
## Natural integration between units and plain types
## Do not over-specialize types
## Backwards compatibility

# Secondary goals
## Type annotation of math operations on scalars and vectors/matrices