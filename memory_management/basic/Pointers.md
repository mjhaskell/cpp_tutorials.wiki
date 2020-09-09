Pointers are one thing that makes C++ different than languages like Python and
are pretty imortant to understand. When used correctly, they can make your code
much more efficient; although, they can cause problems like memory leaks if used
incorrectly.

A pointer is a variable whose value is the address of another variable. This
means that memory is allocated when a pointer is created, giving it an address
so the computer knows how to find the pointer. The value of a pointer is also an
address. It might seem confusing at first that pointers have 2 addresses
associated with them. Just remember that one is its own address, but the other
is actually its value. Since the value of a pointer is an address of a different
variable, this means that you are not usually interested in the pointer itself.
When using pointers, you are interested in the variable whose address the
pointer stores. This is why it is commonly said that a pointer points to another
variable. Since a pointer is pointing to another variable, we need to know the
type (and therefore size) of the other variable. Remember that an address only
refers to the starting location in memory of a variable variable come in many
different sizes. So the pointer must know the size and structure (if pointing to
an object with member functions) in order to use that other variable's
information correctly. This means that a pointer also has a type related to the
type it points to (e.g. "double pointer" or "int pointer"). Let's look at some
syntax:

```cpp
int main()
{
  double d_value = 7.9;
  double *d_ptr = &d_value;
  *d_ptr = 1.2; // d_value is now 1.2, d_ptr is still the address of d_value
  double new_value = *d_ptr; // new_value equals d_value (1.2)

  int i_value = 3;
  int* i_ptr;
  i_ptr = &i_value;
  // i_ptr = &d_value; // cannot convert double* to int*
  i_ptr = nullptr;
  // *i_ptr = 6; // cannot deference nullptr

  return 0;
}
```

This code creates two values and two pointers to those values. Code examples
often add "ptr" to the end of a variable name when the variable is a pointer,
but pointers are regular variables and can have any name the user provides. I
will try to point out pieces of this example that you should notice:

- The unary addressof operator `&` returns the address of a variable. This
operator goes to the left of the operand (i.e. the variable).

- The `*` symbol (when declaring a type) declares that the variable is a pointer
pointing to something of the declared type. Whitespace doesn't matter in C/C++,
so `double* d_ptr`, `double * d_ptr`, and `double *d_ptr` are all valid syntax.
The `*` symbol refers only to a single variable, so `double* a, b, c;` would
declare `a` as `double*` while both `b` and `c` would be of type `double`. For
multiple pointer declarations on the same line, do `double *a, *b, *c;`. Because
of this behavior, many people say the correct syntax is place the `*` right
before the variable name. For me, it seems more intuitive to have the `*`
immediately follow the type since it is part of the type...in the end, wherever
you work will likely have a convention that you have to follow. Consistency is
more important, so if you are only working on personal code, choose one method
and stick to it.

- The unary dereference operator `*` is used to access the value of the variable
pointed to by the pointer. As seen in this example, you can both read and write
to the value being pointed to. This operater is used on the left of the operand
(the variable).

- Pointers can be declared and left uninitialized. In this case, the value will
be whatever existed in memory at that address before it was allocated to the
pointer (i.e. garbage).

- Pointers point to a specific type and cannot point to any other type.
Technically, all pointers have the same size in memory and is machine specific.
There needs to be enough bits to store the largest address available in memory.
E.g. the maximum number for 32 bits is just under 4.3 billion, so a 32 bit (4
byte) pointer could handle a max of 4Gb of RAM. Most likely your desktop uses 64
bit (8 byte) pointers, which can handle over 9 million Tb of memory. While each
type of pointer uses the same amount of memory, the types they point to can use
different amounts of memory. Imagine if you had a `double*` and you set it equal
to the address of an `int`. The `double*` expects to point to 8 bytes of data,
but the `int` only has 4 bytes. This means the `double*` would read 4 bytes of
garbage after reading the data in the `int`. Compilers know this and will throw
build errors if you try.

- Pointers can change values just like any other variable, meaning that they can
change what they point to at any time. In the example, `i_ptr` was set equal to
`nullptr` after it already pointed to `i_value`.

- `nullptr` is a keyword equivalent to 0. Since no variable can actually be
created at address 0, `nullptr` was created to show that the variable doesn't
point to anything. Also, a program will crash if you try to access the value
pointed to by a `nullptr` since they don't point to anything.

For further clarification, let's look at a visualization of just the first 2 lines
of code from above. We created a `double` and a `double*`:

![Pointer Example Image](memory_management/images/simple_pointer_ex.png)

I tried to color coordinate pieces that go together. The 1st line of code
creates the box on the right, and that box should look familiar; `d_value` is a
`double` at address `0x75A0` with a value of `7.9`. Then the 2nd line of code
makes `d_ptr`, which is a `double*` at address `0x75B0` with a value of
`0x75A0`. The value of `d_ptr` equals the address of `d_value`, so I made both
of those blue so it is easy to see. It is commonly said that `d_ptr` points to
`d_value`, but no action actually happens to link the 2 variable values until
the pointer is dereferenced. This is what I tried to show in red. `*d_ptr`
dereferences `d_ptr`, which means you actually travel along the red arrow and
are now looking at the red value of `7.9`. So `*d_ptr` can basically be used as
`d_value`, meaning you read from or write to the value of `d_value` with
`*d_ptr`. If either `d_value` or `*d_ptr` are used to update the value at
address `0x75A0`, both `d_value` and `*d_ptr` will track the changes. This is
why the comment on line 3 of the code above says that the value of `d_value`
changed to `1.2` while the value of `d_ptr` would still be `0x75A0`. If you
created a new `double`, you could set `d_ptr` to be the address of that double
and then the value of `d_ptr` would change.
