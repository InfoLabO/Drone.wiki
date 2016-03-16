### Fix Adafruit library

In AdaFruit library, the include of math lib has wring case. To fix it, it is required to modify the file Adafruit_10DOF/Adafruit_10DOF.cpp :
```
- #include <Math.h>
+ #include <math.h>
```

to get position vector of drone we use the fucntion of AdaFruit libs :
10DOF.getMagOriantation();