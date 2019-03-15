```y, t =pidplot(num,den,Kp,Ki,Kd,desired_settle)```

Plot system step response when open loop system is subjected to feedback PID compensation.
Also plots 2% settling lines, and a vertical line at a desired settling time.

***

**Parameters**

num: [array-like], coefficients of numerator of open loop transfer function

den: [array-like], coefficients of denominator of open loop transfer function

Kp: [float] Proportional gain

Ki: [float] Integral gain

Kd: [float] Derivative gain

desired_settle: [float] Desired settling time, for tuning PID controllers, default = 1.0
    
**Returns**

y: [array-like] time step response

t: [array-like] time vector
