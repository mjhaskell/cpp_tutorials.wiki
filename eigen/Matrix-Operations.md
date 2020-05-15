Eigen will be a bit different than Numpy here. Eigen uses regular operators 
(+,-,\*,/) to do arithmetic, so you don't have to think about using np.dot() or 
anything like that. The dimensions do have to line up or else errors will be 
thrown. An IDE might catch some of these before you actually try to run the 
code. 
```cpp
Eigen::Matrix3d A = Eigen::Matrix3d::Identity();
Eigen::Matrix<double,3,2> B = Eigen::Matrix<double,3,2>::Random();
Eigen::Vector3d x{1,2,3};

Eigen::Matrix<double,3,2> C = 2*A.conjugate()*B + A.transpose()*B/3.0;
Eigen::Vector3d y = A.adjoint()*x + x;
```

I think for the most part things will behave how you expect; however, some 
things might not. For example, you can not add or subtract a scalar to a matrix 
or a vector. Technically, these operations don't make sense from a linear 
algebra point of view anyway, but the freedoms Numpy provides might throw you 
off for a bit until you get used to Eigen. There is one place Numpy fails where 
Eigen probably does what you would expect to happen: inner products and outer 
products of vectors. 

Coefficient-wise operations do not happen by default with 
Eigen either (again they don't really make sense in linear algebra), but Eigen 
does have methods that allow for it with things like `A.cwiseProduct(B)`. The 
shapes of the matrices/vectors will have to be the same for these types of 
operations, which is to be expected.

That's probably all I will introduce in this document. I have found it fairly 
easy to find answers to questions I had about Eigen as I was learning (and even 
now) by searching online. It might come from Eigen's documentation or places 
like Stack Overflow. Either way, answers to your questions are most likely out 
there!

