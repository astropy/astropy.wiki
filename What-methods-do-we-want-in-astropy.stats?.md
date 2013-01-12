## Introduction

Currently astropy.stats ([docs](http://docs.astropy.org/en/latest/stats/index.html), [code](https://github.com/astropy/astropy/tree/master/astropy/stats)) contains only one function:
[sigmaclip](http://docs.astropy.org/en/latest/_generated/astropy.stats.funcs.sigma_clip.html).

* What other common astronomy statistical methods do we want (that are not already available in numpy, scipy, or maybe scikit-learn, scikit-image, statsmodels)?
* Are all methods general enough or is there a need for an affiliated package (e.g. for X-ray and gamma-ray Poisson counting statistics methods)?
* Who wants to help implement / test / benchmark / document astropy.stats?

Feel free to add to the whishlist below even if you don't have the time / expertise to work on this yourself.

API and implementation details will be the next step we discuss, for now please just list the methods you want with a links to webpages / papers / existing code that explain the basics.

## What we will not include

In general, due to limited resources, we do not plan to include methods readily available in the scientific Python stack](http://scipy.github.com/stackspec.html):
* Numpy and Scipy ([docs](http://docs.scipy.org/doc/)), specifically [scipy.stats](http://docs.scipy.org/doc/scipy/reference/tutorial/stats.html)
* http://scikit-learn.org
* http://scikit-image.org
* http://statsmodels.sourceforge.net
* http://pandas.pydata.org
* http://sympy.org/en/index.html

We will add something to `astropy.stats` if it is not available in numpy, scipy or matplotlib but needed to implement something in the astropy core (see Dependencies at http://www.astropy.org/vision.html).

We will consider adding (copying or re-implementing) methods that are available in other scientific Python packages if the existing package is a very heavy dependency (i.e. hard to install so that most astronomers won't bother, this is e.g. the case for the [RooStats](https://twiki.cern.ch/twiki/bin/view/RooStats/) and RooFit packages in the [ROOT](http://root.cern.ch/) physics analysis package that does have a Python interface) or the existing class / function is very different from the way astronomers use it, so that astronomers will have trouble understanding the parameter names and docstring.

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
* Statistical Tests [TODO: anything specific?]
 * Many are available in scipy.stats already
* Sensitivity/SNR calculations relevant for CCDs that could be useful both in imaging and spectroscopy. [TODO: needs link to description or code]
* Completeness calculations pertaining to redshift surveys [TODO: needs link to description or code]

## Links

* 2013-01-08, astropy-dev: ["What methods do we want in astropy.stats?"](https://groups.google.com/d/topic/astropy-dev/Zwgafam171E/discussion)
* 2013-01-07, [github issue #611](https://github.com/astropy/astropy/issues/611): Add On / off Poisson stats methods by @cdeil
* 2013-01-12, [github pull request #621](https://github.com/astropy/astropy/pull/621): Robust statistics to stats package by @crawfordsm
* [github pull request #439](https://github.com/astropy/astropy/pull/493) Models subpackage by @ndev, specifically [comment by @cdeil](https://github.com/astropy/astropy/pull/493#issuecomment-12176562) on whether fitting stats and optimizers and confidence interval calculators belongs in `astropy.stats` or `astropy.models` or somewhere else.