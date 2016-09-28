# Cutting routines
Here is an overview of the cutting routines supported by the code.

Gluon fields can be computed from the logarithm or approximation to the logarithm of the SU(NC)-valued parallel transport matrices. By default the code uses the normal lattice approximation but can also use the logarithmic definition although for NC > 3, this becomes slow and unstable as series expansions are used to compute this thing.

***
# Gauge fields and their Fourier Transform

Gluon fields are not uniquely defined unless the gauge is fixed, once it is though we can define our gauge fields from the parallel transport matrices,

![](http://mathurl.com/z698uqa.png)

The momentum-space gluon fields are matrices as are their Fourier transforms,

![](http://mathurl.com/gqnsud3.png)

The Landau gauge condition in configuration space is 

![](http://mathurl.com/zcmux2n.png)

In momentum space this becomes 

![](http://mathurl.com/zslejv8.png)

I define the lattice momentum in the usual manner,

![](http://mathurl.com/gvarf9v.png)

Where n_\mu is an integer Fourier mode,

![](http://mathurl.com/h95hd95.png)

The factor of e^{iaq_\mu/2} comes from the gauge fields being well approximated by lying halfway between the lattice sites.

***
# Momentum Space cutting routines

***
# Things to do with momentum space gluons

* [Gluon propagators](https://github.com/RJHudspith/GLU/wiki/Gluon-Propagators)