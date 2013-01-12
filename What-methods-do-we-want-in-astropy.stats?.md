## Introduction

Currently astropy.stats ([docs](http://docs.astropy.org/en/latest/stats/index.html), [code](https://github.com/astropy/astropy/tree/master/astropy/stats)) contains only one function:
[sigmaclip](http://docs.astropy.org/en/latest/_generated/astropy.stats.funcs.sigma_clip.html).

* What other common astronomy statistical methods do we want (that are not already available in numpy, scipy, or maybe scikit-learn, scikit-image, statsmodels)?
* Are all methods general enough or is there a need for an affiliated package (e.g. for X-ray and gamma-ray Poisson counting statistics methods)?
* Who wants to help implement / test / benchmark / document astropy.stats?

Feel free to add to the whishlist below even if you don't have the time / expertise to work on this yourself.

API and implementation details will be the next step we discuss, for now please just list the methods you want with a links to webpages / papers / existing code that explain the basics.

## Whishlist

* Poisson count statistics (see links / discussion in [github issue 611](https://github.com/astropy/astropy/issues/611))
 * Functions to compute excess, excess error, significance, sensitiviy, likelihood, ... for the case of known background (one counts measurement in a source region) and unknown background (two counts measurements in a source and background region)
 * Likelihood and chi2 statistics: cstats, cash, various chi2 approximations ([CIAO Sherpa stats](http://cxc.cfa.harvard.edu/sherpa/statistics/))
 * Bayesian methods such as [this](http://hea-www.harvard.edu/AstroStat/HEAD2008/poster_vkashyap.pdf).
 * Significance & Confidence intervals: [Li & Ma 1983](http://adsabs.harvard.edu/abs/1983ApJ...272..317L), [Rolke 2005](http://adsabs.harvard.edu/abs/2005NIMPA.551..493R), [Feldman-Cousins](http://root.cern.ch/root/html/TFeldmanCousins.html)
 * Confidence intervals for small number statistics ([Gehrels 1986](http://adsabs.harvard.edu//abs/1986ApJ...303..336G))
* Robust Statistics 
 * MAD, bi-weight, etc ([Beers, Flynn, & Gehardt 1990](http://adsabs.harvard.edu/abs/1990AJ....100...32B))
   * A fair amount of this is already coded in python at http://packages.python.org/Astropysics/coremods/utils.html#astropysics.utils.stats.biweight_midvariance and could probably be modified for Astropy without too much effort)
   *  Now see [github pull #621](https://github.com/astropy/astropy/pull/621)
* Principal Component Analysis
 * e.g., http://packages.python.org/Astropysics/coremods/utils.html#astropysics.utils.stats.Pca
 * Also available in scikit-learn
* Statistical Tests
 * Many are available in scipy.stats already
* Commonly used fitting functions
 * Schechter function

## Discussion

* 2013-01-08, astropy-dev: ["What methods do we want in astropy.stats?"](https://groups.google.com/d/topic/astropy-dev/Zwgafam171E/discussion)
* 2013-01-07, [github issue #611](https://github.com/astropy/astropy/issues/611): Add On / off Poisson stats methods