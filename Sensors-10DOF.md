### Fix Adafruit library

In AdaFruit library, the include of math lib has wring case. To fix it, it is required to modify the file Adafruit_10DOF/Adafruit_10DOF.cpp :
'''
- #include <Math.h>
+ #include <math.h>
'''