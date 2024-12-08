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

## Matrix.h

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

