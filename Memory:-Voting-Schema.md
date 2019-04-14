Matching new SDR-tasks to concepts is more difficult than in a Compound Term approach like OpenNARS where the concept can be uniquely determined by the task's compound term.

Tasks can match to multiple concepts in ANSNA. It would be expensive to evaluate the SDRInheritance: 
https://github.com/patham9/ANSNA/wiki/SDRInheritance-for-matching,-and-its-truth-value
for every concept in the system's memory. So somehow we want to try only these that are guaranteed to be a good match.

The voting schema allows for this, comparing only these SDR's that have overlapping 1-bits, and keeping track of the best result: (rough sketch, the Wiki page will be improved)

Imagine there is concept a=00010 concept b=01010 and concept c=00101.  
From the creation of these concepts in memory, the voting table array got updated to: 

- bit[1]={}
- bit[2]={b}
- bit[3]={c} 
- bit[4]={a,b}
- bit[5]={c}

Now when task with SDR 01110 comes into the system (derived or input)
we iterate through all the bits, and keep track of the counts of the concepts that have a 1-bit there:
resulting in the following result: 

- {(b,2),(c,1),(a,1)}

b is the best match, its 1-bits were matched by 2 of the 1-bits by of the task, bit[2], bit[4].