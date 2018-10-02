Each input **Event** consists of a **SDR ** with an assigned default **NAL truth value (f,c)** that represents an elementary unit of evidental support, and some default **Attention Value** containing the priority of the event.

A SDR is a large bit-vector with most bits being zero.
With a,b being SDR's:

- SDRSet(a,b) is defined as bitwise_union(a,b).

- SDRTuple(a,b) is represented as PermS(a) bitwise_xor PermP(b) 

References:
Hyperdimensional Computing: An Introduction to Computing in Distributed Representation with High-Dimensional
Random Vectors - Pentti Kanerva
And SDR's by Numenta:
https://numenta.com/assets/pdf/biological-and-machine-intelligence/BaMI-SDR.pdf