From the familiar example of `std::vector` we already know that we can create a
template class. Let's look at the syntax for how we could create our own
template class:

```cpp
template <typename T>
class MyVector
{
public:
  MyVector(const int capacity = 50) :
    data_{new T[capacity]},
    capacity_{capacity},
    size_{0}
  {
  }

  virtual ~MyVector()
  {
    delete[] data_;
  }

  int size() const
  {
    return size_;
  }

  int capacity() const
  {
    return capacity_;
  }

  void push_back(T value)
  {
    data_[size_++] = value;
    if (size_ >= capacity_)
    {
      T *copy = new T[capacity_ + 50];
      for (int i{0}; i < capacity_; ++i)
        copy[i] = data_[i];
      delete[] data_;
      data_ = copy;
      capacity_ += 50;
    }
  }

  T operator[](int i)
  {
    return data_[i];
  }

private:
  T *data_;
  int capacity_;
  int size_;
};
```

<details>
  <summary>Click to expand:

```cpp
int main()
{
  MyVector<int> vec{5};
  std::cout << "size: " << vec.size() << std::endl;
  std::cout << "capacity: " << vec.capacity() << std::endl;

  for (int i{0}; i < 5; ++i)
  {
    vec.push_back(i*i);
    std::cout << "Inserted " << vec[i] << std::endl;
  }

  std::cout << "size: " << vec.size() << std::endl;
  std::cout << "capacity: " << vec.capacity() << std::endl;

  return 0;
}
```
  </summary>

```
size: 0
capacity: 5
Inserted 0
Inserted 1
Inserted 4
Inserted 9
Inserted 16
size: 5
capacity: 55
```
</details>

To create a template, you simply declare `template <>` with all of the
parameters you want to use inside of `<>`. So if we wanted to create a matrix
class similar to Eigen then we could do `template <typename T, int Rows, int
Cols> class Matrix { ... };`. It is common for the line declaring a template to
go above the actual thing that is being templated, like in this example, but you
could also put it on the same line. Maybe it is easier to think of it being on
the same line because the keyword `template` specifies whatever comes next is a
template.

With a template class, the template parameters are available and can be used
anywhere in the class. Basically, you just have to figure out what makes sense
for your use case. In `MyVector`, we called the `typename` that gets passed in
`T`, then in `main` we specified the `typename` to be `int` with the line
`MyVector<int> vec{5};`. So you can now interpret each `T` used in this
specialization of `MyVector` class as `int`. This means that the `push_back`
function takes in `int value`, and if we had created `MyVector<double>` then the
`push_back` function would take in `double value` as the argument.

Note: keywords `typename` and `class` pretty much work the same for template
parameters.

## Define Member Functions Outside of the Class
A natural instinct would be to split up your template class definition between a
header file and a source file, just like with regular classes; however, template
classes do not behave the same. If you remember back to the build process
presentations, we saw that each source file is compiled and then the linker
matches each compiled source function to the corresponding function in a header
file. The issue is that templates are not compiled until a specialization is
declared somewhere; if you break out function definitions of a template class
into a cpp file, then nothing would actually be compiled from that file and the
linker wouldn't know how to properly match function definitions with the
pre-declarations.

There might be a way to use a cpp file if you declare some floating global
instances of all of the specializations that you want to be compiled; however,
then you would have random global variables that probably don't make sense and
won't be used anywhere. I feel like I tried something like that before without
even having success. After some research, I found what I think are 2 better ways
to handle defining member functions outside of the class.

#### Method 1
The first is to still define the functions outside of the class but in the same
header file, just right after the `;` that specifies the class ends:

```cpp
template <typename T>
class MyVector
{
public:
  MyVector(const int capacity = 50);
  virtual ~MyVector();
  int size() const;
  int capacity() const;
  void push_back(T value);
  T operator[](int i);

private:
  T *data_;
  int capacity_;
  int size_;
};

template <typename T>
MyVector<T>::MyVector(const int capacity) :
  data_{new T[capacity]},
  capacity_{capacity},
  size_{0}
{
}

template <typename T>
MyVector<T>::~MyVector()
{
  delete[] data_;
}

template <typename T>
int MyVector<T>::size() const
{
  return size_;
}

template <typename T>
int MyVector<T>::capacity() const
{
  return capacity_;
}

template <typename T>
void MyVector<T>::push_back(T value)
{
  data_[size_++] = value;
  if (size_ >= capacity_)
  {
    T *copy = new T[capacity_ + 50];
    for (int i{0}; i < capacity_; ++i)
      copy[i] = data_[i];
    delete[] data_;
    data_ = copy;
    capacity_ += 50;
  }
}

template <typename T>
T MyVector<T>::operator[](int i)
{
  return data_[i];
}
```

You probably noticed that every function definition has to be templated the same
way as the class. This is because you have to use the template parameters to
specify you are defining a member function of a particular class with
`MyVector<T>::` before all of the function definitions. Having all of the
function definitions in the header file means that all of the definitions are
copied with the pre-declarations into whichever source file uses `#include
"my_vector.hpp"`, then when that source file is compiled the functions now are
actually compiled and the linker can properly link the definitions to the
pre-declarations. This method is basically the same as moving what would have
been in the class's source file into the header file with a simple copy and
paste.

#### Method 2
This method seems a little strange, but I also kind of like it because the code
is still split between 2 separate files. We know that `#include` really just
copies the included file right where the `#include` pre-processor directive is
located. So we can replace all of the function definiations after the ending `;`
of the class definition with `#include "my_vector.tpp"` and then copy all of the
source-like code into that file. The extension really doesn't matter, but I
think tpp looks nice to denote a templated source file (and I have seen others
online who also use tpp, but it isn't the only extension I have seen for this
purpose). This is what it looks like:

<table>
<tr>
  <td align="center"><b>my_vector.hpp</b></td>
  <td align="center"><b>my_vector.tpp</b></td>
</tr>
<tr>
  <td valign="top">

```cpp
#ifndef MY_VECTOR_HPP
#define MY_VECTOR_HPP

template <typename T>
class MyVector
{
public:
  MyVector(const int cap = 50);
  virtual ~MyVector();
  int size() const;
  int capacity() const;
  void push_back(T value);
  T operator[](int i);

private:
  T *data_;
  int capacity_;
  int size_;
};

#include "my_vector.tpp"

#endif // MY_VECTOR_HPP
```
  </td>
  <td>

```cpp
//**********************
// For IDE purposes only
// It is always defined
#ifndef MY_VECTOR_HPP
#include "my_vector.hpp"
#endif
//**********************

template <typename T>
MyVector<T>::MyVector(const int cap) :
  data_{new T[cap]},
  capacity_{cap},
  size_{0}
{
}

template <typename T>
MyVector<T>::~MyVector()
{
  delete[] data_;
}

template <typename T>
int MyVector<T>::size() const
{
  return size_;
}

template <typename T>
int MyVector<T>::capacity() const
{
  return capacity_;
}

template <typename T>
void MyVector<T>::push_back(T value)
{
  data_[size_++] = value;
  if (size_ >= capacity_)
  {
    T *copy = new T[capacity_ + 50];
    for (int i{0}; i < capacity_; ++i)
      copy[i] = data_[i];
    delete[] data_;
    data_ = copy;
    capacity_ += 50;
  }
}

template <typename T>
T MyVector<T>::operator[](int i)
{
  return data_[i];
}
```
  </td>
</tr>
</table>

Since the tpp file is being included in the header file, you shouldn't include
the header file in the tpp file. I found that my IDE then didn't know the tpp
file was related to the header file for auto-completion with function and
variable names, so my hack was to include the header file inside of a
pre-processor if statement in the tpp file that only the IDE would see as true.
This is because the tpp file will be copied into the hpp file with the
`#include` statement and the header file always defines the header guard. Some
IDEs might also require you to specify that tpp files should syntax highlight as
cpp files (VS Code required this). Also, you shouldn't include the tpp file
anywhere in source code (like where your `int main()` is located), just continue
to only include header files like normal.

## Obscure Use of Template Keyword
The keyword `template` was used before to create a template, but it can also be
used to specify that something is a template in a way that is a bit more
obscure. The compiler needs to check syntax at the point the template is defined
without knowing what the template parameters are. If you create a template
object that has a template function inside of a template class, then the
compiler doesn't know the template function exists on the template object
because it doesn't even know fully what the object is. In this case, the
`template` keyword must be used on the object to specify that it is a template.
This is really hard to see without an example, so let's take a look:

```cpp
#include <Eigen/Core>

template <typename T, int R, int C>
class MatrixContainer
{
  Eigen::Matrix<T,R,C> A_;
  Eigen::Matrix<T,5,5> B_;
  Eigen::Matrix<double,5,5> C_;

public:
  MatrixContainer()
  {
    A_.setZero();
    B_.setZero();
    C_.setZero();

    // A_.block<3,3>(0,0).setOnes(); // doesn't build
    // B_.block<3,3>(0,0).setOnes(); // doesn't build
    C_.block<3,3>(0,0).setOnes();

    A_.block(0,0,3,3).setOnes();
    B_.block(0,0,3,3).setOnes();
    C_.block(0,0,3,3).setOnes();

    A_.template block<3,3>(0,0).setOnes();
    B_.template block<3,3>(0,0).setOnes();
    C_.template block<3,3>(0,0).setOnes();
  }
};
```

In this example, `A_` and `B_` both depended on 1 or more of the class's
template parameters (`T`, `R`, `C`). This means that the compiler doesn't fully
know what `A_` and `B_` are, and it mainly doesn't know how to handle template
functions that can be called from these objects. The template form of `block` is
a template function, so you must specify this explicitly for objects `A_` and
`B_` because they aren't fully known to the compiler while `C_` is fully known
to the compiler. You specify that a function is a template function by
`A_.template block<>`. I recognize that it looks really funky to have a space
between template and block, but that is how it has to be done. I don't know if I
fully understand all of the details here on how the compiler works, but I
believe the keyword `template` here is referring to the function `block` rather
than the object `A_` (i.e. think of it as `template block<>` rather than
`A_.template`). If you call the non-template form of `block` then everything
works just fine without using the keyword `template`.

It took me a while to figure this out for the first time. The way to look for it
is if the build error says something about an undefined operator `<`, because
the compiler is interpreting it as `A_.block < 3` because it doesn't know
`block` is a template function. Basically, it thinks you are trying to do a less
than comparison rather than specify a template parameter. When I compiled this
example, the error said `invalid operands of types ‘<unresolved overloaded
function type>’ and ‘int’ to binary ‘operator<’`. So it recognized the
right-hand side as an `int` and it pretty much had no clue what to make of
`A_.block` on the left-hand side.

It is probably a rare case that you will need to use this version of the keyword
`template`, but now you are at least aware. Hopefully it will save you hours of
debugging if you do come across it!
