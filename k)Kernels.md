SVM is used for classification of linearly separable data (soft-margin SVM can handle some noise in the data too).

But, for classification of data that is not linearly separable, we can transform the data into some other space where it is linearly separable. We know that for getting weights for SVM, we need to solve for alpha parameters using quadratic programming. Transforming all the input vectors into the new space and then solving the quadratic programming problem can be a tedious task...But this is where kernel trick comes in picture; it turns out that for classification (using SVM) in transformed space, we don't need to transform each and every vector - we just need to calculate the inner product between each pair of vectors in the transformed space.  

Kernel is simply a function that takes 2 vectors in the original space and gives the inner product between them in the transformed space.

Some popularly used kernels are:
1.)RBF kernel (where we transform the vectors into an infinite-dimensional space!!)</br>
2.)polynomial kernel
![decision_boundary](https://github.com/1siddhi7/Learning-From-Data/blob/master/Kernels/decision_boundary.png) 