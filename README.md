# Pow-x-n-
class Solution(object):     def myPow(self, x, n):        if n&lt;0:x, n=1/x, -n        r=1        while n:            if n&amp;1:r*=x            x*=x;n//=2        return r         
