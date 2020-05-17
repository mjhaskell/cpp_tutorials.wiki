In the last section we beefed up our Rectangle class, but there are still many 
flaws in it :( To fix 1 of these flaws, it is finally time to address the 
elephant in the code...why I have used the keyword `public`. The idea of 
encapsulation is to be able to contain related data in an organized way, but 
also to allow access to that data only when it is needed. Is is common practice 
to hide all (or many) member variables of a class from the end user. This is to 
prevent the data from being used incorrectly, and potentially to hide 
proprietary information. Let's modify our last main script to see this:
```cpp
class Rectangle // class definition from last section
{
public:
    double width;
    double height;
    double area;
    double perimeter;

    void setDimensions(double w, double h)
    {
        width = w;
        height = h;
        area = width * height;
        perimeter = 2*width + 2*height;
    }
    double getArea() { return area; }
    double getPerimeter() { return perimeter; }
};
```

<details>
  <summary>Click to see output:

```cpp
#include <iostream>

int main(int argc, char** argv)
{
    Rectangle rect;
    rect.setDimensions(2.5, 2);

    double A = rect.getArea(); // A is 5 like before
    double P = rect.getPerimeter(); // P is 9 like before

    rect.width = 20; // valid because width is a public member variable

    A = rect.getArea();
    rect.perimeter = 999;
    P = rect.getPerimeter();

    std::cout << "Area is " << A << std::endl;
    std::cout << "Perimeter is " << P << std::endl;

    return 0;
}
```
  </summary>

```
Area is 5.0
Perimeter is 999.0
```
</details>

So the word `public` means that member variables and functions can be accessed 
outside of the class (which is inside the main loop in this case). Well we 
definitely don't want `area` or `perimeter` to be public because those are not 
meant to be set, they are properties of a rectangle based on the width and 
height. Even though we intend for the user to use `width` and `height`, we want 
to make sure the `area` and `perimeter` are updated correctly when those values 
change. Really, we want to hide all 4 of our member variables from the user. 
This is done with the keyword `private`. We can't just replace `public` with 
`private` because the user needs access to the member functions:
```cpp
class Rectangle
{
private:
    double _width;
    double _height;
    double _area;
    double _perimeter;

public:
    void setDimensions(double w, double h)
    {
        _width = w;
        _height = h;
        _area = _width * _height;
        _perimeter = 2*_width + 2*_height;
    }
    double getArea() { return _area; }
    double getPerimeter() { return _perimeter; }
};
```

<details>
  <summary>Click to see output:

```cpp
#include <iostream>

int main(int argc, char** argv)
{
    Rectangle rect;
    rect.setDimensions(2.5, 2);

    double A = rect.getArea();      // A is 5
    double P = rect.getPerimeter(); // P is 9

//    rect.width = 20; // invalid because width is private
    rect.setDimensions(20, 2); // valid way to update width

    A = rect.getArea();
//    P = rect.perimeter; // invalid - perimeter is private
    P = rect.getPerimeter();

    std::cout << "Area is " << A << std::endl;
    std::cout << "Perimeter is " << P << std::endl;

    return 0;
}
```
  </summary>

```
Area is 40.0
Perimeter is 44.0
```
</details>

By making the member variables private, we have encapsulated the data. Now the 
interface with our class should work as expected, even if it doesn't have all 
the functionality we want. It is also very common to see "getters" and 
"setters", which are just member functions like we defined to either access 
or set the member variables. Often, "getters" and "setters" are as simple as 
assigning and returning values; however, there are times (like our setter) 
where they are more involved. With encapsulation, elements of the class are 
able to act like a black box. If you are the only intended audience to use 
your class, then you might not need to worry about making anything private. I 
recommend using private variables even if it is only for you to get practice so 
that you don't have to think about it when you are writing production level 
code at a company. Also, it can help restrict you from doing something dumb 
with your own class (like overiding the width without updating area/perimeter 
as we saw with the example above). Those types of bugs can be hard to find.

You might have noticed that I changed the name of the member variables to have 
an underscore at the beginning. It is best practice to do something with the 
name of member variables to distinguish them. The most common names I have seen 
are `m_height`, `_height`, `height_`, and `mHeight`. Creating names like these 
make the source files for classes much easier to read. This is because member 
variables are declared in the header file, so when they are used in the source 
file it can seem like undeclared variables are magically being used. When 
member variables have names like above, then someone reading the source file 
immediately knows they are looking at a member variable and they don't loose 
their minds trying to figure out where it came from or what type it is because 
they can just look in the header file. This may be a little exaggerated, but I 
have been frustated several times trying to read code that didn't do this - not 
fun!

<table style="width: 100%;">
<tr>
  <td align="left">
   <a href=Members>Back: Members</a>
  </td>
  <td align="center">
   <a href=Home>Home</a>
  </td>
  <td align="right">
   <a href=Constructors>Next: Constructors</a> 
  </td>
</tr>
</table>

