tr, ts, Mp, tp, yss = stepinfo(y_input,t_input,round_in)

Get the second order time response characteristics

Given the time domain response of a system
    
Parameters:
    :param y_input: [array-like] response of a step function
    :param t_input:  [array-like] time array from a step function
    :param round_in: [int] digits after decimal, default = 4
    
Returns:
    :return: tr: [float] rise time (time from 0.1yss to 0,9yss) [s]
    :return: ts: [float] settling time (2% settling time) [s]
    :return: Mp: [float] percent overshoot [%]
    :return: tp: [float] time of peak [s]
    :return: yss: [float] steady state y value

Examples: