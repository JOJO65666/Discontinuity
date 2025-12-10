This code corresponds to the paper titled "Rock Mass Discontinuity Trace Mapping Using a Voxel-Based Morphology-Topology Framework", published in the journal International Journal of Rock Mechanics and Mining Sciences. The paper presents a method for extracting discontinuity trace from 3D point clouds, which is based on a voxel-based framework integrating morphological and topological operations.

The code is structured into three main parts, corresponding to the three core steps described in the paper:

1.Normal Vector Estimation: This part, implemented in the 'Normals' module, calculates point normals based on the Robust Randomized Hough Transform (RRHT);
2.Trace Point Clouds Capture: This part, implemented in the 'Trace points' module, separates trace points from planar points by analyzing the normals neighborhood deviation computed in the first step;
3.Voxel Skeletonization and Path Vector Extraction: After encoding the spatial positions of trace points into a voxel grid, this part first enhances voxel connectivity using morphological operations and then extracts the skeletonized centerline using topological analysis, which implemented in the 'Voxel-based'.