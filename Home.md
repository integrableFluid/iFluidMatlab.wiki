# Welcome to the iFluid documentation

iFluid is an open-source Matlab framework for simulating the dynamics of integrable models using the theory of generalized hydrodynamics. 

## Getting started

Simply pull the iFluid code from the [Github repository](https://github.com/integrableFluid/iFluidMatlab)

### Creating a new model

This example demonstrates how to implement a model in iFluid. NOTE, this model is not a real integrable model but merely an example!

Create a new model by extending the `iFluidCore` class and implementing the abstract methods and properties. 

```MATLAB
classdef myModel < iFluidCore
```

First we must specify the species of the quasiparticles in the model. For this examples let's assume the quasiparticles to follow fermionic statistics.

```MATLAB
properties (Access = protected)

    quasiSpecies= 'fermion'; 
    
end 
```

Next we must implement the energy, momentum and two-body scattering phase of our model. Lets assume that the three functions have the following expressions:

<img src="https://latex.codecogs.com/svg.latex?\epsilon_j&space;=&space;\lambda^2&space;&plus;&space;j&space;B" title="\epsilon_j = \lambda^2 + j B" />


<img src="https://latex.codecogs.com/svg.latex?p_j&space;=&space;4&space;\lambda" title="p_j = 4 \lambda" />


<img src="https://latex.codecogs.com/svg.latex?\Theta_{i&space;j}&space;=&space;\left(&space;i&space;-&space;j&space;\right&space;)&space;\arctan&space;\left(&space;\frac{\lambda}{A}&space;\right&space;)" title="\Theta_{i j} = \left( i - j \right ) \arctan \left( \frac{\lambda}{A} \right )" />

where the subscript 

## Project layout

    mkdocs.yml    # The configuration file.
    docs/
        index.md  # The documentation homepage.
        ...       # Other markdown pages, images and other files.
