Let us look at the pieces that form a variable. You could be more, but the basic
parts of a variable include these:

| Part of Variable | Description                                       |
| :---:            | :---:                                             |
| Type             | int, float, double, char, custom class, etc.      |
| Name             | identifier given by the programmer                |
| Size             | determined by type, compiler, and architecture    |
| Address          | starting location in memory where value is stored |
| Value            | data stored in memory beginning at the address    |

Trying to accurately depect how memory is laid out universally for every
computer would be very difficult. I will try to give a basic example, just note
that I am trying to provide a conceptual idea rather than make this example
perfectly accurate:

![memory addresses](memory_management/images/memory_addresses.png)

This image contains 8 green blocks that represent 1 byte of data each. Below
each of the green blocks is a hexadecimal number representing the address of
that byte of information. The top left byte is just trying to show that their
are 8 bits for each address. A `char` only requires a size of 1 byte, so if a
program declares a char then 1 byte of memory will be allocated. This picture
shows that the type is `char`, the size is 1 byte, and the addres is `0x1002`;
this picture does not show the name or value of the `char` variable, but they
exist. If the variable is left uninitialized, then the value will be whatever
existed in that address of memory before it was allocated to the `char`. On the
second row of memory in this image, we see another variable of type `int`, whose
size is 4 bytes, and whose address is `0x1004`. Even though their are multiple
bytes and therefore addresses spanned by this variable, the address of a
variable only refers to the starting location in memory. This will become more
important later when we discuss pointers, because the pointer needs to know the
size of the variable and not just the starting location in memory in order to
use the information correctly. For simplicity, I will depict a variable like
this:

![variable](memory_management/images/variable.png)

Now let's look at a simple piece of code and see what would happen in memory as
well as how to access the different pieces of a variable in code:

<details>
<summary>Click to see output:

```cpp
#include <iostream>
#include <typeinfo> // required for typeid()

#define nameof(var) (#var)

int main()
{
  int k;
  k = 0;
  ++k;

  std::cout << "name:    " << nameof(k) << endl;
  std::cout << "value:   " << k << std::endl;
  std::cout << "address: " << &k << std::endl;
  std::cout << "type:    " << typeid(k).name() << std::endl;
  std::cout << "size:    " << sizeof(k) << std::endl;

  return 0;
}
```
</summary>

```
name:    k
value:   1
address: 0xA075
type:    i
size:    4
```
![int example](memory_management/images/int_example.png)

</details>

Notice that you can get the address of a variable with the `&` operator. You do
not have control over which address is assigned to a variable. For the example
above, I made up `0xA075` as the address. In actual code, the address would most
likely be different every time you ran it and the actual address would be longer
than 4 hexadecimal characters. I am only trying to provide a high-level
understanding.

I created a custom macro `nameof()` to allow me to get the name of the variable,
but most of the time the user should already know the name and won't need a
similar macro. The `typeid().name()` method might be different depending on your
computer and compiler and it requires a library import. For me, I usually see
the first letter of the type. Again, the user should already know the type of a
variable unless the `auto` keyword was used and it is unclear. Finally, the
`sizeof()` method does not require an import and it returns the number of bytes
the variable is using in memory. You are likely to see that `int` has 4 bytes,
but it could be different on some computers.
