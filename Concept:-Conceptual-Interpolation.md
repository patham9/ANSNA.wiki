Conceptual interpolation is the process by which concept's SDR adapts to the SDR's of the matched events, in such a way that the SDR of the concept becomes the average case among the matched event SDR's. This allows the concepts to become useful "prototypes" under the presence of noise, useful in the sense that a newly seen noisy pattern can be reconstructed. Picture borrowed from "Kanerva’s sparse distributed memory, an associative memory algorithm well-suited to the connection machine": https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19890017031.pdf, essentially showing the emergence of a denoised prototype that was never directly observed, but interpolated by the many noisy examples seen:

![](https://user-images.githubusercontent.com/8284677/47330961-1b5eff00-d648-11e8-88d2-327f6da91b2b.png)

A way to implement this is to add a counter for each bit in the SDR.
Each 1-bit of the matched event increases the corresponding counter by **1*u**, and each 0-bit decreases it by **1*u**,
where **u=Truth_Expectation(SDR_Inheritance(e,c))** meaning an event that better matches to the prototype will have a stronger influence on it.
If the counter is 0 or smaller, the corresponding concept SDR's bit will be 0, else 1.

This also shows why implications can not be represented by **SDRTuple(a,b)**: with conceptual interpolation **a** can now change for post-condition implications (and b for pre-condition implications), so post-condition implications have to store the SDR **b**, while pre-condition implications have to store **a** as SDR, to guarantee that they don't get "out of sync" with the concept's SDR.