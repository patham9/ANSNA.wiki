Conceptual interpolation is the process by which concept's SDR adapts to the SDR's of the matched events, in such a way that the SDR of the concept becomes the average case among the matched event SDR's. This allows the concepts to become useful "prototypes" under the presence of noise, useful in the sense that a newly seen noisy pattern can be reconstructed. Picture borrowed from "Kanerva’s sparse distributed memory, an associative memory algorithm well-suited to the connection machine": https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19890017031.pdf
![](https://user-images.githubusercontent.com/8284677/47330961-1b5eff00-d648-11e8-88d2-327f6da91b2b.png)

This is not yet implemented, but will be soon. The idea is to add a counter for each bit in the SDR.
Each 1-bit of the matched event increases the corresponding counter by **1*u**, and each 0-bit decreases it by **1*u**,
where **u=Truth_Expectation(SDR_Inheritance(e,c))**
If the counter is 0 or smaller, the corresponding concept SDR's bit will be 0, else 1.


To implement this, another part of ANSNA needs to change: So far implications were represented as **SDRTuple(a,b)**. Since with conceptual interpolation **a** can now change for post-condition implications (and b for pre-condition implications), in the future post-condition implications will store the SDR **b**, while pre-condition implications will store **a** as SDR. The detachment rule's SDR assignment will be adjusted accordingly.