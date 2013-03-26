(please note: new ideas should be discussed with the co-ordination committee before being added to this page)

Below are ideas of projects for students participating in the Google Summer of Code 2013. For any questions about the projects, please ask on our mailing list [astropy-dev](http://groups.google.com/group/astropy-dev).

* Work on a new framework for plotting Astronomical images for integration in Astropy. Astronomical images can be plotted using special curvilinear coordinate systems in different spherical projections, which makes this non-trivial. Examples of previous packages that have done this include [APLpy](http://aplpy.github.com/), and we are converging on a proposed API for implementing this into Astropy in a general way (see [here](https://github.com/astropy/astropy-api/pull/7)). This project would involve implementing a large part of this proposed functionality.

* Work on a new framework for photometry, which is the process of measuring the brightness of stars. It is a fundamental aspect of Astronomy, and we are converging on a proposed API for implementation in Astropy (see [here](https://github.com/astropy/astropy-api/pull/5)). This project would involve implementing a large part of this functionality.

* Work on functionality to combine catalogs of Astronomy data. A common task Astronomers need to do is given two catalogs of positions on the sky, combining this using various criteria, which is non-trivial due to the fact that this needs to be done on the surface of a sphere.

* Work on functionality to re-project images from one spherical projection to another, which is essential for combining Astronomical images into large mosaics/images. This would involve writing C/Cython code for the computationally expensive parts, and creating a high-level Python interface on top of this.

* Work on improving performance across the board. Astropy was designed with functionality in mind, but performance is also important. The size of datasets that Astronomers are using is increasing rapidly, and typical datasets already include millions to billions of stars/galaxies. Typical datasets are now moving from the Gb to the Tb regime. This project would involve identifying parts of Astropy where performance can be improved, and speeding up the code while maintaining readability and functionality.