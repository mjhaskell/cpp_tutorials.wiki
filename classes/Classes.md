Most companies who write production level code will probably want you to be 
familiar with object-oriented programming. Classes provide a way to organize 
your data so that it can only be accessed by things that need access, and in a 
way that is easy to read. Also, understanding classes will most likely make it 
easier for you to read and understand other people's code. Let's look at a 
familiar example:
```cpp
std::vector<double> vec{0.1, 3, 2.9};
vec.push_back(1.5);
int vec_length = vec.size();
```

In this example the class is `vector` (which is inside of the `std` namespace). 
The object (or instance of the class) is `vec`. Initially, `vec` is constructed 
with 3 numbers. `push_back()` is a member method of the `vector` class, meaning 
that you can call this method from an object. In this case `push_back()` 
appends an aditional value to `vec`. `size` is another member function that 
simply returns the value of a member variable that is private (hidden) from 
the end user. We will learn more about all if this throughout this wiki, so 
don't worry if any of these concepts seem fuzzy right now.

Classes can store variables (data) and have functions that use and/or 
manipulate that data. So when you have several pieces of related data in your 
project, consider using a class to organize it. Breaking your code up into 
classes (which will typically each have their own file) can also have the 
benefit of keeping individual files shorter and easier to parse.

After that basic introduction, we can start to discuss in more detail the 
properties and capabilities of classes. Here are some things we will look at:

Basic:
  1. [Defining a Class](Defining-A-Class)
  2. [Members](Members)
  3. [Encapsulation](Encapsulation)
  4. [Constructors](Constructors)
  5. [Destructors](Destructors)

Intermediate:
  1. [Overloading Operators](Overloading-Operators)
  2. [Inheritance](Inheritance)
  3. [Polymorphism](Polymorphism)

Advanced:
  1. [TODO]()

