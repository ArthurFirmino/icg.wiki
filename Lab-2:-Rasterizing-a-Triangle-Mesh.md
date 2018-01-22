# Lab 2: Rasterizing a Triangle Mesh

In this lab, you will learn how to render a triangle mesh using rasterization, which is the method used by modern GPUs to render complex scenes in real time.

## Getting set up

**Important Note:** If you clone the repository using git from the command line, use `git clone --recursive https://github.com/arthurfirmino/icg.git` to correctly download all dependencies.

Ensure you have cloned or downloaded the latest version of the icg repository. Open the `CMakeLists.txt` file that is in the **ROOT** of this repository (not one of the ones in the sub-folders) as a project in QT Creator.

If no files appear under the "icg" project in the sidebar, make sure that QT Creator has been configured with the location of CMake by checking if there is an entry under Projects -> Manage Kits -> CMake with the value `/usr/local/bin/cmake`. Please ask for assistance if you can't successfully build and run the provided code.

## Starter Code

You are provided with skeleton code in `icg/rasterize/main.cpp` that you can fill in to complete this exercise. 

This code loads a mesh from a file and projects each vertex in each triangle into image space. Your task is to rasterize each triangle into the image, using the interpolated normal vectors to compute a lighting value for each pixel.

You should only need to complete the TODO items in the code to complete the exercise.

## Barycentric Coordinates

Rasterization makes use of a coordinate system called barycentric coordinates where a position on a plane is represented as a linear combination of three points (a triangle). You can calculate the barycentric coordinate C1 of point P that corresponds to point V1 on the triangle (V1, V2, V3) as the ratio of the area of triangle (P, V2, V3) to the area of (V1, V2, V3).

Once these coordinates are calculated, they can be used as weights to interpolate vertex properties. For example the normal vector at point P would be interpolated as C1 * N1 + C2 * N2 + C3 * N3. Note: in the case of normal vectors, the result of the interpolation is not guaranteed to be unit length, so should be re-normalized.

For more information on barycentric coordinates see the course notes or this [Wikipedia page](https://en.wikipedia.org/wiki/Barycentric_coordinate_system#Barycentric_coordinates_on_triangles).

## The Rasterization Algorithm

Rasterization makes use of the fact that the three barycentric coordinates of a point sum to one only when the point is inside the triangle. The resulting algorithm is simple: for each pixel and each triangle, calculate the barycentric coordinates of the current pixel for the current triangle, and test whether they sum to one. If they do, the pixel is covered by the triangle.

This also makes shading easy, as any property of the vertices (position, normal, colour, etc.) can be smoothly interpolated to determine the value of that property at the part of the triangle under a given pixel (a *fragment*).
