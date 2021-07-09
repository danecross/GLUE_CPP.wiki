Welcome to the GLUE_CPP wiki!

# Prerequisites for using GLUE
- Install the [Eigen C++ library](https://eigen.tuxfamily.org/index.php?title=Main_Page), and add the path to the $(INCL) variables in all of the Makefiles.
- In order to run the python script for plotting results, type `export PYTHONPATH = $PYTHONPATH:/absolute/path/to/GLUE_CPP/lib` into your terminal. See the [GLUE_CPP structure](https://github.com/danecross/GLUE_CPP/wiki/GLUE_CPP-structure) page for more information about the tests.

# Contents

*  **[GLUE_CPP structure](https://github.com/danecross/GLUE_CPP/wiki/GLUE_CPP-structure)**

    Gives an overview of the directory structure
*  **[Axis Convergence Documentation](https://github.com/danecross/GLUE_CPP/wiki/Axis-Convergence-Documentation)**

    Details how to use to iterative algorithm from [Dubinski & Carlberg's paper on the structure of CDM halos](https://ui.adsabs.harvard.edu/abs/1991ApJ...378..496D/abstract), specialized to two dimensions in `axis_convergence.cc` located in the `lib` directory
*  **[Shell Analysis Documentation]() COMING SOON!**

    Lists the usable functions of `constant_density_shells.cc` located in the `lib` directory
