The creation of the parametric signal model requires passing through a number of steps. Here 
we will describe each one. 

## First step : Prepare trees

The structure of the output files by the official diphoton-analysis is not the desired one for performing the parametric signal fit with RooFit. RooFit needs a tree-branch structure where the branch must be the variable we want to import. Apart from that, it is helpful to include the GenDiphoton variables in a single tree than to have them in a separate one (tree or file). For this reason, we restructure the input files using the prepareTrees.cc code. 

We need to work with the RS spin 2 and Heavy Higgs spin 0 samples. For later, we will need data, so 
we will produce these trees also. 

