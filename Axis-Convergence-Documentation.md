`axis_convergence.cc` contains the C++ implementation of the algorithm originally described by [Dubinski & Carlberg's paper on the structure of CDM halos](https://ui.adsabs.harvard.edu/abs/1991ApJ...378..496D/abstract), specialized to two dimensions. In order to perform this algorithm on a set of (equal mass) particles, call `iterate`, as documented below.

```
Eigen::SelfAdjointEigenSolver<Eigen::MatrixXd>
iterate(std::vector<std::vector<double> > p, 
        int maxiter=40, 
        double converge_radius=10e-4);
```

Iteration algorithm to determine the axis ratio of a 2-dimensional elliptical object made of many particles.

**Input:** 
- `std::vector<std::vector<double> > p` : array of the positions of each particle
- `int maxiter` : maximum number of iterations for the algorithm to complete before deciding that there is no good fit. (default:`40`)
- `double converge_radius` : the radius of convergence between iterations that indicates we've successfully found the correct axis ratio. (default:`10e-4`)


**Output:** 
`Eigen::SelfAdjointEigenSolver<Eigen::MatrixXd>`, an eigensolver object which contains the calculated eigenvectors and eigenvalues. Example of how to obtain the final axis ratio below.

#### Example

```

#include <vector>
#include <iostream>
#include <Eigen/Dense>
#include <Eigen/Geometry>

#include "axis_convergence.h"
#include "constant_density_shells.h"

int main(){
        // generate some data with the help of the cds library functions
        double a = 10.0 ; double b = 5.0 ;
        std::vector<double> low, up; low = {0.1, 0.1} ; up = {a, b};
        std::vector< std::vector<double> > p = create_const_shell(low, up, 5000);

        // run iterate
        auto solver = iterate(p);
        auto evals = solver.eigenvalues();
        double M1(evals(0)), M2(evals(1));

        std::cout << "the semi-minor / semi-major axis ratio is: " << sqrt(M1/M2) << std::endl;
}


```