# Part 1: Generating Perlin Noise

In this lab, you will implement CPU-based generation of static Perlin noise. The resulting noise image may be used as a heightmap to create somewhat realistic terrain. Although Fractional Brownian Motion and its variations do a better job, they do make use of Perlin Noise.

For this exercise you will add to the code in the `noise_and_normals` subfolder, in particular the 'noise.h' file.

You are provided with code that will set up the random gradients and distance vectors for calculating the noise value. Your task is to perform the necessary dot-products and bi-linear interpolation as described [here](http://flafla2.github.io/2014/08/09/perlinnoise.html) to complete the computation.

The solution to this lab can be used as part of your Assignment 4.

# Part 2: Per Pixel Normals from Height Maps

The diffuse and specular terms in the Phong Shading Model require the world-space normal vector of your surface at a pixel. For your terrain in Assignment 4, which is distorted dynamically in the vertex shader, you will need to calculate this value from the height map. You can numerically evaluate the u or v slope of the height map by sampling it at a one pixel offset and taking the difference. A convenient shader function for reading textures with integer pixel offsets is `textureOffset()`:

    textureOffset(height_map, uv, ivec2(0,1)) // this reads the texture at position uv plus one pixel in the v direction

Once you have the slope, you can construct a vector perpendicular to the terrain at the point of interest, which is the normal vector needed for Phong lighting.