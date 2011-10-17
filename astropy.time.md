### Astropy.time discussion


##Storage of time in a common date format:

There are multiple suggestions for this that offer different advantages. Most often however it's a trade-off between precision and range (x many giga years) in contrast to ease-of-use and size. The question remains how much is really needed.

* Storing time with int64 as days since Julian day and fraction of the day in float64
  * high precision, large range - more memory footprint
* Storing time with float64 as seconds since 1998.0
  * easy to use, low memory footprint - not as accurate and lower range
* Storing time with float128 as seconds?
  * high precision - float128 maybe not available on all platforms?
* Storing time as a python long in nanoseconds relative to some date (julian day). 
  * very high precision - not a numpy object maybe computationally more expensive.

There could be a compromise:
Inside the AstroTime class store time with very high precision and larger memory footprint (int64+float64, python long, float128, ...). But generally advocate the use of storing time as MJD in a float64. The MJD-float64 variant can be easily used in arrays, can be written to databases very easily and should be more than accurate enough for most use cases. For conversion to other systems the AstroTime class can be used. 

## Existing implementations of time 