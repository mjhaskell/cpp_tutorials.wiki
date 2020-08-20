C++ provides a lot of flexibility and control over memory management compared to
languages like Python, which pretty much abstracts it all away from the user.
There is still a lot that C++ does for you, but the added flexibility includes
pointers, references, and dynamic memory allocation on the heap. We will dive
into each of those topics and more, but first let's just look at the basic
memory layout of a program. See this [website][layout] for a visualization and
more details.

| Section      | Contents                                           |
| :---:        | :---:                                              |
| Stack        | Local variables, function arguments, return values |
| Heap         | Free area for dynamic memory allocations           |
| Data Section | Global and static variables                        |
| Code Section | Compiled code and constant variables               |

It isn't super critical to understand everything about these sections of a
program's memory layout; however, you should know that different pieces of your
code are stored in separate areas in memory. The main sections you should worry
about are the stack and the heap. The stack is the default storage location for
most regular variables. Your computer has a max stack size for each application
you run. Typically, this isn't an issue, but you can run into stack overflow if
you are not careful. Stack overflow means that you surpassed the amount of
memory available to you on the stack for that program. The 2 main things I have
found to watch out for are recursion and large structures.

A function call will allocate all of the memory required for that function on
the stack and the memory isn't released until the function returns. Recursive
functions repeatedly allocate enough memory for the function without releasing
memory until all of the recursion is done, so if the recursion is too extensive
then stack overflow can occur.

Large structures, especially those that can grow infinetly (e.g. vectors for
plotting a really large amount of data), can also lead to stack overflow. One
solution for this is to allocate memory for the large structures on the heap,
which is typically much larger (it might even be all that remains in RAM after
the other sections have been allocated).

There are likely other ways to encounter stack overflow, but I think just being
aware of the potential issue will help you to avoid it. We will dive into heap
allocation and other potential issues that can arise throughout these
presentations. But before you can understand those topics, you need to be
familiar with the parts of a variable, pointers, and references.

[layout]: https://cpp.tech-academy.co.uk/memory-layout/
