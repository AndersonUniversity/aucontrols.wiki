```tr, ts, Mp, tp, yss = stepinfo(y_input,t_input,round_in)```

Get the second order time response characteristics given the time domain response of a system.

***

Parameters:

y_input: [array-like] response of a step function

t_input:  [array-like] time array from a step function

round_in: [int] digits after decimal, default = 4
    
Returns:

tr: [float] rise time (time from 0.1yss to 0,9yss) [s]

ts: [float] settling time (2% settling time) [s]

Mp: [float] percent overshoot [%]

tp: [float] time of peak [s]

yss: [float] steady state y value

***

Examples:
```
tr, ts, Mp, tp, yss = stepinfo(y,t)
```