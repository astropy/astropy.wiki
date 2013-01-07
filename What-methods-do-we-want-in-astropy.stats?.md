# Introduction

Currently astropy.stats ([docs](http://docs.astropy.org/en/latest/stats/index.html), [code](https://github.com/astropy/astropy/tree/master/astropy/stats)) contains only one function:
[sigmaclip](http://docs.astropy.org/en/latest/_generated/astropy.stats.funcs.sigma_clip.html).

* What other common astronomy statistical methods do we want (that are not already available in numpy, scipy, or maybe scikit-learn, scikit-image, statsmodels)?
* Are all methods general enough or is there a need for an affiliated package (e.g. for X-ray and gamma-ray Poisson counting statistics methods)?
* Who wants to help implement / test / benchmark / document astropy.stats?

Feel free to add to the whishlist below even if you don't have the time / expertise to work on this yourself.

# Whishlist

* Poisson count statistics (see https://github.com/astropy/astropy/issues/611)