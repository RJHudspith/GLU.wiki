# Cutting routines
Here is an overview of the cutting routines supported by the code.

Gluon fields can be computed from the logarithm or approximation to the logarithm of the SU(NC)-valued parallel transport matrices. By default the code uses the normal lattice approximation but can also use the logarithmic definition although for NC > 3, this becomes slow and unstable as series expansions are used to compute this thing.

***
## Gluon Propagators

A gluon propagator in momentum space is defined as 

![](http://mathurl.com/h8ks9oy.png)

### Landau gauge

In Landau gauge $\mu,\nu$ run in all ND-dimensions. Generically the propagator has Longitudinal and Transverse components,

![](http://mathurl.com/gtdtb9w.png)

The Landau gauge condition in configuration space is 

![](http://mathurl.com/zcmux2n.png)

In momentum space this becomes 

![](http://mathurl.com/zslejv8.png)

I define the lattice momentum in the usual manner,

![](http://mathurl.com/gvarf9v.png)

Where n_\mu is an integer Fourier mode,

![](http://mathurl.com/h95hd95.png)

The factor of e^{iaq_\mu/2} comes from the gauge fields being well approximated by lying halfway between the lattice sites.

We can define projectors for the transverse and longitudinal components,

![](http://mathurl.com/z3jr6oa.png)

![](http://mathurl.com/gwuhovl.png)

Because of the Landau condition in momentum space, the longitudinal component is zero as is the second term in the transverse component, so this expression just leaves a Kronecker delta.

We write out the transverse component in **Big Endian** binary format.

### Coulomb gauge

Coulomb gauge propagators are different. I use indices i and j to define indices running only in the spatial directions. The Coulomb condition is simply,

![](http://mathurl.com/jzc77tf.png)

We can define both spatial and temporal propagators

![](http://mathurl.com/jzlk8g5.png)

![](http://mathurl.com/j4bf3nw.png)