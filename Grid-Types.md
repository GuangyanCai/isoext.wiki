# Grid Types

`isoext` provides two types of grids for sampling volumetric data:

- `UniformGrid`: A regular grid that uniformly samples a volume with specified resolution. Provides efficient sampling for regular grid structures.

- `SparseGrid`: An adaptive grid that only stores active cells. Provides memory efficiency for sparse volumes by only allocating storage for cells that contain relevant data.

## UniformGrid Parameters

- `shape` (*list[int]*) - Array of 3 integers [X, Y, Z] specifying grid resolution in x,y,z dimensions
- `aabb_min` (*list[float], optional*) - Array of 3 floats [X_min, Y_min, Z_min] specifying minimum bounds. Default: [-1,-1,-1]
- `aabb_max` (*list[float], optional*) - Array of 3 floats [X_max, Y_max, Z_max] specifying maximum bounds. Default: [1,1,1]
- `default_value` (*float, optional*) - Float value for uninitialized cells. Default: max float

### UniformGrid Methods

- `get_points()` - Returns grid point positions as tensor of shape [X, Y, Z, 3]
- `get_values()` - Returns sampled values at grid points, with shape [X, Y, Z]
- `set_values(values)` - Sets values at grid points, with shape [X, Y, Z]

## SparseGrid Parameters

- `shape` (*list[int]*) - Array of 3 integers [X, Y, Z] specifying grid resolution in x,y,z dimensions
- `aabb_min` (*list[float], optional*) - Array of 3 floats [X_min, Y_min, Z_min] specifying minimum bounds. Default: [-1,-1,-1]
- `aabb_max` (*list[float], optional*) - Array of 3 floats [X_max, Y_max, Z_max] specifying maximum bounds. Default: [1,1,1]
- `default_value` (*float, optional*) - Float value for uninitialized cells. Default: max float

### SparseGrid Methods

- `get_points()` - Returns grid point positions as tensor of shape [N, 8, 3]. Returns *Tensor* of type *float32*
- `get_values()` - Returns sampled values at grid points, with shape [N, 8]. Returns *Tensor* of type *float32* 
- `set_values(values)` - Sets values at grid points, with shape [N, 8]. Returns *None*
- `add_cells(indices)` - Activates cells at given indices, with shape [N]. Returns *None*
- `remove_cells(indices)` - Deactivates cells at given indices, with shape [N]. Returns *None*
- `get_cell_indices()` - Returns indices of active cells, with shape [N]. Returns *Tensor*
- `get_potential_cell_indices(chunk_size)` - Returns potential cell indices in chunks. Returns *List[Tensor]*
- `get_points_by_cell_indices(indices)` - Returns points for given cell indices, with shape [N, 8, 3]. Returns *Tensor* of type *float32*
- `filter_cell_indices(indices, values, level)` - Filters out empty cells based on values. Returns *Tensor* of type *int32*
