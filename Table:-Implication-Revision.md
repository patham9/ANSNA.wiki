In NARS terms, Implications in ANSNA are eternal beliefs of the form **a =/> b**.

A implication table combines different implications, for instance **<a =/> b>** and **<a =/> c>** to describe the different consequences of **a** in the postcondition table of concept **a**.
This table is ranked by the truth expectations of the items.

Different than in OpenNARS, where it is clear whether revision can happen dependent on whether the terms are equal, two items in ANSNA can have different degree of SDR overlap. To deal with this, both revision premises are penalized with symmetric SDR match (SDR_Similarity), leading to Truth1 and Truth2 using Truth_Intersection, and revision will only occur if revision(Truth1,Truth2) has a higher confidence than both Truth1 and Truth2. When a new item enters the table, it is both revised with the closest SDR candidate (the revised result will be added to the table, if it was a proper result), and also the original Implication will be added to the table.