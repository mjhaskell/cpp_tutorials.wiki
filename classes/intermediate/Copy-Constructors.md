We have already looked at how to create basic constructors so let's take it a
step further with copy constructors. A copy constructor defines the behavior of
constructing an instance of a class from another instance of the same class. If
you don't define this function, like we did in the past, then C++ has a default
implicit copy constructor that it uses. The default copy constructor is
sufficient in many cases, but one place it will definitely fail is with members
that are pointers. Simply copying a pointer from 1 object to another means that
the pointer will sill point to the same location in memory, meaning that both
objects will share the memory. When that happens, either object can modify the
shared memory without the other object knowing that anything happened. In this
case, you will need to perform a deep copy that allocates memory, copies the
data pointed to by the member pointer, then assigns the new object's member
pointer to point to the newly allocated memory. This page is not about
pointers and is not intended to describe how to perform a deep copy, but that
will be covered on another page.

For now, let's look at how to define a copy constructor with a simple `MyInt`
class:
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
  int _value;
public:
  MyInt();
  MyInt(int val);
  MyInt(const MyInt& other);

  void setValue(int val) { _value = val; }
  int getValue() const { return _value; }
}
```
  </td>
  <td>

```cpp
#include <iostream>
#include "my_int.hpp"

MyInt::MyInt() : _value{0}
{
  std::cout << "[MyInt] Default constructor" << std::endl;
}

MyInt::MyInt(int val) : _value{val}
{
  std::cout << "[MyInt] Constructor with args" << std::endl;
}

MyInt::MyInt(const MyInt& other) : _value{other._value}
{
  std::cout << "[MyInt] Copy constructor" << std::endl;
}
```
  </td>
</tr>
</table>

<details>
  <summary>Click to see output:

```cpp
#include "my_int.hpp"

int main()
{
  MyInt i1(9);
  MyInt i2;
  MyInt i3{i1};
  MyInt i4 = i2;
  MyInt i5 = 5;
  MyInt i6;
  i6 = 5;

  return 0;
}
```
  </summary>

```
[MyInt] Constructor with args
[MyInt] Default constructor
[MyInt] Copy constructor
[MyInt] Copy constructor
[MyInt] Constructor with args
[MyInt] Default constructor
```
</details>

