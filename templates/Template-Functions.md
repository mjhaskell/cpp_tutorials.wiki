Template functions allow you to create very generic functions. For example, if
you wanted a `maxof` function that returns the max of 2 numbers, then you can
use a template function so that any type of number can be used. The syntax is
very similar to all of the other templates:

```cpp
template <typename T>
T maxof(const T &lhs, const T &rhs)
{
  return (lhs > rhs) ? lhs : rhs;
}
```

The keyword `template` comes first and is followed by all of the template
parameters in the `<>`. In this case, we had a single template parameter being a
`typename` called `T`. So the user can choose any typename/class and it will
become the type of the 2 function arguments as well as the return type. Also,
`T` can be inferred from the function arguments rather than explicitly
specifying its type. To do that, both function arguments must be the same type,
implicit casting doesn't work because the compiler doesn't know which type to
cast as the other. Let's look at some examples:

<details>
  <summary>Click to see output:

```cpp
#include <iostream>
using namespace std;

int main()
{
  double d1{1.2}, d2{0.5};
  float f1{3.9}, f2{1.1};

  cout << maxof(d1, d2) << endl;
  cout << maxof(f1, f2) << endl;
  cout << maxof<double>(d1, f2) << endl;
  cout << maxof<int>(f1, d2) << endl;

  // cout << maxof(d1, f1) << endl; // doesn't compile
  // cout << maxof(5, 3.14f) << endl; // doesn't compile

  return 0;
}
```
  </summary>

For convenience, I am manually adding the type after each output:
```
1.2 // double
3.9 // float
1.2 // double
3   // int
```
</details>

We see that the template parameter doesn't always have to be specified. It does
not need to be specified as long as it is explicitly clear what the template
parameter should be. In this case, the function arguments can determine the
template parameter; however, if the template parameter isn't used to define one
of the function arguments, then it needs to be explicitly declared. The template
parameter also needs to be explicitly declared if different types are used for
the 2 function arguments. This makes sense because the compiler wouldn't know
which of the 2 to use. Also, `T` can be specified as `int` even when the
function arguments are a `double` and a `float`; this is because the compiler
knows how to cast those types to an `int`. For custom classes, the cast would
have to be defined somewhere by the user if it wasn't already defined. Also, the
`maxof` function will only work for classes that have the `>` operator defined.

## Multiple Template Parameters
Like all templates, template functions are not limited to 1 template parameter.
A similar `maxof` function could be created that allows for 2 different types;
this is where the `auto` keyword in C++ plays a key role in functionality:

```cpp
template <typename TL, typename TR>
auto maxof(const TL &lhs, const TR &rhs)
{
  return (lhs > rhs) ? lhs : rhs;
}
```

<details>
  <summary>Click to see output:

```cpp
#include <iostream>
using namespace std;

int main()
{
  double d1{1.2}, d2{0.5};
  float f1{3.9}, f2{1.1};

  cout << maxof(d1, d2) << endl;
  cout << maxof(f1, f2) << endl;
  cout << maxof(d1, f2) << endl;
  cout << maxof(f1, d2) << endl;
  cout << maxof(d1, f1) << endl;
  cout << maxof(5, 3.14f) << endl;

  return 0;
}
```
  </summary>

For convenience, I am manually adding the type after each output:
```
1.2 // double
3.9 // float
1.2 // double
3.9 // double
3.9 // double
5   // float
```
</details>

Now we can compile the pieces that didn't work before and we never have to
explicitly declare the template parameters. What might not quite make sense is
the return type from all of the function calls. We used the keyword `auto`,
which assigns a type based on the expression on the right-hand-side. In this
example, the expression of comparing the 2 numbers with `>` actually casts a
type with less precision into a type with more precision. So if `float` and
`double` are used, `double` is returned. There isn't a way to return the type
with less precision with `auto` because it uses the expression to determine a
type. If you really wanted to return the original type that was passed into the
function, then you would have to specify the return type to be either `TL` or
`TR`. This has the chance of returning the type with less precision, but it
isn't guaranteed. For example, with a chosen return type of `TL`, `TL` would have
to be the type of the larger value as well as be the type with less precision.

You can still choose to explicity declare template parameters if you don't want
the compiler to just use the types passed into the function. This would have the
effect of casting the input types into the types specified by the template
parameters.

## Obscure Use of Template Keyword
There is another way the `template` keyword is used that is more obscure. For
any template variable inside of a template class/function, template members of
that variable must be specified as templates or the code won't build. This took
me a while to find, but [Eigen's Documentation][1] had burried some information
on this topic. It is hard to explain without visualizing the issue, so here is
an example:

```cpp
template <typename Derived>
void zeroLowerTriangle(Eigen::MatrixBase<Derived>& mat)
{
    // mat.triangularView<Eigen::Lower>().setZero(); // doesn't build
    mat.template triangularView<Eigen::Lower>().setZero();
}
```

This example has a function that sets the lower triangular portion of a matrix
to zeros. Notice how the `template` keyword is used, since `mat` is a template
object and the funtion isn't really compiled until a specialization is declared,
the compiler doesn't actually know what `mat` is. That means it also doesn't
that `triangularView` is a template member function of `mat`. Without explicitly
specifying that `triangularView` is a template function, the compiler will treat
the opening `<` where you specify the template parameters as a less-than sign
(i.e. `mat.triangularView < Eigen::Lower`). This makes no sense at all because
it is not the less-than operator. For the compiler to comprehend that you are
using `<>` to specify template parameters, you must explicitly use the
`template` keyword as shown in the example. I know the syntax is weird,
especially with a space between `template` and `triangularView`, but that is how
it is done. Also, you can use non-template members of `mat` without any issue.
So `template` is not specifying that `mat` is a template (even though it is, the
compiler just already knows it is) but rather that `triangularView` is a
template function. So you can think of it as `template triangularView` rather
than `mat.template`.

**Note: You can recognize this build error if you see an error message saying
something about an undefined operator `<`.**


[1]: https://eigen.tuxfamily.org/dox/TopicTemplateKeyword.html
