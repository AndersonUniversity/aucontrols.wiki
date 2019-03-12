```K, poles = rlocfind(sys, desired_zeta, kvectin)```

Interactive gain selection from the root locus plot of the SISO system SYS. rlocfind lets you select a pole location in the graphics window on the root locus computed from SYS. The root locus gain associated with this point is returned as K and the system poles for this gain are returned as POLES.

***

**Parameters:**

sys: [transfer function object] transfer function of open loop system

desired_zeta: [float] desired damping coefficient value

kvectin: [array-like] k vector of values for root locus determination, default = None
    
**Returns:**

K: [float] gain at point clicked on root locus

POLES: [array-like] all (complex) pole locations for the gain chosen