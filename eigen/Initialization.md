Let's move on to adding data into a matrix. There is a constructor option for 
fixed sized vectors up to size 4:
```cpp
Eigen::Vector2d a{5.0, 6.0};
Eigen::Vector3d b{5.0, 6.0, 7.0};
Eigen::Vector4d c{5.0, 6.0, 7.0, 8.0};
```

The more general option uses the `<<` operator to initialize:
```cpp
Eigen::Matrix3i mat;
mat << 1,2,3, 
       4,5,6, 
       7,8,9;

Eigen::Matrix2d A;
A << 4,3, 2,1;

Eigen::Vector3d x;
x << 1,2,3;

Eigen::VectorXd z(12);
z << x, 2*x, x+x, x/4.0;
```

The `<<` operator can be used for any size `Matrix` where you just give it a 
comma separated list of numbers (they can all be on the same line or you can 
break it out into multiple lines). If you provide an incorrect amount of 
numbers I believe it builds just fine, but then throws a runtime error. As seen 
in the last example above, you can also use `Matrix` objects with the `<<` 
operator to initialize (as long as the sizes line up).

Eigen initializes the matrix by row by row as it reads the comma separated list
of numbers, so that is similar to numpy. Although, numpy arrays are created
using lists of rows while Eigen does not require the same separation because
the shape of the matrix is already known. For readability, I either separate 
rows with new lines or else with a space between the rows of data (shown in the
first 2 examples above). Even though it might seem like the data is stored in 
row-major format (a continous block of memory that order by rows of data), 
Eigen actually defaults to storing memory in column-major format. This is 
different than numpy, so don't let it trick you if you ever try accesing memory
at a low level (or even in a debug window the values are listed column by 
column). I think the only reason Eigen initialized matrices row by row is for
code readability, otherwise it would look like you were creating the transpose
of the matrix.

There are also a few other convenient initialization methods:
```cpp
Eigen::Matrix4d a;
a.setZero(); // set everything to 0
a.setOnes(); // set everything to 1
a.setConstant(3.5); // set everything to 3.5
a.setRandom(); // set everything randomly between -1 and 1

Eigen::Matrix3d b = Eigen::Matrix3d::Zero();
Eigen::Matrix3d c = Eigen::Matrix3d::Identity();
Eigen::Matrix<int,10,10> I;
I.setZero(); // set everything to zero
I.diagonal().setOnes(); // set diagonal to ones
```

There are very similar options for dynamic sizes, except you have to specify 
the size in the function calls. There are too many methods that can be used to 
show here. Look at Eigen's documentation for more information.

