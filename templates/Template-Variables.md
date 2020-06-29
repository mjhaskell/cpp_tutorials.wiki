**C++ 14** introduced template variables, which is a type-safe way of defining a
variable. It is probably most useful to use this for constant variables rather
than using macros like `#define PI 3.14159`. Let's look at the syntax for how to
do this:

```cpp
template <typename T>
T pi = T(3.1415926535897932385L); // L allows long precision for literal number
```

The syntax is very similar to other types of templates where you use the keyword
`template` followed by all of the template arguments inside of `<>`. For a
template variable, only 1 template argument is really needed. If you aren't
familiar with casting syntax, specifying a type in front of a number in
parentheses means that you are casting that number to the type in front (e.g.
`int(3.14)` would return 3). In this example we create a template for the
variable `pi` that will be whatever type the user desires. This allows for
whatever amount of precision is desired. If you are working on a 32 bit
processor where you want to keep everything as a `float` then you can do that,
or you can use extra precision with `long double` (at least on systems that use
more than 64 bits for `long double`).

If you really want a variable to be a constant like with macros, then you can
make the variable a constant expression (meaning that it is evaluated at compile
time):

```cpp
template <typename T>
constexpr T pi = T(3.1415926535897932385L);
```

If you know that you are only ever going to use `pi` as a `double`, then you
probably don't need to use a template variable. This is more useful if you are
writing code, maybe a library, that is intended to work with various amounts of
precision (i.e. on micro-controllers as well as normal computers). For some
processors, it can be inefficient to use `long double` or even `double`; it
really just depends on the use case.

If you decide that a template variable fits your use case, then you can use that
variable wherever it makes sense (e.g. as a regular variable or inside of a
template class/functions):

```cpp
template <typename T>
constexpr T pi = T(3.1415926535897932385L);

template <typename T>
T calcAreaOfCircle(const T &radius)
{
  return pi<T>*radius*radius;
}
```

<details>
  <summary>Click to see output:

```cpp
#include <iostream>
using namespace std;

int main()
{
  cout.precision(20);
  cout << "float:\n" << pi<float> << endl;
  cout << calcAreaOfCircle<float>(2) << endl << endl;

  cout << "double:\n" << pi<double> << endl;
  cout << calcAreaOfCircle<double>(2) << endl << endl;

  cout << "long double:\n" << pi<long double> << endl;
  cout << calcAreaOfCircle<long double>(2) << endl;

  return 0;
}
```
  </summary>

```
float:
3.1415927410125732422
12.566370964050292969

double:
3.141592653589793116
12.566370614359172464

long double:
3.1415926535897932385
12.566370614359172954
```
</details>

So you can see that `float` has the standard 7-8 digits of precision, `double`
has 15-16 digits of precision, and `long double` is the only type that maintains
the 20 digits of precision. This example used the template variable in a
template function, but you could just as easily use it in a template class as
well.
