Just to get some syntax down, let's create our own version of `int` as a class:
```cpp
class MyInt
{
    int value = 0;
public:
    void setValue(int val) { value = val; }
    int getValue() { return value; }
};
```

**NOTE: make sure to end class definitions with a semi-colon!**

You can see that there isn't much to creating a basic class. We had to give it
a name, `MyInt`, and then everything we defined inside of the `{};` belonged to 
the class. The class contains an int called `value` and 2 functions that allow 
the user to get or set `value`.

Try to guess what the output would be from the following script before clicking
to expand it.

<details>
  <summary>Click to see output:

```cpp
#include <iostream>

int main()
{
    MyInt i; // create an instance of class MyInt
    std::cout << "Value is " << i.getValue() << std::endl;
    i.setValue(9);
    std::cout << "Value is " << i.getValue() << std::endl;

    return 0;
}
```
  </summary>

```
Value is 0
Value is 9
```
</details>

The `main` function declared an instance of the `MyInt` class called `i`, 
returned 0 with the 1st `getValue()` call (because we defined that behavior in 
the class), and then set the value to 9 with `setValue()`.

Now let's look at how to separate class definitions into different files. Just 
like you can do forward declarations of functions before actually defining the 
function, you can have a declares member variables and functions in the class 
without defining them and then define them outside of the class:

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
    int value = 0;
public:
    void setValue(int val);
    int getValue();
};
```
  </td>
  <td>

```cpp
#include "my_int.hpp"

void MyInt::setValue(int val)
{
    value = val;
}

int MyInt::getValue()
{
    return value;
}
```
  </td>
</tr>
</table>

This will behave exactly the same as before now that we have defined the 
member functions outside of the class. Notice that we have to use similar 
syntax to namespaces to do so: `MyInt::setValue`. This is to set the scope of 
the function we are defining to be part of the class. Hopefully it is clear to
see how to separate a class definition into a header and source file
(`my_int.hpp` and `my_int.cpp` here).

**Note: Make sure to `#include` the header file in the source file so that the
linker knows the 2 files are together.**

Classes can be completely defined in a header file alone; however, it is more
common to have all of the function definitions for a class to be separated out
into a source file for the class as its own file. Actually, a class could be
defined in the same file as the `main` function, but creating both a header file
and source file for a class is better organization. A header file works as great
documentation because you can quickly see all of the variables and functions 
that are part of the class without having to read through all of the
implementation details...so you should try to make function names descriptive 
enough so that it is clear to know what they are doing without having to look at
the implementation. At first I thought it was strange to have header files, but
I now find it quite useful when trying to understand someone else's code and I
even wish Python had some sort of equivalent so I didn't have to scroll through
large files trying to find all of the member functions and variables.

 Most often, header files go in an `include` directory inside of a project and 
source files (including the one with `main`) go inside of a `src` folder.

<table style="width: 100%;">
<tr>
  <td align="left">
   <a href=Classes>Back: Classes</a>
  </td>
  <td align="center">
   <code>        Quick Navigation        </code>
  </td>
  <td align="right">
   <a href=Members>Next: Members</a> 
  </td>
</tr>
</table>

<p style="display:inline">
  <a href=Classes>Back: Classes</a>
</p>
<p align="Right">
  <a href=Members>Next: Members</a> 
</p>

[Back: Classes](Classes)   |   [Home](Home)   |   [Next: Members](Members)

