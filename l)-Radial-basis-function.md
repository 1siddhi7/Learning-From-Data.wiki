A radial basis function (RBF) is a real-valued function  whose value depends only on the distance from the origin, so that f(x) = f(||x||); or alternatively on the distance from some other point c, called a center, so that f(x,c) = f(||x-c||).

In the basic RBF model, each point of the dataset influences hypotheses h(x) based on its distance from point x.

**Standard form of RBF model:**

h(x) =  &sum;<sup>N</sup><sub>n=1</sub> w<sub>n</sub>exp(-&gamma;||x - x<sub>n</sub>||<sup>2</sup>)

Here, N = total number of points in the dataset

![decision_boundary](https://github.com/1siddhi7/Learning-From-Data/blob/master/rbf/decision_boundary_kcenters.png)