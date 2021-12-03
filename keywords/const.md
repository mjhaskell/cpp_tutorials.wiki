`const` is a keyword to specify that something is constant, or that it can not
be changed by the user. It is more than a hint as the computer will not let
something change that was declared as `const`. It can be used to create
read-only information.

## Const Variables
Any variable can be declared as `const` by including the keyword before (or
after - but I recommend not doing this!) the variable type at declaration:

```cpp
const double pi = 3.14159;
```

...so you can do `double const pi = 3.14159;` for the same effect, but I don't
recommend it for readabilty reasons - it is gross!

There are definitely times when there are variables that should never change.
Pi is a set number and it wouldn't make sense for a user to be able to change
the value of that variable. In a sense, creating a `const` variable is a way to
safe-guard the variable from being used incorrectly. In the example above, `pi`
is still a variable that can be used in equations or passed into functions. In
other words, `pi` can be used/read but it can not be set/written. It might seem
trivial the Pi is a constant value and so an end-user would never change its
value in the code. It is possible for that to be true, but it is best practice
and more safe to specify variables like Pi as `const`.

## Const Function Arguments
Since C++ can only return 1 variable, it is common to have functions where the
"return values" are really just arguments passed into the function by reference
or by pointer. It isn't wise to pass large data types into functions by value
because the copy operations aren't necessary and take up time; large variables
should be passed into functions by reference or by pointer to avoid the copy
operations. So just because a variable is passed into a function by
reference/pointer does not mean that it was intended to be a "return value." To
be explicit with functions, any arguments that will only be read and not
modified should be qualified as `const`. That way everyone knows that the data
will only be used and not changed. The syntax is pretty simple, just put the
keyword `const` before the type of each argument you want to be read-only:

```cpp
void getStats(const std::vector<double>& data, double& mean, double& st_dev)
{
  // data is const and can't change even though it was passed by reference
  // mean and st_dev were passed by reference and should be set in the function

  mean = std::accumulate(data.begin(), data.end(), 0.0) / data.size();

  double temp{0};
  for (double val:data)
  {
    temp += (val-mean)*(val-mean);
  }

  st_dev = std::sqrt(temp / (data.size() - 1));
}
```

## Const Member Functions
`const` can also be applied to an object where member functions aren't allowed
to change anything in the object. Having `const` member functions also defines
the behavior for a `const` object. Let's look at an example for this to make
sense:
```cpp
class MyInt
{
  int _value = 0;
public:
  void setValue(int val) { _value = val; }
  int getValue() { return _value; }
};

int main()
{
  MyInt i;
  i.setValue(19);

  const MyInt j = i;
//  int test = j.getValue(); // not valid

  return 0;
}
```

Usually with `const` variables you can read data from them. Therefore, it would
make sense to be able to get the value from `j` since it should just be a copy
of `i` and we weren't trying to write anything to `j`. However, none of the
member functions were declared to be `const` safe, and a `const` object can only
call member functions that are also declared `const`. When a member function is
not changing anything in the class, it should be declared as `const` safe in
order to have the behavior we would expect. This is done after specifying
function arguments and before the `{}` to define the function behavior:

```cpp
class MyInt
{
  int _value = 0;
public:
  void setValue(int val) { _value = val; } // not const b/c _value changes
  int getValue() const { return _value; } // const because class doesn't change
};

int main()
{
  MyInt i;
  i.setValue(19);

  const MyInt j = i;
  int test = j.getValue(); // now it works because getValue is const safe

  return 0;
}
```

To define `const` member functions outside of the class, `const` needs to be in
the pre-declaration and the definition:
<table>
<tr>
  <td align="center"><b>my_int.hpp</b></td>
  <td align="center"><b>my_int.cpp</b></td>
</tr>
<tr>
  <td>

```cpp
class MyInt
{
    int _value = 0;
public:
    void setValue(int val);
    int getValue() const;
};
```
  </td>
  <td>

```cpp
#include "my_int.hpp"

void MyInt::setValue(int val)
{
    _value = val;
}

int MyInt::getValue() const
{
    return _value;
}
```
  </td>
</tr>
</table>

Also, you can define both `const` and non-const, or `mutable`, versions of the
same function if you wanted. I am not sure when that would be useful, but if you
had both `int getValue()` and `int getValue() const`, then `i.getValue()` would
call the mutable version while `j.getValue()` would call the `const` version
because `j` was a const object in the example above.


## Const Pointers
Pointers have some interesting behavior when it comes to `const`. There are 3
different behaviors that can happen shown in the following lines of code:

```cpp
int a{0}, b{1};
const int *ci_ptr = &a;
int *const i_cptr = &a;
const int *const ci_cptr = &a;

ci_ptr = &b;
// *ci_ptr = 7; // invalid b/c the thing it points to is constant

*i_cptr = 7;
// i_cptr = &b; // invalid b/c the value of the pointer is constant

b = *ci_cptr + 2;
```

The first type of pointer above (`ci_ptr`) is a pointer to a constant variable,
meaning that the pointer can change to point to any constant variable of that
type but it cannot change the constant thing to which it points. In the code
above, this is why it is valid to change `ci_ptr` to point to `b` instead of `a`
but `ci_ptr` can not be used to change the value of `b` to 7.

The second pointer above (`i_cptr`) is a constant pointer to an int, meaning
that you can not change to point to a different variable but you can change the
value to which it points. This is why `i_cptr` could be used to change the value
of `a` to 7, but `i_cptr` could not be changed to point to `b` instead of `a`.

If you want nothing about the pointer to be able to change, then you must use
the 3rd version from the example (`ci_cptr`). `ci_cptr` is a constant pointer to
a constant int, meaning that you can not change what it points to or the value
to which it points. The only way that `ci_cptr` can be used is to read
information: either the address of the pointer or the value stored at that
address. This means that `ci_cptr` will always point to `a` and it can not be
used to change the value of `a`; however, if `a` is changed directly or by some
other valid means then `ci_cptr` will see the new value of `a` when it is
dereferenced.
