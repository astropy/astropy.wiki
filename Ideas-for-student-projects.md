This is a page to keep track of ideas of Astropy projects that could be done by students, and is for internal purposes only (it is not a list of officially offered projects).

Astropy developers, please add your ideas here.

* Performance benchmarks for astropy with [vbench](https://github.com/pydata/vbench). This is a project started by Wes McKinney and he uses it for [pandas](http://pandas.pydata.org/pandas-docs/vbench/). Then Vlad Niculae applied it to [scikit-learn](http://blog.vene.ro/2012/08/20/scikit-learn-speed-an-overview-on-the-final-day/) and improved it, e.g. he added memory profiling. There are tons of things in astropy (coordinates, convolution, fitting, ...) where speed matters to make astropy an option for large-scale data processing, and having a vbench suite would help make and keep astropy fast.
* Plotting of sky images, i.e. functionality like [APLpy](http://aplpy.github.com) or [Kapteyn](http://www.astro.rug.nl/software/kapteyn/) provide, but integrated into Astropy.
* Interfacing astropy images, spectra, ... with [ds9](http://hea-www.harvard.edu/RD/ds9/site/Home.html), [Aladin](http://aladin.u-strasbg.fr), [TOPCAT](http://www.star.bris.ac.uk/~mbt/topcat/) to make interactive data analysis more pleasant.
* Crossmatching of astronomical catalogs like e.g. what is implemented in [STILS](http://www.star.bristol.ac.uk/~mbt/stilts/sun256/match.html) in Java.