##Overview

Support Vector Machines (SVM) classifies data by finding the best hyperplane that separates all data points of one class from those of the other class. Generally, the best hyperplane for an SVM, means the one with the largest margin between the two classes. The margin (often represented by epsilon), is determined by the support vectors, which are the closest data points to the hyperplane, and tangent on the line parallel to the hyperplane, at epsilon distance. Therefore, the margin means the maximal width, parallel to the hyperplane, that contains no interior data points.

Today, support vector machines are used to model complex, real-world problems such as text and image classification, hand-writing recognition, and bioinformatics (or biosequence) analysis.

**Note:** when the dimensional space is n, the hyperplane is n-1 dimensions. For a trivial example, given a line, pick any point.  The chosen point divides the line into two parts.  Now, in a two-dimensional plane, pick any line. The chosen line divides the plane into two parts.