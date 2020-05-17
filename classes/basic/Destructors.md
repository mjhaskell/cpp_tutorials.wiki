Just like constructors are called when you create an object, destructors are 
called when an object goes out of scope. The main purpose of destructors is to 
properly de-allocate any memory that was manually allocated in the class. This 
has to do with pointers and dynamic memory, which is a topic for a different 
time. Just know that if the class ever calls `new` or some function with 
`alloc()`, then there needs to be a matching call of `delete` or `dealloc()`. 
These often go in the destructor. There are other times where you might want a 
non-empty destructor, but that is project dependent. Here is the syntax for a
destructor:
```cpp
class Rectangle
{
public:
    Rectangle(double w, double h) : _width{w}, _height{h}
    {
        update();
    }
    ~Rectangle()
    {
        // don't need to do anything because we didn't allocate memory
        // can do other things like save data to a file or print something
        std::cout << "[Rectangle] called destructor" << std::endl;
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

<details>
  <summary>Click to see output:

```cpp
int main(int argc, char** argv)
{
    Rectangle rect{2.5, 2};

    double A = rect.getArea(); // A is 5 like we would expect

    std::cout << "Returning 0" << std::endl; 
    return 0;
    // this is when the destructor would be called for A and then rect
}
```
  </summary>

```
Returning 0
[Rectangle] called destructor
```
</details>

As you can see, the destructor has the same name as the class except with a ~ 
before the name. If you want to test when/if the destructor is called, you can 
always put a print statement in it. It could also be useful to save data to a 
file in the destructor if you want to use the data later.

In this example, `rect` goes out of scope after `return 0;` because the 
function ends. Then the destructor for `rect` will be called. Actually, when a 
function or loop ends, all of the variables in that scope will be destructed in 
reverse order of being constructed.

<table style="width: 100%;">
<tr>
  <td align="left">
   <a href=Constructors>Back: Constructors</a>
  </td>
  <td align="center">
   <a href=Home>Home</a>
  </td>
  <td align="right">
   <a href=Classes>Next: Classes</a> 
  </td>
</tr>
</table>

