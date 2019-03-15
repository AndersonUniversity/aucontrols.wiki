```y, t = getstepfromtxt(filename,skip_rows)```

Get step response data from a .txt file.

***
  
**Parameters**

filename: [string] filename containing step response data, .txt with comma delimiters
                    first column is time data, second column is response data

skip_rows: [int] rows to skip if file has headers

**Returns**

y: [array-like] step response output data

t: [array-like] step response time da