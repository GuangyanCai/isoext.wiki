# Marching Cubes

Marching Cubes is a classic algorithm for extracting isosurfaces from volumetric data. `isoext` provides two variants of the algorithm:

- `lorensen`: The original marching cubes algorithm from [Marching cubes: A high resolution 3D surface construction algorithm](https://dl.acm.org/doi/10.1145/37402.37422). This version uses both rotation and reflection to transform the marching cubes cases, which can result in ambiguities leading to holes and cracks.

- `nagae`: An improved version from [Surface construction and contour generation from volume data](https://doi.org/10.1117/12.154567) that only uses rotation to transform the cases. This modification removes the ambiguities and produces closed surfaces.

## Parameters

- `grid` (*isoext.Grid*) - The grid containing the scalar field values. Can be either `isoext.UniformGrid` or `isoext.SparseGrid`.
- `level` (*float, optional*) - The isovalue to extract. Default: 0.0
- `method` (*str, optional*) - The method to use for marching cubes. Must be either `"nagae"` or `"lorensen"`. Default: `"nagae"`

## Returns

- `tuple[Tensor, Tensor]` - A tuple containing:
  - `vertices`: Tensor of shape (num_vertices, 3) containing vertex positions
  - `faces`: Tensor of shape (num_faces, 3) containing triangular faces as vertex indices
  - Returns `None` if no vertices or faces are generated

# Marching Cubes Table Generator
You can find the generator in `luts/gen_mc_lut.py`. Available methods are in `luts/mc_methods`. For example, to generate the table for `lorensen`, run:

```bash
cd luts
python gen_mc_lut.py mc_methods/lorensen.json output
```
This will generate the luts and as well as the meshes of all the cases inside the `output/lorensen` folder.

For the cube annotation, refer to the script documentation in `luts/gen_mc_lut.py`. The cases are indexed in binary format, where the ith bit indicates the ith vertex is below the isosurface if it is 1 and vice versa.