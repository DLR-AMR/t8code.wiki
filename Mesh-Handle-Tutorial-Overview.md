## t8code Mesh Handle 
The mesh handle code works as an interface for t8code to convey the structure of an unstructured mesh instead of the complicated forest structure. This should help to simplify the usage for the user. The mesh handle works only as an interface, the underlying functionality and storage uses efficient `t8code` functionality.
We decided to develop the mesh handle part of `t8code`, because, while the tree structure of` t8code` may be much faster and more efficient in general, it is also a lot more complex to understand than generic unstructured meshes. This interface bridges the gap between widely adopted unstructured mesh workflows and high-performance tree-based Adaptive Mesh Refinement (AMR). It allows users to leverage the efficiency and scalability of `t8code`’s underlying “forest-of-trees” structure while remaining within a familiar programming paradigm. 
The idea is, that the mesh handle integrates seamless into your existing solvers with little changes. We provide an iterable, unstructured-like data structure. It combines the intuitive usability and flexibility of standard meshes with the performant, dynamic refinement capabilities of `t8code`.

### Library Structure
Please note: the mesh handle has its own library. If you want to use it, turn the option `T8CODE_BUILD_MESH_HANDLE` to `ON` and link against the target `T8_MESH_HANDLE` in addition to the usual t8code target please.
The mesh_handle library is structured as follows
* `mesh.hxx` defines the mesh of the handle. This is the central file of the mesh handle.
* `element.hxx` defines mesh elements and contains the most used functions like getters for shape, volume or diameter. 
* `mesh_handle.hxx` is a convenience header for the mesh_handle. Include this next to t8.h for most of the basic t8code mesh_handle functionality. 
* `constructor_wrappers.hxx` allows to construct a mesh handle mesh directly with a `cmesh` instead of a forest
* `mesh_io.hxx` allows to output results in vtk format. 
*  Competences are files that define additional features of an element to access additional data, including:
   * `Element data` used to save, export and work with element data of a custom type, for example pressure or velocity
   * `Cache competences` used to cut down runtime at the expense of storage space. Explained in more detail below 
   * Helper for discontinuous Galerkin methods
*  `competence_pack.hxx` predefines some basic competence packs but also the ability to create custom competence packs. 

### The Concept: Forest to Unstructured Mesh
The mesh handle interface provides an unstructured mesh abstraction on top of a `t8code` forest. The mesh handle should be just as easy to use as an unstructured mesh data structure. Internally, all operations are translated to the corresponding efficient forest operations. 
Typical Operations needed by many users include
* Iterating over cells
* Accessing neighboring cells
* Querying faces, edges and vertices

While `t8code` already provides these operations through its forest-based structures, its hierarchical approach requires users to interact with elements in a fundamentally different way compared to the standard workflows of conventional meshes. 
When using the mesh handle interface, you can access mostly the same functionality with very similar function names. For example, if you would like to use the balancing function on a forest, you would have to write:
```C
t8_forest_set_balance(forest, set_from, 0);
```
When using the interface, this simply becomes:
```C
mesh->set_balance();
```
For a deeper look into which functions are available for the interface, look into the documentation, the file `mesh.hxx` for all mesh-regarding functionality, the file `element.hxx` for all element-regarding functionality or the competence files. 
### Use Case: Caching
Another crude part of mesh handle is caching. Caching is the process of temporarily storing copies of frequently accessed data in an easy-to-access storage layer. This allows for faster computation and overall, a more efficient use, at the expense of storage capacity. The mesh handle allows to cache element information instead of calculating them for some functionality. This includes things like its vertex coordinates, centroid and neighbor elements.
To use caching, you need to add the corresponding competences to your mesh. You can either use the competence pack `all_cache_element_competences` to cache all element information available or define your own competence selecting only the values you want to cache.  You can also write your own competence. This is explained in more detail in the mesh_handle tutorials in step A. Please note, that you cache for faster computation times but on the expense of storage capacity. 
Once you turned on the caching for your desired values, the corresponding cache gets filled automatically on the first calculation of this value. You can access the cached values exactly like your other regular values, for example, elem.get_volume() will always give you the volume, not depending on if the cache is filled or not. The only difference is as already explained, that the volume doesn’t have to be calculated again. 
### Use Case: Connectivity
One piece of information that is frequently used in solvers is the connectivity of the mesh, or the neighborhood properties of elements. As explained above, this can also be combined with the caching capabilities, cutting down the calculation and runtime, although needing more storage space. 
For the mesh handle, you can just call
```C
int face_index = 0; //Example face
auto neighbors = element.get_face_neighbors(face_index);
```
And get a vector of the neighbor elements of `element`, where you can now again access information just as the volume,… .
Internally, the interface uses `t8code`’s topology and neighbor search mechanisms to determine adjacent elements.

### Adaptive Mesh Refinement
Adapting a mesh is done via an adaption callback method. This function has to be created and given into the adaption by the user. Here you can differ whether you want to adapt with user data or without. An example for an adaption without user data could be, that every element, with a volume bigger than x gets refined. 
On the other hand, adaption with user data could be, that every element in a user set radius gets refined and everything else gets coarsened. 
As already said, during an adaption you can either
* Coarsen, meaning a family of elements gets united into one bigger one
* Refine, meaning one element gets refined into its “children”
* Do nothing, so the element stays the same

When adapting, the mesh elements and connectivity get updated automatically. 
The adaption algorithm can also be combined with other mesh-manipulative algorithms like balancing or partitioning. More information about that can be found in tutorial [step 4](https://github.com/DLR-AMR/t8code/wiki/Step-4-Partition,-Balance,-Ghost). 
Internally, adapting will still be managed by the `t8code`forest. 
More information about adapting a mesh can be found in tutorial [step 3](https://github.com/DLR-AMR/t8code/wiki/Step-3-Adapting-a-Mesh). 

### Mesh Handle Tutorials 
To provide an easy entry into working with the mesh handle, there are different tutorials to explain the core principals and most important aspects. 
While the first two tutorials ([step 0](https://github.com/DLR-AMR/t8code/wiki/Step-0---Hello-World) and [step 1](https://github.com/DLR-AMR/t8code/wiki/Step-1---Creating-a-coarse-mesh)) are the exact same as the general t8code tutorials, all of the subsequent steps differ substantially from their “general” counterpart. 
Because of that, it is advised to follow [step 0](https://github.com/DLR-AMR/t8code/wiki/Step-0---Hello-World) and [step 1](https://github.com/DLR-AMR/t8code/wiki/Step-1---Creating-a-coarse-mesh) of the general t8code tutorials and then switch over to [step 2](https://github.com/DLR-AMR/t8code/wiki/Step-2---Creating-a-uniform-mesh) of the mesh handle tutorials and continue there. 
Currently these tutorials are available:
| Step | Topic |
| ------ |------------------------------------------|
| [Step 2](https://github.com/DLR-AMR/t8code/wiki/Step-2---Creating-a-uniform-mesh) | Creating a uniform mesh from a cmesh          |
| [Step 3](https://github.com/DLR-AMR/t8code/wiki/Step-3-Adapting-a-Mesh) | Adapting a mesh with callback functions       |
| [Step 4](https://github.com/DLR-AMR/t8code/wiki/Step-4-Partition,-Balance,-Ghost) | Partition, balance and ghost algorithms       |
| [Step 5](https://github.com/DLR-AMR/t8code/wiki/Step-5-Store-Element-Data-with-Mesh-Handle) | Storing, accessing and exporting element data |
| [Step 7](https://github.com/DLR-AMR/t8code/wiki/Step-7-Interpolating-with-the-Mesh-Handle) | Interpolating user defined element data |
| [Step A](https://github.com/DLR-AMR/t8code/wiki/Step-A-Mesh-Competences) | Mesh handle competences and competence packs |

(Please note that we left out step 6 intentionally, so the numeration and topics line up with the general t8code tutorials)
