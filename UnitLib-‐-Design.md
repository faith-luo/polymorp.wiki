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
## Compile-time metadata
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