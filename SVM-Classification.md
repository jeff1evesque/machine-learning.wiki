##Overview

Support Vector Machines (SVM) classifies data by finding the best hyperplane that separates all data points of one class from those of the other class. Generally, the best hyperplane for an SVM, means the one with the largest margin between the two classes. The margin (often represented by epsilon), is determined by the support vectors, which are the closest data points to the hyperplane, and tangent on the line parallel to the hyperplane, at epsilon distance. Therefore, the margin means the maximal width, parallel to the hyperplane, that contains no interior data points.

Today, support vector machines are used to model complex, real-world problems such as text and image classification, hand-writing recognition, and bioinformatics (or biosequence) analysis.

**Note:** when the dimensional space is n, the hyperplane is n-1 dimensions. For a trivial example, given a line, pick any point.  The chosen point divides the line into two parts.  Now, in a two-dimensional plane, pick any line. The chosen line divides the plane into two parts.

###Inseparable Data

Though, many times a supplied data is assumed to be separable with a hyperplane, there are many cases where it is not separable.  For example, consider a circle in a two-dimensional space, with dots on along the perimeter, with alternative colors (red, blue).  There are no separating hyperplanes (in two-dimension), that can separate the dots.

Now, consider another (simpler) inseparable example, a one-dimensional line with alternating dots (red, blue).  By definition, a one-dimensional hyperplane cannot be used for a one-dimensional space.  However, if the line is projected to a two dimensional space, f: x -> (x, x^2), a hyperplane (any arbitrary line) can be determined.  Therefore, the projected space (higher dimension) can be used by the support vector machine, to determine a separating plane.  The function (f) responsible for the transformation is called the kernel function.