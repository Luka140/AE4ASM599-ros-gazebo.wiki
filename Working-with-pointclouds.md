WORK IN PROGRESS 

## Manipulating pointclouds
A computationally efficient way to manipulate pointclouds is using batched matrix multiplications. A simple tool for this is `np.einsum`. For example, we have a pointcloud loaded into a NumPy array with dimensions (B,D), where B is the number of points in the cloud, and D is the dimensionality of a single point. If we want to perform a coordinate transformation using a (3x3) rotation matrix and size (3) translation array, the transformation can be performed using the following line:
```
transformed_pointcloud = np.einsum("bi, ij -> bj", pointcloud, rotation_matrix.T) + translation
```
The line "bi, ij -> bj" indicates the dimensions of the matrices, where "b" is the batch dimension and the other indicate the size of the rotation matrix and dimensionality of the pointcloud. 