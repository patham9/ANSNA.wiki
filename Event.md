## Event encoding

Each Event consists of a SDR with a NAL Truth Value, an Occurrence Time, and a Attention Value that consists of the priority of the event and a durability value that indicates the decay rate of the priority over time.

A SDR is a large bit-vector with most bits being zero. In ANSNA all SDR's have the same length **n**.
With a,b being SDR's:

- SDRSet(a,b) is defined as bitwise_or(a,b).

- SDRTuple(a,b) is represented as PermS(a) bitwise_xor PermP(b) 

## SDR Structure

With a,b being SDR's we can now define the following functions calculating a new SDR based on a existing one, using theory borrowed from P. Kanerva \cite{Kanerva}:

SDRSet(a,b):=a | b where | is the bitwise or operation.

SDRTuple(a,b):=Perm_S(a) xor Perm_P(b) where Perm_S and Perm_P are two random permutations selected when ANSNA starts up, they remain the same after that.

Additionally encoding functions like proposed in \cite{HTMNumberEncoding} are used to encode
numbers to SDR's, and terms are encoded into random SDR's deterministically, let's call the encoding function simply E. 

This way, arbitrary hierarchical compositions can be encoded into ANSNA, and as we will see later, effectively compared with each other based on a per-bit basis. For now it is sufficient to see that two inputs **SDRTuple(E(brightness),E(3.23))** and **SDRTuple(E(brightness),E(3.5))** will lead to similar SDR's, meaning most 1-bits will overlap. We will omit **E** from now on and also see that **SDRSet(E(green),E(light))** will have more 1-bits in common with **light** than **sound**. Of course **SDRTuple** and **SDRSet** can be arbitrary nested with each other, essentially forming a tree which leafs are either terms or numbers, and structurally similar trees will lead to similar SDR's.

In the last chapter, additionally a way to encode the output of a Deep Learning-based tracker into a SDR is shown, to allow ANSNA to make use of the best available detectors available for camera input.

References:
Hyperdimensional Computing: An Introduction to Computing in Distributed Representation with High-Dimensional
Random Vectors - Pentti Kanerva
And SDR's by Numenta:
https://numenta.com/assets/pdf/biological-and-machine-intelligence/BaMI-SDR.pdf

