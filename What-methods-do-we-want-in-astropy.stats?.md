# Introduction

Currently astropy.stats ([docs](http://docs.astropy.org/en/latest/stats/index.html), [code](https://github.com/astropy/astropy/tree/master/astropy/stats)) contains only one function:
[sigmaclip](http://docs.astropy.org/en/latest/_generated/astropy.stats.funcs.sigma_clip.html).

* What other common astronomy statistical methods do we want (that are not already available in numpy, scipy, or maybe scikit-learn, scikit-image, statsmodels)?
* Are all methods general enough or is there a need for an affiliated package (e.g. for X-ray and gamma-ray Poisson counting statistics methods)?
* Who wants to help implement / test / benchmark / document astropy.stats?

Feel free to add to the whishlist below even if you don't have the time / expertise to work on this yourself.

API and implementation details will be the next step we discuss, for now please just list the methods you want with a links to webpages / papers / existing code that explain the basics.

# Whishlist

* Poisson count statistics (see links / discussion in https://github.com/astropy/astropy/issues/611)
 * Functions to compute excess, excess error, significance, sensitiviy, likelihood, ... for the case of known background (one counts in a source region) and unknown background (two counts in a source and background region)
 * Li & Ma, Rolke, Feldman-Cousins
 * cstats, cash, various chi2 approximations
* Robust Statistics 
 * MAD, bi-weight, etc (Beers, Flynn, & Gehardt 1990)
* Confidence Intervals
 * Small number statistics (Gerhels 1986) 
