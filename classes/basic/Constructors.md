```cpp
class Rectangle // class from last section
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

Now let's address another issue that still exists with `Rectangle`. What would 
happen in this scenario?
```cpp
int main(int argc, char** argv)
{
    Rectangle rect;

    double A = rect.getArea(); // What would A be?

    return 0;
}
```

This is somewhat of a trick question because none of the member variables were 
initialized. Memory locations would have been allocated for the 4 member 
variables, but their current value would be whatever existed in memory before 
running your program...so the answer is that A would be garbage. And it would 
most likely be a different value every time you ran the program. To fix this 
issue, we could just set each member varialbe to 0 in the class definition. A 
better approach is to define a constructor (i.e. a function that is called when 
an instance of your class is created). A constructor specifies how to 
initialize your class. In fact, without you even knowing it, a default 
constructor was created for `Rectangle` allowing it to be used. The default 
constructor in most cases will likely not be sufficient. So here is how to 
define one:
```cpp
class Rectangle
{
public:
    Rectangle() : _width{0}, _height{0}
    {
        _area = 0;
        _perimeter = 0;
    }
    void setDimensions(double w, double h)
    {
        _width = w;
        _height = h;
        _area = _width * _height;
        _perimeter = 2*_width + 2*_height;
    }
    double getArea() { return _area; }
    double getPerimeter() { return _perimeter; }

private:
    double _width;
    double _height;
    double _area;
    double _perimeter;
};
```

The syntax for a constructor is a bit different than other functions. First, 
the name of a constructor must match the name of your class. Second, there is 
no return type (not even void). Lastly, you can use an initializer list to 
instantiate member variables. This happens before the function definition and
after using a colon, and each variable initialized here is separated with a 
comma (except no comma after the last variable). In this example, half of the 
member variables were set in the initializer list and the other half in the
constructor's actual function. This is just to show that you can use either
method; however, it is probably better to initialize simple variables in the 
initializer list and then variables that are unable to do so in the function 
portion. Actually, if you have a member variable of a class that requires 
arguments to be passed into the contsructor, these types of variables must be 
constructed in the initializer list. This is sort of a special case because you 
can declare these types of variables without passing in the required arguments 
(which you can't do normally) in the class definition, but then you must pass 
the required arguments into the object in the initializer list. This is because 
a class definition is like a template, so unless you instantiate an object of 
the class, nothing happens - no memory is allocated and no code runs. It is 
when you instantiate an object that code is executed, and the initializer list 
is the place to construct things for a class because code is executed.

**NOTE: initializer lists need to be in the same order that variables were 
declared.** Well actually, member variables will be constructed in the 
order they were declared even if you change the order in the initializer list.
This is really only an issue if you are constructing a member variable from 
other member variables. The order matters because the dependent member
variables need to be set first, otherwise things won't construct as you expect. 

A constructor can also take arguments. In our example, every rectangle has a 
width and a height, so it would make sense to construct a `Rectangle` by
providing these values:

```cpp
class Rectangle
{
public:
    // constructor with no arguments
    Rectangle() : _width{0}, _height{0}
    {
        _area = 0;
        _perimeter = 0;
    }
    // constructor with arguments
    Rectangle(double w, double h) : _width{w}, _height{h}
    {
        update();
    }
    void setDimensions(double w, double h)
    {
        _width = w;
        _height = h;
        update();
    }
    double getArea() { return _area; }
    double getPerimeter() { return _perimeter; }

private:
    // can make default constructor private if you don't want it to be used
    // in this case, you would just have to decide if it makes sense to allow 
    // a Rectangle to be created that has no size
    // Rectangle();

    void update()
    {
        _area = _width * _height;
        _perimeter = 2*_width + 2*_height;
    }

    double _width;
    double _height;
    double _area;
    double _perimeter;
};
```

```cpp
int main(int argc, char** argv)
{
    Rectangle rect{2.5, 2};

    double A = rect.getArea(); // A is 5 like we would expect

    return 0;
}
```

Now the constructor requires the width and height to be supplied when you 
create an object. Also, I created a new private function to update area and 
perimeter so that I didn't have code duplication - it is always good to reduce 
code duplication! 

A few other things should be noted about constructors. You should initialize 
all member variables to a default value that makes sense, which avoids 
unexpected behavior. Multiple constructors can be defined as long as they take 
different arguments, just like regular functions.

<table style="width: 100%;">
<tr>
  <td align="left">
   <a href=Encapsulation>Back: Encapsulation</a>
  </td>
  <td align="center">
   <a href=Home>Home</a>
  </td>
  <td align="right">
   <a href=Destructors>Next: Destructors</a> 
  </td>
</tr>
</table>

