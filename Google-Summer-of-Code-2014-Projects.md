(Astropy developers - please note: new ideas should be discussed with the co-ordination committee before being added to this page)

Welcome to the project ideas page for the Astropy project! Astropy is a community effort to develop a single core package for Astronomy in Python and foster interoperability between Python astronomy packages. The project was started in 2011, and we had our first core package public release in February this year. Because it is a young project, there are many opportunities to make a big impact on the package by developing new features that will be used in day-to-day work by professional Astronomers.

Astropy is hoping to participate in the Google Summer of Code 2014. Students are expected to work (remotely) on the project full time this summer, and receive a $5,500 stipend, so this is a great opportunity to contribute to Astropy, have fun, and get paid for it!

If you are interested in participating, please join our mailing list, [astropy-dev](http://groups.google.com/group/astropy-dev), and let us know of your interest, so that we can pair you up with a prospective mentor to help you prepare your application.

Below are ideas of projects for students. For any questions about the projects, please ask on our mailing list [astropy-dev](http://groups.google.com/group/astropy-dev). If you have ideas of other projects, please also feel free to suggest these!

* Work on a new framework for plotting Astronomical images for integration in Astropy. Astronomical images can be plotted using special curvilinear coordinate systems in different spherical projections, which makes this non-trivial. Examples of previous packages that have done this include [APLpy](http://aplpy.github.com/), and we are converging on a proposed API for implementing this into Astropy in a general way (see [here](https://github.com/astropy/astropy-api/pull/7)). This project would involve implementing a large part of this proposed functionality. In addition, this project could involve working on plotting functionality in the rest of Astropy. [@astrofrog]

* Work on functionality to implement reading/writing spectra from/to various file formats for the [specutils](https://github.com/astropy/specutils) affiliated package. [@wkerzendorf]

* Implement new remote services into the [astroquery](http://www.astropy.org/astroquery/) package. [@keflavich]

* Implement an affiliated package installer and improve the affiliated package infrastructure. The Astropy project includes both the `astropy` core package and a variety of community-contributed tools called "affiliated packages."  These affiliated packages are registered online, and it would be useful to have an install tool that allows anyone with `astropy` to also install affiliated packages quickly and easily.  This project could also involve improving the affiliated package web site to better advertise quality affiliated packages. Hence, it is well-suited to a student that would like to do a mix of Python coding and web page work. [@eteq]

* Work on functionality to re-project images from one spherical projection to another, which is essential for combining Astronomical images into large mosaics/images. This would involve writing C/Cython code for the computationally expensive parts, and creating a high-level Python interface on top of this. [@astrofrog]

* Work on improving performance across the board. Astropy was designed with functionality in mind, but performance is also important. The size of datasets that Astronomers are using is increasing rapidly, and typical datasets already include millions to billions of stars/galaxies. Typical datasets are now moving from the Gb to the Tb regime. This project would involve identifying parts of Astropy where performance can be improved, and speeding up the code while maintaining readability and functionality. This will include writing new performance tests using the [asv](https://github.com/spacetelescope/asv) performance monitoring tool.

* Develop an advanced web interface for browsing/viewing user- and developer-contributed tutorials. [@adrn]