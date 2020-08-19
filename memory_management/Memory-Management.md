C++ provides a lot of flexibility and control over memory management compared to
languages like Python, which pretty much abstracts it all away from the user.
There is still a lot that C++ does for you, but the added flexibility includes
pointers, references, and dynamic memory allocation on the heap. We will dive
into each of those topics and more, but first let's just look at the basic
memory layout of a program. See this [website][layout] for a visualization.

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
memory available to you on the stack. The 2 main things I have found to watch
out for are recursion and large structures. A function call will allocate all of
the memory required for that function on the stack and the memory isn't released
until the function returns. Recursive functions repeatedly allocate enough
memory for the function without releasing memory until all of the recursion is
done

[layout]: https://cpp.tech-academy.co.uk/memory-layout/
