Each Event consists of a SDR with a NAL Truth Value, an Occurrence Time, and a Attention Value that consists of the priority of the event and a durability value that indicates the decay rate of the priority over time.

A SDR is a large bit-vector with most bits being zero. In ANSNA all SDR's have the same length **n**.
With a,b being SDR's:

- SDRSet(a,b) is defined as bitwise_or(a,b).

- SDRTuple(a,b) is represented as PermS(a) bitwise_xor PermP(b) 

References:
Hyperdimensional Computing: An Introduction to Computing in Distributed Representation with High-Dimensional
Random Vectors - Pentti Kanerva
And SDR's by Numenta:
https://numenta.com/assets/pdf/biological-and-machine-intelligence/BaMI-SDR.pdf