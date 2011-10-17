## Astropy.time discussion


Storage of time in a common date format:

There are multiple suggestions for this that offer different advantages. Most often however it's a trade-off between precision and range (x many giga years) in contrast to ease-of-use and size.

* Storing time with int64 as days since Julian day and fraction of the day in float64
  * high precision - more memory footprint
* Storing time as 