Let's see how to create a 3x3 matrix first, since those are used a lot:
```cpp
Eigen::Matrix<double,3,3> stack_mat;
Eigen::Matrix<int,Eigen::Dynamic,Eigen::Dynamic> heap_mat(3,3);
```

Alright, so we see that we have to specify a few parameters inside of `<>` in 
order to create a `Matrix`. This is because Eigen uses templated classes, but 
we won't go into detail on what that means here; you can note that it is 
similar to `std::vector`. The 1st parameter is the data type you want to use 
for the values inside of the matrix. The example above used `double` and `int`, 
but you could also use `float`. The 2nd parameter is the number of rows and the 
3rd parameter is the number of columns. I named the first matrix `stack_mat` 
because memory for this matrix is stored on the stack, which basically means 
that the size is known and allocated at compile time and can _not_ change. The 
second matrix was named `heap_mat` because it uses dynamic memory (which is 
allocated on the heap). Dynamic memory is used for large objects that take up 
a lot of memory and when you want to be able to change an object's size. With 
Eigen, you use `Dynamic` when specifying the size of the matrix to use dynamic 
memory. Notice that we specified the size of the dynamic matrix in the 
constructor rather than in the `<>`. These dynamic matrices also have methods 
that allow you to reshape them; they can do this because the memory is 
allocated at run time (working with the heap in general means that the memory 
management is during run time). It is OK if this doesn't make a lot of sense 
right now. This is all related to pointers and memory allocation, which will be 
covered in a different tutorial.

For now, know that you can either explicitly specify the size (like 
`stack_mat`) or you can have dynamic sizes (like `heap_mat`). Eigen's 
documentation says that there is a huge performance boost using fixed size 
matrices when the size is roughly less than 16, so try to use fixed sizes for
smaller matrices and vectors. Eigen also specifies that after roughly a size of 
32, the performance boost of using fixed sizes becomes negligible. I will also 
note that reshaping memory is an expensive operation, so even when you do use 
dynamic sizes for large matrices and vectors, avoid reshaping them when you 
can (and this is the case with any dynamic memory not just Eigen matrices). 
Also, for large matrices, Eigen's documentation says dynamic matrices can be 
more aggressive trying to vectorize the operation (although their 
[page](https://eigen.tuxfamily.org/dox/TopicVectorization.html) that 
supposedly talks about their vectorization is empty :/ ...).

That was quite a bit of information not necessarily related to Eigen directly, 
but I figured someone reading this might have wondered the difference between 
the 2 ways to create an Eigen `Matrix`. Now that we're past that, let's look at 
some convenient typedefs Eigen has provided us:
```cpp
Eigen::Matrix3d a; // 3x3 matrix of doubles
Eigen::Matrix2i b; // 2x2 matrix of ints
Eigen::Matrix4f c; // 4x4 matrix of floats
Eigen::MatrixXd d(2,5); // 2x5 matrix of doubles (dynamic memory)
Eigen::Vector4d x; // 4x1 matrix of doubles
Eigen::VectorXf y(30); // 30x1 matrix of floats (dynamic memory)
```

For fixed sized matrices you can use `Matrix#t` or `Vector#t` (where # is a 
number up to 4, and t is the type) rather than typing `Matrix<t,#,#>`. For 
dynamic sized matrices you can use `MatrixXt` or `VectorXt` (where t is the 
type again) rather than typing `Matrix<t,Dynamic,Dynamic>` or 
`Matrix<t,Dynamic,1>`. If you want a row vector instead, similar rules apply 
except with `RowVector#t`.

