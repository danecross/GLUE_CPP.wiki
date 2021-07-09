### `lib`

Library directory. Files with links to their documentation:

- `axis_convergence.cc`
- `constant_density_shells.cc`
- `ellipse_functions.cc`
- `helpers.cc`

### `include`

Basic include directory for compilation.

### `tests`

Unit tests for necessary functions in the code. In order to run the tests, first go into the `axis_convergence.cc` file and uncomment the DEBUG flag. This will ensure that the tests will make visual plots of the output. If you do not want these outputs, comment out the python commands in `run_all_tests.sh` script. Then, type the following:
```
cd path/to/GLUE_CPP/tests/
make
chmod +x run_all_tests.sh
./run_all_tests.sh
```
If there is no output, this means that the code is working as expected. If there is an issue, an error message will print to `std::cout`. 
