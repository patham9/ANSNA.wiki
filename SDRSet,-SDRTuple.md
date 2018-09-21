A SDR is a large bit-vector with most bits being zero.
With a,b being SDR's:

- SDRSet(a,b) is defined as bitwise_union(a,b).

- SDRTuple(a,b) is represented as Perm(a) bitwise_xor b 

References:
Hyperdimensional Computing: An Introduction to Computing in Distributed Representation with High-Dimensional
Random Vectors - Pentti Kanerva
And SDR's by Numenta:
https://numenta.com/assets/pdf/biological-and-machine-intelligence/BaMI-SDR.pdf