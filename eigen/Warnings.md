There is one main caution to be aware of: aliasing. To understand the issue, I 
will explain a little about Lazy Evaluation. This is when something on the left 
hand side of the `=` is being manipulated directly. So when saying `A = B+C`, 
there is no temporary object stored that equals B+C to then be copied into A 
(which is what happens normally). This is an issue if you tried to do 
`A = A.transpose()`, because A is being changed while doing the operation. This 
can cause very unexpected behavior. Eigen was designed really well, so there is 
a solution to avoid the issue! 

```cpp
A = A.transpose().eval(); // .eval() explicitly creates a temporary variable
// Eigen also provides a special function for the transpose case
A.transposeInPlace(); // this does the equivalent of A = A.transpose();

// this is how you can explicitly not create a temporary variable
// NOTE: this assumes the user knows there will not be any aliasing issues
B.noalias() = A*A; // 
```

For matrix multiplication operations, temporary values are stored. So `A = A*x` 
or even `A *= x` do not have any problems. The main functions to pay attention 
to are `transpose()` and block operations that overlap on the same matrix. See 
[here](https://eigen.tuxfamily.org/dox/group__TopicAliasing.html) for more 
information.
