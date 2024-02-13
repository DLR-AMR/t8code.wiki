Some of our tests require us to test over multiple cmeshes. In the following we explain how to do that and how to add a new example to our test-suite.

# How to write a test that uses cmeshes as parameter

You can use the parameterized tests of GoogleTest to do so. The parameter passed to the test has the type `cmesh_example_base *`. To create the cmesh from the parameter you use the member-function `cmesh_create()`. The class does not take ownership of the cmesh, so you are responsible for its memory.  Therefore the class your test-suite uses should look like this:
```C++
class my_cmesh_test: public testing::TestWithParam<cmesh_example_base *> {
 protected:
  void
  SetUp () override
    cmesh = GetParam ()->cmesh_create ();
    /* Initialise the rest of your test */
  }

  void
  TearDown () override
  {
    t8_cmesh_unref (&cmesh);
    /* Free the rest of your variables if necessary */
  }

  t8_cmesh_t cmesh;
  /* other members*/
};
```

Use ```AllCmeshsParam``` to iterate over all parameter combinations for all cmeshes example that are already transfered to the new parametrized tests (Take care, not all are already transfered! ). To print the full name of your example and the parameters used to create the cmesh you can pass the lambda `pretty_print_base_example` to the instantiation of your test suite:
```C++
INSTANTIATE_TEST_SUITE_P (Name, my_cmesh_test, AllCmeshsParam, pretty_print_base_example);
```
# How to add a new cmesh to our test-suite

The files in `t8_cmesh_generator/` enable us to produce the union of sets of parametrized tests. One can use the class `cmesh_cartesian_product_params`to create a new set of cmesh-examples that use all combinations of parameters passed to the constructor. The class 'cmesh_sum_of_sets' is able to merge multiple different sets of cmesh-examples into one. 

The following step-by-step solution will help you too add a new example to the parametrized tests. 

1. Create a new file in `test/t8_cmesh_generator/t8_cmesh_parametrized_examples/`
2. Create an `std::function` wrapper around the cmesh example that you want to use
3. (Optional) If not already there, create the vector of values of your paramter-type you want to test over in `t8_cmesh_params.hxx`
4. Create a function that prints the parameters of your example
5. Create a `std::function` wrapper around your print-function
6. Use the `cmesh_cartestion_product_params` to generate all combinations of your parameters
7. Add your new `cmesh_cartesian_product_params` object to the `cart_prod_vec` in `t8_cmesh_example_sets.hxx`

