A single element can be accessed using `(r,c)` with the row and column as 
arguments. You can read the value or assign the value:
```cpp
Eigen::Matrix3d I = Eigen::Matrix3d::Identity();
I(2,2) = 3;
double val = I(0,1);
```

There are several methods you can use as well (see documentation for more 
detail):
```cpp
Eigen::Matrix3d I = Eigen::Matrix3d::Identity();
I.row(0) << 1,2,3;
I.col(2) << 3,2,1;
I.diagonal() << 9,9,9;
I.block<2,2>(0,0) << 1,1, 2,2; // takes a 2x2 block starting at (0,0)
I.bottomRightCorner<2,3>() << 1,2,3, 4,5,6; // takes 2x3 block at bottom right
```

These are a few operations to give you an idea. Others exist like `topRows()`, 
`bottomRows()`, `leftCols()`, `topRightCorner()`, etc. The syntax is slightly 
different for dynamic matrices, so be sure to look it up. Also, vectors have a 
few of their own special methods like `head()`, `tail()`, and `segment()` which 
are used to access segments of the vector at the beginning, end, or anywhere in 
between. If you ever ask yourself "I wonder if Eigen can do this...", just 
search online and they probably already have a function for it!

