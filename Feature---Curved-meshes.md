## Feature - Curved meshes

`t8code` has the functionality to read in a mesh file along with the CAD file used to generate the mesh. With this parallel read-in, we can generate curved adaptive meshes, as we call them. The curved adaptive meshes then are refined along the original CAD geometry. This is shown in the following figure.

You will find the code to this example in the `tutorials/features/t8_features_curved_meshes.cxx` file and it creates the executable `tutorials/features/t8_features_curved_meshes`.

### Requirements

To use this feature, we have to fulfill some requirements:  
1. `t8code` has to be linked to [`OpenCASCADE`](https://dev.opencascade.org/doc/overview/html/index.html). This is done via the CMake option `-DT8CODE_ENABLE_OCC=ON`.  
2. The used mesh has to be written in the [`Gmsh`'s `.msh` 4.X format](https://gmsh.info/doc/texinfo/gmsh.html#MSH-file-format). Moreover, the parametric export option from `Gmsh` has to be enabled.  
3. The CAD file has to be written in [`OpenCASCADE`'s `.brep` format](https://dev.opencascade.org/doc/overview/html/specification__brep_format.html).
4. The `OpenCASCADE` version of `Gmsh` (Help button in the `Gmsh` GUI) must not be higher than the `OpenCASCADE` version `t8code` is linked to. Ideally, they use the same version.

### Generating a CAD geometry and mesh

Generally, we can use every Software, which supports the `.brep` file format: [`FreeCAD`](https://www.freecadweb.org/), [`Gmsh`](https://gmsh.info), [`TiGL`](https://dlr-sc.github.io/tigl/) (all based on `OpenCASCADE`) to name a few. But we can also use `OpenCASCADE` itself.
  
Note: _If you are using `Gmsh` for the generation of geometries, make sure to export the CAD geometry into a `.brep` file and import it again before meshing. `Gmsh` has an internal geometry indexing system based on the order of geometry generation. In the resulting `.brep` file, the geometries have different indices than in `Gmsh` itself. This can result in different `.msh` files in which the mesh nodes are attributed to the wrong geometries. By reloading the `.brep` file into `Gmsh`, `Gmsh` adapts the indexing of the `.brep` file._  

Henceforth, we are going to generate a CAD geometry and mesh with `Gmsh`. For this, we use the scripting language `.geo` from `Gmsh`. We provide scripts for 2D meshes (`tri`, `quad`, `hybrid_2d`) and 3D meshes (`tet`, `hex`) of this example, but for now, we will take a look at the 3D tetrahedral version: If we take a look at the `t8_features_curved_meshes_generate_cmesh_tet.geo` file in the tutorials directory, we can see how the CAD file and mesh are created.  
You can execute this script with `gmsh t8_features_curved_meshes_generate_cmesh_<elem_type>.geo` which will generate the files `airfoil_windtunnel_<elem_type>.brep` and `airfoil_windtunnel_<elem_type>.msh`.
Note, that the `.brep` file is reloaded before the meshing, as discussed before.  
The following figure shows the CAD geometry (left) and the tetrahedral mesh (right) of a NACA 6412 airfoil in a wind tunnel.
<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_tet_brep.png" width="46%">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_tet_mesh.png" width="46%">
</p>

### Generating a curved mesh

Now we can generate our curved, adaptive mesh. For this, we build our `cmesh` from the `.msh` and `.brep` files.
```C++
/* Read in the mesh from the msh file and the geometry from the brep file */
t8_cmesh_init (&cmesh);
t8_cmesh_from_msh_file (&cmesh, fp.c_str (), 0, sc_MPI_COMM_WORLD, dim, 0, cad);
/* Construct a forest from the cmesh */
forest = t8_forest_new_uniform (cmesh, t8_scheme_new_default (), level, 0, comm);
```
Note, that we use the same `msh` file reader as usual. Hence, we only have to provide one file prefix and therefore the mesh and CAD files have to have the same file prefix. The last argument decides whether the CAD geometry is used. If it is false, the `.brep` file is ignored and the trees get a linear geometry.  
After the import, we can handle the `cmesh` like normal, just the partitioning of the curved `cmesh` is not yet implemented. In this case, we create a new uniform forest and refine it by letting a plane move through the mesh and refining every element in a certain proximity to it.

### Moving plane refinement

Usage: _To execute the tutorial, the path to the files (without file ending) is provided with `-f` and the dimension of the mesh with `-d`. A uniform refinement level can be defined with `-l` and the additional refinement level near the plane with `-r`. The starting and end point of the plane can be set with `-x` and `-X`, the thickness of the refined band with `-t` and the number of time steps with `-n`. With a single time step, the plane stays at its starting point. This refinement scheme works with the linear and curved geometry. By default, the linear geometry is used, but the curved one can be activated with `-o`._

For example, the 3D tetrahedral mesh generated above can be refined along a curved geometry with
```
./t8_features_curved_meshes -f airfoil_windtunnel_tetrahedra -d 3 -o
```
The following figure shows the result of a single time step with the plane at the leading edge of the airfoil (`-n 1 -x 0.1 -r 3`), viewed from the same perspective as the mesh above.
<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_tet_output.png" width="70%">
</p>

In the adapt callback (`t8_curved_adapt_callback`), we move a plane through the mesh and refine all elements, whose centroids are in a certain proximity. We do this by looking at the x-coordinate of each centroid and by calculating its distance to the plane's x-coordinate. If the distance is under the user-defined threshold and the element's level is below the maximum refinement level, it gets refined. Otherwise, if the element's centroid is too far away and the level is above the minimum refinement level, the element gets coarsened.  
After each time step, the forest is written to `curved_plane_adapted_forest_<fileprefix>_<step>` or `linear_plane_adapted_forest_<fileprefix>_<step>`, depending on the used geometry. Running the tutorial once with and once without `-o` lets you compare the linear and the curved mesh.

### Exporting curved meshes

To visualize the curved meshes, we have to link `t8code` against `VTK` with the `-DT8CODE_ENABLE_VTK=ON` CMake option. The inbuilt `VTK` writer is not able to export the curvature of elements.  
With a `VTK`-linked `t8code`, we can enable the curved flag of the `t8_forest_write_vtk_ext` function to export curved elements.  
After loading the mesh into `ParaView`, we can set the `Nonlinear Subdivision Level` in the advanced properties of the loaded files to a value bigger than 0 to see the curvature in the mesh.

### The 2D case

The same tutorial can also be used with 2D meshes. To do this, use one of the provided `t8_features_curved_meshes_generate_cmesh_tri.geo`, `t8_features_curved_meshes_generate_cmesh_quad.geo` or `t8_features_curved_meshes_generate_cmesh_hybrid_2d.geo` scripts to generate the 2D `brep` and `msh` files and use the CLI option `-d 2`.  
The hybrid mesh consists of a layer of quadrilaterals (orange) around the airfoil and triangles (blue) in the rest of the domain. `t8code` handles both element types in the same forest.
<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_hybrid_brep.png" width="46%">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_hybrid_mesh.png" width="46%">
</p>

The close-up of the leading edge shows why curving is necessary: The mesh from the `.msh` file is linear, so its element edges are straight lines between the mesh nodes, while the airfoil (blue line) is curved. With the `-o` option, `t8code` evaluates the CAD geometry and moves the element boundaries onto the airfoil.
<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_hybrid_mesh_zoom.png" width="70%">
</p>

To run the tutorial on the hybrid mesh with the plane at the leading edge, use
```
./t8_features_curved_meshes -f airfoil_windtunnel_hybrid_2d -d 2 -n 1 -x 0.1 -r 3 -o
```
Both element types are refined in the band around the plane:
<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_hybrid_output.png" width="70%">
</p>

The close-ups below show the same section as above, once for the linear geometry (without `-o`, left) and once for the curved geometry (with `-o`, right). With the linear geometry, the refined elements keep the straight edges of the input mesh, so the airfoil (blue line) still cuts through the elements. With the curved geometry, the elements follow the airfoil, and this also holds for all elements created by the refinement.
<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_hybrid_output_zoom_linear.png" width="46%">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/feature_curved_meshes_hybrid_output_zoom_curved.png" width="46%">
</p>
