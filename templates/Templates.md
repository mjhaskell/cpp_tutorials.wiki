## Introduction
Templates can be very powerful tools. Like the name implies, in C++ you can create a template
that instructs your computer on how to compile some code for different scenarios. It is
probably easiest to see this looking at a familiar example:
```cpp
std::vector<double> vec_d;
std::vector<float> vec_f;
std::vector<int> vec_i;
```

You have probably seen and used `std::vector` in a programming course already. It is a template
class, meaning that it is a template for how to compile different vector classes depending on
the type the user decides to use. In the example above, we created 3 objects from 3 different
classes. It might appear that we created 3 instances of the same class, `std::vector`, but that
it not quite the case. Since, `std::vector` is a template class, a new class is defined with
each unique set of template arguments. Since we used 3 unique template arguments above
(`double`, `float`, and `int`), we defined 3 different versions of vectors that are indeed
separate classes.

**Syntax: template parameters are specified inside of `<>`.**

I have also heard of it being referred to as different specializations of a class rather than
thinking of it as separate classes entirely. This might be easier to think about since the user
only ever defines a single generic template and all of the specializations are practically
invisible; however, the compilor under the hood does create separate copies of a template for
each unique set of template parameters used. In fact, a template is not compiled until it is
used somewhere and only the specialization corresponding to that usage is compiled. This is
really quite important because you wouldn't want to compile separate specializations of a
template function or class for every possible combination of template parameters. That would
mean every typename known to the compilor, including any custom classes you defined in the
project, would have to be compiled. This could make your binary executable file unneccessarily
large, espicially if you only wanted to use a small number of specializations. Going back to the
example above, if we only used the first line of the code then only the `double` version of
`std::vector` would be compiled. For completness, I will note that I don't know if the standard
template library has already compiled commonly used specializations such as
`std::vector<double>`, but if you define a custom template only used specializations will be
compiled.

This might not make perfect sense if this is your first introduction to templates, but
hopefully they will make more sense after going through these presentations. The standard
template library (STL) has various function/class templates available for you to use. These
tend to be grouped in the `std` namespace and are usually available to you without having to
download anything extra (they might even come with a basic install of a linux kernel or
possibly when you apt install gcc or something similar).

## Another Example
The `std::vector` example shows a template class that takes in a `typename`, like `double`, but
template arguments are not limited to be a single `typename`. Really, anything can be a
template parameter; it just depends on what makes sense for the situation. Also, a template is
not limited to a single template parameter. A simple example is `Eigen::Matrix<double,3,5>`,
which would create a 3x5 matrix of doubles. That example has 3 template parameters: a typename
and 2 integers to specify the size of the matrix. Additionally, template arguments can have
default values just like regular function arguments. In fact, the last example of
`Eigen::Matrix` actually has 6 template arguements, but the last 3 have default values and don't
need to explicitly be specified.

## Topics
The following presentations are aimed to help you understand how to write your own templates
rather than just use templates from the STL:
  - [Template Classes](Template-Classes.md)
  - [Template Functions](Template-Functions.md)
  - [Template Classes](Template-Classes.md)
