When a mesh with element-data is adapted, the data has to be interpolated to map it on the adapted mesh.

In this example we describe how to interpolate the data on a mesh using an interpolation callback.
 
You will find the code to this example in the `tutorials/mesh_handle/t8_mesh_step7_interpolation.cxx` and it creates the executable `tutorials/mesh_handle/t8_mesh_step7_interpolation`. 

### Interpolation Competence Pack
We will start by creating a `uniform hybrid hypercube mesh` with the initial refinement level of 4. To use the interpolation functionality with the mesh handle, we have to define our `mesh_type` with the corresponding competences. For this example, we only need the most necessary ones, `data_element_competences_basic` and `interpolate_data_mesh_competence_pack`. The first one provides the functionality for element data as explained in [step 5](https://github.com/DLR-AMR/t8code/wiki/Step-5-Store-Element-Data-with-Mesh-Handle), while the second one provides the functionality needed for the interpolation. 
For a deeper dive into mesh handle competences and competence packs, look into [Step A]( https://github.com/DLR-AMR/t8code/wiki/Step-A-Mesh-Competences) of the mesh handle tutorials. 
Please note, that this competence pack needs a struct containing the data that should be interpolated. In this example we only work with one double value, so the struct is simply
```C
struct step7_element_data_type
{
double distance;
};
```
To transfer it to the competence pack, we simply define the mesh type with `t8_mesh_handle::interpolate_data_mesh_competence_pack<step7_element_data_type>`

### Create a mesh with corresponding element data
As in the previous example ([Step 5](https://github.com/DLR-AMR/t8code/wiki/Step-5-Store-Element-Data-with-Mesh-Handle)), we will store the element data directly on the mesh. 
In this tutorial, we will store the distance of each cell to the point (0.5, 0.5, 1) on the mesh. To learn how we store this data, go through [Step 5](https://github.com/DLR-AMR/t8code/wiki/Step-5-Store-Element-Data-with-Mesh-Handle). 

When we export this initial mesh with the element data to Paraview, it should look like this:

<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/Step7_uniform.PNG" height="400">
</p>

### Interpolation 
Now we can start to adapt the mesh with the corresponding cell data elements. With the mesh handle, this can be done really intuitive. That’s because the interpolation is just another mesh manipulation algorithm as adapt, partition etc. 
The only difference is, that similar to adaptation, you will need an interpolation callback function, so a function, that clarifies how exactly the data should be interpolated for each element. 
### Interpolation Callback Function 
As already explained briefly above, an interpolation callback function defines rules on how each data instance should be interpolated when the interpolation flag is set. 
In our example, we define the function `interpolate_callback` for this. As parameters, this function gets:
| parameter    | description                                                                                                    |
|--------------|----------------------------------------------------------------------------------------------------------------|
| mesh_old     | The old mesh before adaption.                                                                                  |
| mesh_new     | The new mesh after adaption.                                                                                   |
| refine       | This integer tells the callback if this particular element was refined (1), not touched (0) or coarsened (-1). |
| old_elements | Span over the outgoing elements of mesh_old.                                                                   |
| new_elements | Span over the incoming elements of mesh_new to write the interpolated data to.                                 |

In this function we need to set 3 interpolation rules for each of the adaption cases coarse, refine and nothing. 

These rules are implemented fairly simple with only 3 if statements and the functions `.get_element_data()` and `.set_element_data()` from the `data_element_competences_basic`. 

For our example we implement the following rules:

If the element is coarsened, we get the average of the values of all children:
```C
if (refine == -1) {
    T8_ASSERT (new_elements.size () == 1);
    double sum = 0;
    for (const auto &child : old_elements) {
      sum += child.get_element_data ().value;
    }
    new_elements[0].set_element_data (step7_element_data_type { sum / old_elements.size () });
  }
```

If the element is refined, we give the old value to each of the children.
```C
if (refine == 1) {
    T8_ASSERT (old_elements.size () == 1);
    const step7_element_data_type parent_data = old_elements[0].get_element_data ();
    for (auto &child : new_elements) {
      child.set_element_data (parent_data);
    }
  }
```

If the element is not touched, we just copy the old value onto the new element.
```C
if (refine == 0) {
    T8_ASSERT (old_elements.size () == 1 && new_elements.size () == 1);
    new_elements[0].set_element_data (old_elements[0].get_element_data ());
  }
```

Once this callback function is implemented, the rest of the interpolation becomes really intuitive. As in the previous steps we start by defining our adaptation parameters, then we calculate the initial element data with a loop over all elements. 

After that, we set our adaption flag with `.set_adapt(…)`, as well as the partition and ghost flags. Lastly we set the new interpolation flag with `.set_interpolate_callback(interpolate_callback<TMeshClass>)`. 
In the end, we call `.commit()` to commit the mesh. This will first adapt and repartition the mesh. After that, it will automatically exchange all the ghost data. Lastly, it will interpolate the data automatically according to the repartitioned mesh. 

During these steps, we also export the initial mesh (as seen above), as well as the adapted and interpolated mesh to compare the results in Paraview: 

<p align="center">
<img src="https://github.com/DLR-AMR/t8code/wiki/pictures/tutorials/Step7_adapted.PNG" height="400">
</p>

