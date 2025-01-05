# Dual Contouring

Dual Contouring is a powerful isosurface extraction algorithm introduced by Tao Ju et al. in their 2002 SIGGRAPH paper ["Dual Contouring of Hermite Data"](https://dl.acm.org/doi/10.1145/566654.566586). Unlike Marching Cubes which places vertices at edge intersections, Dual Contouring computes optimal vertex positions within each grid cell by minimizing a quadratic error function (QEF) that considers both intersection points and surface normals. This approach allows Dual Contouring to better preserve sharp features while producing high-quality triangulated surfaces.

## Parameters

- `grid` (*isoext.Grid*) - The grid containing the scalar field values. Can be either `isoext.UniformGrid` or `isoext.SparseGrid`.
- `its` (*isoext.Intersection*) - Intersection points and normals for the isosurface
- `level` (*float, optional*) - The isovalue to extract. Default: 0.0
- `reg` (*float, optional*) - Regularization parameter for QEF solving. Default: 1e-2
- `svd_tol` (*float, optional*) - SVD tolerance for QEF solving. Default: 1e-6

## Returns

- `tuple[Tensor, Tensor]` - A tuple containing:
  - `vertices`: Tensor of shape (num_vertices, 3) containing vertex positions
  - `faces`: Tensor of shape (num_faces, 3) containing triangular faces as vertex indices
