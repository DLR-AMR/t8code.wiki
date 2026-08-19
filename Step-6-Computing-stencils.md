## Step 6 - Computing stencils

In this tutorial we will learn how to gather a stencil consisting of data from the current element and its face neighbors.

You will find the code to this example in the `tutorials/general/step6*` files. The executable is named `t8_step6_stencil`. 

In the last tutorials we learned how to create a forest, adapt it, pre-allocate element data arrays, activate the ghost layer and store custom data fields in .vtu files. In this tutorial we will start by performing all these operations in one go as shown in [step 5](https://github.com/DLR-AMR/t8code/wiki/Step-5---Store-element-data). Then, when we have our forest and built a data array, we gather data for the local elements of our process. Next, we exchange the data values of the ghost elements and compute a stencil from face neighbors in each element. Finally, the output of several custom data fields is written to `.vtu` files.

In terms of interacting with t8code, this step mainly builds on the functionality already detailed in the steps 3 to 5. Thus, we focus on the
new concept of accessing neighboring element data and doing computations with it by reference of simple finite difference computations.

### Computing Finite Differences from Face Neighbor Stencils

For many scientific and industrial applications the access to neighboring data of an element is a crucial feature every mesh library has to provide. The collection of the element's data and its neighbors is called a stencil. Stencils can be seen as a compact data structure which allows
for convenient and performant finite difference computations yielding numerical approximations of gradients, curvatures, curls, etc. of a data field. An exemplary visualization of a 3x3 cross stencil is shown in the figure below. The uniform grid is divided into three parallelization zones. The already introduced ghost layer (cf. [step 5](https://github.com/DLR-AMR/t8code/wiki/Step-5---Store-element-data)) of process 2 is visualized at the interface. Note that the visualization of the ghost layer is not completely correct, as the ghost layer should have a thickness of 1 (and some elements at corners can be left out).

![grafik](https://user-images.githubusercontent.com/10619309/215130819-29c92c61-9489-4ce3-b6bf-364a8467d3e8.png)

The data field in our specific case is the physical quantity "height" pinned at the midpoint of each mesh element. As an example,
we compute the schlieren and a rough measure for the curvature which we define as the norms of the central difference formulas shown in the
figure above. A code snippet doing these calculations for our uniform 2D grid might look like this:
```C++
double stencil[3][3] = {/* ... */}; /* A 3x3 matrix with arbitrary height data. */
double dx = /* ... */; /* Length of an element in x-direction. */
double dy = /* ... */; /* Length of an element in y-direction. */

/* Approximation of the first derivates in x- and y-direction. */
double xslope = 0.5*(stencil[2][1] - stencil[0][1])/dx;
double yslope = 0.5*(stencil[1][2] - stencil[1][0])/dy;

/* Approximation of the second derivates in x- and y-direction. */
double xcurve = (stencil[2][1] - 2.0*stencil[1][1] + stencil[0][1])/(dx*dx);
double ycurve = (stencil[1][2] - 2.0*stencil[1][1] + stencil[1][0])/(dy*dy);

/* Stores the results in the `element_data` array. `current_index` is the
 * position of the element in the space-filling curve. */
element_data[current_index].schlieren = sqrt(xslope*xslope + yslope*yslope);
element_data[current_index].curvature = sqrt(xcurve*xcurve + ycurve*ycurve);
```
Note, the actual implementation in the demo also accounts for adapted meshes with stencils crossing different refinement levels.
This makes the code more involved which was left out of this wiki article for the sake of clarity.

The gathering of the stencil data is described in the next section.

### Accessing Element Face Neighbors in t8code & Gathering the Data into a Stencil

t8code provides an API function to access neighboring elements at a given face.
The excerpt from `t8_forest_general.h` reads:
```C++
/** Compute the leaf face neighbors of a forest leaf element or ghost leaf.
 * \param [in]    forest  The forest.
 * \param [in]    ltreeid A local tree id (could also be a ghost tree). 0 <= \a ltreeid < num_local trees+num_ghost_trees
 * \param [in]    leaf    A leaf in tree \a ltreeid of \a forest.
 * \param [out]   pneighbor_leaves Unallocated on input. On output the neighbor
 *                        leaves are stored here.
 * \param [in]    face    The index of the face across which the face neighbors
 *                        are searched.
 * \param [out]   dual_faces On output the face id's of the neighboring elements' faces.
 * \param [out]   num_neighbors On output the number of neighbor leaves.
 * \param [out]   pelement_indices Unallocated on input. On output the element indices
 *                        of the neighbor leaves are stored here.
 *                        0, 1, ... num_local_el - 1 for local leaves and
 *                        num_local_el , ... , num_local_el + num_ghosts - 1 for ghosts.
 * \param [out]   pneigh_eclass On output the eclass of the neighbor elements.
 * \note If there are no face neighbors, then *pneighbor_leaves = NULL, num_neighbors = 0,
 * and *pelement_indices = NULL on output.
 * \note \a forest must be committed before calling this function.
 * \note If \a forest does not have a ghost layer then leaf elements at the process boundaries have 0 neighbors along the boundary face. (The function output for leaf elements then depends on the parallel partition.)
 * \note Important! This routine allocates memory which must be freed. Do it like this:
 *
 *   if (num_neighbors > 0) {
 *     T8_FREE (pneighbor_leaves);
 *     T8_FREE (pelement_indices);
 *     T8_FREE (dual_faces);
 *   }
 *
 */
void
t8_forest_leaf_face_neighbors (const t8_forest_t forest, 
                               const t8_locidx_t ltreeid, 
                               const t8_element_t *leaf,
                               const t8_element_t **pneighbor_leaves[], 
                               const int face, 
                               int *dual_faces[],
                               int *num_neighbors, 
                               t8_locidx_t **pelement_indices, 
                               t8_eclass_t *pneigh_eclass);
```
A common usage pattern of above routine can be found in the function body of
`t8_step6_compute_stencil` in the demo source file `tutorials/general/t8_step6_stencil.cxx`.

For our 2D uniform grid from above the code is as follows.
Remark: The decision, where to store the neighboring data in the stencil, is done via a switch case construct.
```C++
      /* Gather center point of the 3x3 stencil. */
      stencil[1][1] = element_data[current_index].height;
      dx[1] = element_data[current_index].dx;
      dy[1] = element_data[current_index].dy;

      /* Loop over all faces of an element. */
      int num_faces = scheme->element_get_num_faces (tree_class, element);
      for (int iface = 0; iface < num_faces; iface++) {
        int num_neighbors;              /**< Number of neighbors for each face */
        int *dual_faces;                /**< The face indices of the neighbor elements */
        t8_locidx_t *neighids;          /**< Indices of the neighbor elements */
        const t8_element_t **neighbors; /*< Neighboring elements. */
        t8_eclass_t neigh_class;        /*< Neighboring elements tree class. */

        /* Collect all neighbors at the current face. */
        t8_forest_leaf_face_neighbors (forest, itree, element, &neighbors, iface, &dual_faces, &num_neighbors,
                                       &neighids, &neigh_class);

        /* Retrieve the `height` of the face neighbor. Account for two neighbors in case
           of a non-conforming interface by computing the average. */
        double height = 0.0;
        if (num_neighbors > 0) {
          for (int ineigh = 0; ineigh < num_neighbors; ineigh++) {
            height = height + element_data[neighids[ineigh]].height;
          }
          height = height / num_neighbors;
        }

        /* Fill in the neighbor information of the 3x3 stencil. */
        switch (iface) {
        case 0:  // NORTH
          stencil[0][1] = height;
          dx[0] = element_data[neighids[0]].dx;
          break;
        case 1:  // SOUTH
          stencil[2][1] = height;
          dx[2] = element_data[neighids[0]].dx;
          break;
        case 2:  // WEST
          stencil[1][0] = height;
          dy[0] = element_data[neighids[0]].dy;
          break;
        case 3:  // EAST
          stencil[1][2] = height;
          dy[2] = element_data[neighids[0]].dy;
          break;
        }

        if (num_neighbors > 0) {
          /* Free allocated memory. */
          T8_FREE (neighbors);
          T8_FREE (dual_faces);
          T8_FREE (neighids);
        }
      }
```
Once the stencil is filled the finite difference computation from the previous
section can be applied. Above code is just an excerpt with some details left out, especially
the treatment at non-conforming interfaces with more than one neighboring element. Please
examine the demo code in order to get the full picture.

### Running the Demo
If t8code was compiled with MPI support the demo can be executed with for example three processes.
```shell
$ mpirun -n 3 ${INSTALL_DIR_OF_T8CODE}/bin/t8_step6_stencil
```
This results in three .vtu files and a meta .pvtu file.
```
$ ls
t8_step6_stencil.pvtu  t8_step6_stencil_0000.vtu  t8_step6_stencil_0001.vtu  t8_step6_stencil_0002.vtu
```
Open `t8_step6_stencil.pvtu` in ParaView and visualize the `height` (left figure) and `schlieren` (right figure) data fields. 
[Schlieren](https://en.wikipedia.org/wiki/Schlieren_photography) plots are the norm of the gradient of a data field (in our case the `height`). For smoother pictures the inclined reader is encouraged to increase the initial refinement level, recompile and rerun the demo. The visualization of
the curvature approximation is left as an exercise for the reader.

![grafik](https://user-images.githubusercontent.com/10619309/215139981-f636c5a9-8d2b-414e-9a93-39011367a760.png)
![grafik](https://user-images.githubusercontent.com/10619309/215141420-d89d3b53-3ff0-41a1-8256-a8b08f92e5bf.png)
