## Point cloud data loading
Point clouds are often represented as NumPy arrays. For a cloud of two points, this is stored as
```
[[x1, y1, z1],
 [x2, y2, z2]]
```
However, [PointCloud2 messages](https://docs.ros.org/en/ros2_packages/rolling/api/sensor_msgs/interfaces/msg/PointCloud2.html) store the data in a one-dimensional byte array. The data from the NumPy (N,D) array can be converted to bytes and stored in the point cloud message by using:
```
pointcloud.data = pointcloud_array.flatten().tobytes()
```
To retrieve the (N,D) array again from a message use:
```
pointcloud_array = np.frombuffer(pointcloud.data, dtype=np.float32).reshape(N, D)
```
To see how a PointCloud2 message can be created in more detail, see `create_unstructured_pointcloud` in [utils.py](https://github.com/Luka140/AE4ASM599-ros-gazebo/blob/3d_reconstruction/src/image2map/image2map/utils.py).


## Packages for point cloud manipulation
[Open3D](https://www.open3d.org/) is a package available for Python that deals with 3D data manipulation. It has a [Pointcloud](https://www.open3d.org/docs/release/python_api/open3d.geometry.PointCloud.html) class, with methods for transformation, downsampling and more. 

Another (more) popular library for this is [Point Cloud Library](https://pointclouds.org/), but it is mainly aimed at C++. There is a Python API available but it can be cumbersome to get working.

## Manipulating point clouds without additional packages
Using batched matrix multiplications in NumPy is a computationally efficient way to manipulate pointclouds. While Open3D also has methods to transform pointclouds, it can take a relatively large amount of time to load them into the Open3D Pointcloud class if only simple manipulations need to be performed in a function that may be called at a high rate. A simple tool for batched matrix multiplications is [np.einsum](https://numpy.org/doc/stable/reference/generated/numpy.einsum.html). For example, we have a point cloud loaded into a NumPy array with dimensions (B,D), where B is the number of points in the cloud, and D is the dimensionality of a single point. If we want to perform a coordinate transformation using a (3x3) rotation matrix and size (3) translation array, the transformation can be performed using the following line:
```
transformed_pointcloud = np.einsum("bi, ij -> bj", pointcloud, rotation_matrix.T) + translation
```
The line "bi, ij -> bj" indicates the dimensions of the matrices, where "b" is the batch dimension and the others indicate the size of the rotation matrix and dimensionality of the point cloud. 

