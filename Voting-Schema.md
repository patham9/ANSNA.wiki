Matching new SDR-tasks to concepts is more difficult than in a "symbolic" approach like OpenNARS where the concept can be uniquely determined by the task's compound term.

Tasks can match to multiple concepts in ANSNA. It would be expensive to evaluate the SDRInheritance: 
https://github.com/patham9/ANSNA/wiki/SDRInheritance-for-matching,-and-its-truth-value
for every concept in the system's memory. So somehow we want to try only these that are guaranteed to be a good match.

The voting schema allows for this, comparing only these SDR's that have overlapping 1-bits, and keeping track of the best result: (rough sketch, the Wiki page will be improved)

Imagine there is concept a=0001 concept b=0101 and concept c=1000.  Voting table: bit1->{c} bit2->{b} bit3->{} bit4->{a,b}        now task 1101 comes in:
result: {(c,1),(b,2),(a,1)}
b is the best match.