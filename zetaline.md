```zetaline(zeta_in) or zetaline(zeta_in, minx, num_pts)```

Get a line plotted in the s-plane corresponding to a specific zeta. Creates a plot of the positive and negative zeta line.  You must use plt.show() to display these on an existing root locus plot.  You should use the following syntax:
```
        rlocus(G)
        zetaline(zeta_in)
        plt.show()
```

***
    
Parameters:

zeta_in: [float] desired zeta (damping) value for the line

minx: [float] minimum x value for drawn line, default = -10.
    
Returns:

[none]