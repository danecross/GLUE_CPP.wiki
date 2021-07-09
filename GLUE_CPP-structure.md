### `lib`

Library directory. Files with links to their documentation:

- `axis_convergence.cc`
- `constant_density_shells.cc`
- `ellipse_functions.cc`
- `helpers.cc`

### `include`

Basic include directory for compilation.

### `tests`

Unit tests for necessary functions in the code. In order to run the tests, start in the home directory and type the following:
```
cd tests/
make
chmod +x run_all_tests.sh
./run_all_tests.sh
```
If there is no output, this means that the code is working as expected. If there is an issue, an error message will print to `std::cout`
