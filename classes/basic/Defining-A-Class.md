Just to get some syntax down, let's create our own version of `int` as a class:
```cpp
class MyInt
{
    int value = 0;
public:
    void setValue(int new_value) { value = new_value; }
    int getValue() { return value; }
}; // end of class definition

#include <iostream>

int main()
{
    MyInt i; // create an instance of class MyInt
    std::cout << "Value is " << i.getValue() << std::endl; // value is 0
    i.setValue(9);
    std::cout << "Value is " << i.getValue() << std::endl; // value is 9

    return 0;
}
```

For simplicity here, I left everything together rather than separating it out 
into 3 files. You can see that there isn't much to creating a basic class. We 
had to give it a name, `MyInt`, and then everything we defined inside of the 
`{}` belonged to the class. The class contains an int called `value` and 2 
functions that allow the user to get or set `value`. The main function declared 
an instance of the `MyInt` class called `i`, returned 0 with the 1st 
`getValue()` call (because we defined that behavior in the class), and then set
the value to 9 with `setValue()`. This example should build and run just fine.

**NOTE: make sure to end class definitions with a semi-colon!**

Now let's look at how to separate class definitions into different files. Just 
like you can do forward declarations of functions before actually defining the 
function, you can have a declares member variables and functions in the class 
without defining them and then define them outside of the class:

<table>
<tr>
  <td><b>my_int.hpp</b></td>
  <td><b>my_int.cpp</b></td>
</tr>
<tr>
  <td>

```cpp
class MyInt
{
    int value = 0;
public:
    void setValue(int new_value);
    int getValue();
};
```
  </td>
  <td>

```cpp
#include "my_int.hpp"

void MyInt::setValue(int new_value)
{
    value = new_value;
}

int MyInt::getValue()
{
    return value;
}
```
  </td>
</tr>
</table>



```cpp
class MyInt
{
    int value = 0;
public:
    void setValue(int new_value);
    int getValue();
};

// above this point would go in a header file, below in a source file
void MyInt::setValue(int new_value)
{
    value = new_value;
}

int MyInt::getValue()
{
    return value;
}
```

This will behave exactly the same as before now that we have defined the 
member functions outside of the class. Notice that we have to use similar 
syntax to namespaces to do so: `MyInt::setValue`. This is to set the scope of 
the function we are defining to be part of the class. Now you should be able to 
see how just class definition could be isolated into a header file and then the 
actual member function definitions could happen in a separate cpp file. One
thing to note is that the cpp file would have to `#include` the header file to 
copy the forward declarations in the pre-processor build step.

