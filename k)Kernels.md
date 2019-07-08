SVM is used for classification of linearly separable data (soft-margin SVM can handle some noise in the data too).

But, for classification of data that is not linearly separable, we can transform the data into some other space where it is linearly separable. We know that for getting weights for SVM, we need to solve for alpha parameters using quadratic programming. Transforming all the input vectors into the new space and then solving the quadratic programming problem can be a tedious task...But this is where kernel trick comes in picture; it turns out that for classification (using SVM) in transformed space, we don't need to transform each and every vector - we just need to calculate the inner product between each pair of vectors in the transformed space.  

Kernel is simply a function that takes 2 vectors in the original space and gives the inner product between them in the transformed space.

Some popularly used kernels are:<br/>
1.)RBF kernel (where we transform the vectors into an infinite-dimensional space!!)<br/>
2.)polynomial kernel

I have applied SVM model (with rbf kernel) to predict India/non-India from (x, y) location of pixel in [this](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/india_map.jpeg) image downloaded from Wikipedia. As dataset, I have used [india_map.npy](https://github.com/1siddhi7/Learning-From-Data/blob/master/Bias-variance%20tradeoff/india_map.npy) file created from the above mentioned image. [Here](https://github.com/1siddhi7/Learning-From-Data/blob/master/Kernels/kernel.py) is the python implementation of the same.

Out of a total of 293000 data points, by just using 30000 examples for training, I was able to get an accuracy score of 0.98 in the full dataset. 

I have plotted a decision boundary after training the above mentioned model; for each point in the dataset, if the model predicts +1 (i.e., in India), I marked that point green and if the model predicts -1, I marked that point red.<br/>
The below plot shows that SVM with rbf kernel performs very good classification for this data.

![decision_boundary](https://github.com/1siddhi7/Learning-From-Data/blob/master/Kernels/decision_boundary.png) 

I had also tried to use polynomial kernel to perform this classification but couldn't get satisfactory result.
After twisting and tweaking the parameters, I got maximum accuracy score of about 0.71 (but a decision boundary which was completely red, making it highly unsatisfactory). Also, the program with polynomial kernel took a long time to execute as compared to rbf. 
