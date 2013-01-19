## Introduction

Currently astropy.stats ([docs](http://docs.astropy.org/en/latest/stats/index.html), [code](https://github.com/astropy/astropy/tree/master/astropy/stats)) contains only one function:
[sigmaclip](http://docs.astropy.org/en/latest/_generated/astropy.stats.funcs.sigma_clip.html).

* What other common astronomy statistical methods do we want (that are not already available in numpy, scipy, or maybe scikit-learn, scikit-image, statsmodels)?
* Are all methods general enough or is there a need for an affiliated package (e.g. for X-ray and gamma-ray Poisson counting statistics methods)?
* Who wants to help implement / test / benchmark / document astropy.stats?

Feel free to add to the whishlist below even if you don't have the time / expertise to work on this yourself.

API and implementation details will be the next step we discuss, for now please just list the methods you want with a links to webpages / papers / existing code that explain the basics.

## Other packages; what to duplicate in `astropy.stats`

In general, due to limited resources, we do not plan to include methods readily available in the [scientific Python stack](http://scipy.github.com/stackspec.html): Numpy and Scipy ([docs](http://docs.scipy.org/doc/)), specifically [scipy.stats](http://docs.scipy.org/doc/scipy/reference/tutorial/stats.html) as well as [scikit-learn](http://scikit-learn.org), [scikit-image](http://scikit-image.org), [statsmodels](http://statsmodels.sourceforge.net), [Pandas](http://pandas.pydata.org) and [sympy](http://sympy.org/en/index.html).

Of course there's many more useful stats-related Python packages, e.g. [PyMC](http://pymc-devs.github.com/pymc/), [pyBLoCXS](http://hea-www.harvard.edu/AstroStat/pyBLoCXS/), [uncertainties](http://packages.python.org/uncertainties/) for Gaussian error propagation ...

THE Physics package for data analysis in general is [ROOT](http://root.cern.ch) and for modelling / fitting [RooFit](http://root.cern.ch/drupal/content/roofit) and, what is relevant here, for statistics RooStats ([reference](http://root.cern.ch/root/html/ROOFIT_ROOSTATS_Index.html), 
[wiki](https://twiki.cern.ch/twiki/bin/view/RooStats/WebHome), a [tutorial](https://twiki.cern.ch/twiki/bin/view/RooStats/RooStatsTutorialsAugust2012). It does come with a Python interface [PyROOT](http://root.cern.ch/drupal/content/pyroot), but ROOT and especially the upcoming [ROOT 6](http://root.cern.ch/drupal/content/way-root-6) are way too heavy dependencies to be considered for use in `astropy.stats`), plus most of it is GPL-licensed, so can't be used in the BSD-licensed `astropy`. We probably do want some of the methods in RooStats re-coded in `astropy.stats`, please do look through the list of classes in the [RooStats reference](http://root.cern.ch/root/html/ROOFIT_ROOSTATS_Index.html) and mention what you need for your astro analysis.

We will add something to `astropy.stats` if it is not available in numpy, scipy or matplotlib but needed to implement something in the astropy core (see Dependencies at http://www.astropy.org/vision.html).

We will consider adding (copying or re-implementing) methods that are available in other scientific Python packages if the existing package is a very heavy dependency (like ROOT) or the existing class / function is very different from the way astronomers use it, so that astronomers will have trouble understanding the parameter names and docstring.

## Wishlist

* Poisson count statistics (see [github issue #611](https://github.com/astropy/astropy/issues/611))
 * Functions to compute excess, excess error, significance, sensitiviy, likelihood, ... for the case of known background (one counts measurement in a source region) and unknown background (two counts measurements in a source and background region)
 * Likelihood and chi2 statistics: cstats, cash, various chi2 approximations ([CIAO Sherpa stats](http://cxc.cfa.harvard.edu/sherpa/statistics/))
 * Bayesian methods such as [this](http://hea-www.harvard.edu/AstroStat/HEAD2008/poster_vkashyap.pdf).
 * Significance & Confidence intervals: [Li & Ma 1983](http://adsabs.harvard.edu/abs/1983ApJ...272..317L), [Rolke 2005](http://adsabs.harvard.edu/abs/2005NIMPA.551..493R), [Feldman-Cousins](http://root.cern.ch/root/html/TFeldmanCousins.html)
 * Confidence intervals for small number statistics ([Gehrels 1986](http://adsabs.harvard.edu//abs/1986ApJ...303..336G))
* Robust Statistics (see [github pull request #621](https://github.com/astropy/astropy/pull/621))
 * MAD
 * bi-weight ([Beers, Flynn, & Gehardt 1990](http://adsabs.harvard.edu/abs/1990AJ....100...32B))
 * Robust line fit (covered by model fitting?) 
 * [resistent mean](http://idlastro.gsfc.nasa.gov/ftp/pro/robust/resistant_mean.pro)
* Principal Component Analysis
 * e.g., http://packages.python.org/Astropysics/coremods/utils.html#astropysics.utils.stats.Pca
 * Also available in scikit-learn
* Statistical Tests 
 * KS test (scipy.stats)
 * pearson (scipy.stats)
 * spearman (scipy.stats)
 * chisq (scipy.stats) 
 * What other tests are commonly used by astronomers?  Are they in [scipy.stats] (http://docs.scipy.org/doc/scipy/reference/stats.html) already
* Sensitivity/SNR calculations relevant for CCDs that could be useful both in imaging and spectroscopy. [TODO: needs link to description or code]
* Completeness calculations pertaining to redshift surveys [TODO: needs link to description or code]
* Inverse distance weighting interpolation for scattered data
 * http://en.wikipedia.org/wiki/Inverse_distance_weighting
 * Also requested to be included in scipy: http://projects.scipy.org/scipy/ticket/1497
* Efficiency "histogram" (in each bin, an estimate of efficiency given k successes out of N trials), with meaningful efficiency confidence intervals, even for small k, N. I [kbarbary] was planning on submitting a PR for this, unless there's already a good implementation somewhere already?
 * http://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval
 * http://home.fnal.gov/~paterno/images/effic.pdf


## Whishlist for numpy / scipy

Here we collect features that really belong in numpy / scipy. Even if someone implements them it will take a year or two until it is released and the updated by the majority of users, so we might decide to implement these features in astropy for now.

* [numpy issue #1811](https://github.com/numpy/numpy/issues/1811): "median in average O(n) time" from 2009-09-01. There is a fast median in [bottleneck](http://pypi.python.org/pypi/Bottleneck), see speed comparison of numpy/scipy/bottleneck/pandas [here](http://nbviewer.ipython.org/4538014). I don't know if there is a plan to merge parts of bottleneck into numpy.
* [numpy issue #2448](https://github.com/numpy/numpy/issues/2448), "Numerical-stable sum (similar to math.fsum)" from 2011-06-02

## Links

* 2013-01-08, astropy-dev mailing list: ["What methods do we want in astropy.stats?"](https://groups.google.com/d/topic/astropy-dev/Zwgafam171E/discussion)
* 2013-01-15, astropy mailing list: ["Missing some statistical method for your astronomy analyses in Python?"](http://mail.scipy.org/pipermail/astropy/2013-January/002278.html)
* 2013-01-07, [github issue #611](https://github.com/astropy/astropy/issues/611): Add On / off Poisson stats methods by @cdeil
* 2013-01-12, [github pull request #621](https://github.com/astropy/astropy/pull/621): Robust statistics to stats package by @crawfordsm
* [github pull request #439](https://github.com/astropy/astropy/pull/493) Models subpackage by @ndev, specifically [comment by @cdeil](https://github.com/astropy/astropy/pull/493#issuecomment-12176562) on whether fitting stats and optimizers and confidence interval calculators belongs in `astropy.stats` or `astropy.models` or somewhere else.
* [astLib.aststats] (http://astlib.sourceforge.net/docs/astLib/astLib.astStats-module.html) has a bunch of routines.

## Resources

* [Simple statistics with scipy](http://oneau.wordpress.com/2011/02/28/simple-statistics-with-scipy/) 
* [Statistical Computing with Python] (http://www.astro.cornell.edu/staff/loredo/statpy/)
* [Search on Amazon for "astronomy statistics"](http://www.amazon.com/s/ref=nb_sb_noss?url=search-alias%3Daps&field-keywords=astronomy+statistics) gives 288 results as of Jan 2013, here are some that seem like good references to me from the title / table of content: 
 * [Practical Statistics for Astronomers](http://amzn.com/0521732492) (Cambridge Observing Handbooks for Research Astronomers) by Wall & Jenkins, 2nd edition, 2012
 * [Modern Statistical Methods for Astronomy: With R Applications](http://amzn.com/052176727X) by Eric D. Feigelson, 2012
 * [Astronomical Image and Data Analysis](http://amzn.com/3540330240) (Astronomy and Astrophysics Library) by J.-L. Starck, 2006. (some statistics, but also image processing, ...)
 * [Statistics, Data Mining, and Machine Learning in Astronomy](http://astroml.github.com) by Zeljko Ivezic, Andrew Connolly, Jacob VanderPlas, and Alex Gray, to be published in early 2013. (not published yet, but comes with BSD-licensed Python code)