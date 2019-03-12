```Kp, Ki, Kd = pidtune(num, den, Kp, Ki, Kd)```
    
Person in loop tuning algorithm for PID compensators

***
     
**Parameters:**

num: [array-like], coefficients of numerator of open loop transfer function

den: [array-like], coefficients of denominator of open loop transfer function

Kp: [float] Proportional gain

Ki: [float] Integral gain

Kd: [float] Derivative gain

desired_settle: [float] Desired settling time, for tuning PID controllers, default = 1.0
    
**Returns:**

Kp: [float] Tuned proportional gain

Ki: [float] Tuned integral gain

Kd: [float] Tuned derivative gain