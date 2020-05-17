## Member Variables
We have already talked about member variables a bit, but let's make sure it is 
clear how to create and use them. Here is a simple class to store the 
properties of a rectangle:
```cpp
struct Rectangle
{
    double width;
    double height;
};
```

<details>
  <summary>Click to see output:

```cpp
#include <iostream>

int main(int argc, char** argv)
{
    Rectangle rect;
    rect.width = 2.5;
    rect.height = 2;

    double area = rect.width * rect.height;

    std::cout << "Width is " << rect.width << std::endl;
    std::cout << "Height is " << rect.height << std::endl;
    std::cout << "Area is " << area << std::endl;

    return 0;
}
```
  </summary>

```
Width is 2.5
Height is 2.0
Area is 5.0
```
</details>

Notice that I used a `struct` rather than a `class` here. These 2 data types 
are basically the same with 1 minor difference that we will discuss later. So 
you can mentally substitute `struct` with `class` for this example. It is an 
accepted practice to use a `struct` if there are no member functions and a 
`class` if there are, which is why I used `struct` here.

Also, member variables (and functions) are accessed from an object with a `.` 
(unless the object is a pointer, then it would be `->`). For our Rectangle 
class, we could assign and access both of the member variables outside of the 
class. I will note, just so it is clear, that any data type can be used as a 
member variable of a class, including other classes. All of our examples so far 
have used doubles and ints, but anything can be used.

## Member Functions
We have seen member functions before, but let's spice up our Rectangle class 
and use them.
```cpp
class Rectangle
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
int main(int argc, char** argv)
{
    Rectangle rect;
    rect.setDimensions(2.5, 2);

    double A = rect.getArea();
    double P = rect.getPerimeter();

    std::cout << "Width is " << rect.width << std::endl;
    std::cout << "Height is " << rect.height << std::endl;
    std::cout << "Area is " << A << std::endl;
    std::cout << "Perimeter is " << P << std::endl;

    return 0;
}
```
  </summary>

```
Width is 2.5
Height is 2.0
Area is 5.0
Perimeter is 9.0
```
</details>

Now our Rectangle is a `class` rather than a `struct` with 4 member variables 
and 3 member functions. The end user no longer has to remember area and 
perimeter formulas for a rectangle; all they have to do is set the dimensions 
of the rectangle. This is a useful feature of classes, because now any time I 
change the dimensions of the rectangle all 4 member variables are updated. 
Another added benefit is that the code is easy to read; if I didn't know 
the formula for area for some reason, I could still understand this code 
because I have a rectangle object that I call "get area" on. Granted, you could 
also have written a function called `calculateAreaOfRectangle()` which is also 
easy to read, but the name is longer and more cumbersome to have the same 
readability AND you would have to remember to call this funtion yourself every 
time you updated the dimensions of the rectangle. Hopefully you can see how 
`classes` with member functions can be very useful.

<table style="width: 100%;">
<tr>
  <td align="left">
   <a href=Defining-A-Class>Back: Defining A Class</a>
  </td>
  <td align="center">
   <a href=Home>Home</a>
  </td>
  <td align="right">
   <a href=Encapsulation>Next: Encapsulation</a> 
  </td>
</tr>
</table>

