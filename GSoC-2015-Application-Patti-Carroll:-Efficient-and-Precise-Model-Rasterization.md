Please see the final application [here](http://www.google-melange.com/gsoc/proposal/review/student/google/gsoc2015/patti/5629499534213120?validated=True#)




##Sub-organization information
### Sub-organization:
[Astropy](http://www.astropy.org/)

##Project proposal information
### Proposal Title:
Astropy: Efficient and Precise Model Rasterization

### Proposal Abstract 
Fitting models to sources in images is at the heart of astronomical research across the electromagnetic spectrum. However, evaluating complex models precisely on large scales is computationally expensive. Under-sampling results in large uncertainties and a loss of information at sub-pixel scales, so there must be a balance between model resolution and CPU-time. By developing more efficient model rasterization methods, higher precision can be achieved, translating directly into improved accuracy of scientific results. 
### Proposal Detailed Description/Timeline


**Bio & Background**
I am a PhD candidate in Astronomy with plans to pursue a data science career. The hacking has always been my favorite part of the research process, and I enthusiastically engaged with the still budding astroinformatics and “big data” movement. Although I’m an adept scientific hacker, this means that the science result is the end-product and the quality of the code used to get there is undervalued. The GSoC will allow me to grow as a true developer while contributing to a project that is highly regarded within the field. The proposed work meshes well with my research, and it will be fun to incorporate my own data into the testing and demos. While academia isn’t right for me right now, I plan to keep one foot in the door and continue contributing to Astropy and other open source projects in the future. 

Summary of technical skills and experience:

- 8 years of experience coding in Python and familiarity with all of the standard astronomy and statistics packages
- Basic knowledge of SQL and relational databases
- Experience with Git version control 
- Experience with distributed computing
- Completed graduate level coursework in Statistics, Machine Learning, Python for Scientific Computing, and "Big Data" in Astronomy
- Participated in Astro Hack Week (Seattle, 2014), Astroinformatics Conference (Sydney, 2013; travel grant recipient), and the Penn State Summer School in Statistics for Astronomers (Penn State, June 2015)


**Fast Model Rasterization** (5-6 weeks)
Currently, Astropy models have an _evaluate_ method that returns model values on a grid of pixel centers. A major challenge in rasterization of astronomical models however, is the need to maintain the model fidelity. For example, if the PSF width of a source is on order of the pixel size, the model changes significantly across the pixel and a flux based solely on the sample at the pixel center would be erroneous. One approach to address this is by oversampling (e.g. [astropy.convolution.discretize_model] (http://docs.astropy.org/en/stable/api/astropy.convolution.discretize_model.html), but this is limited by computation time and is not efficient or feasible for large datasets.  It would be useful to add methods that allow for both fast and precise rasterization of models.

One potential approach, would be to add sampling information into the Model class that would essentially tell the rasterizing function how to evaluate the model. The desire for this improvement has been [discussed](https://groups.google.com/forum/#!searchin/astropy-dev/sampling/astropy-dev/OcJKAKK9hfE/PtAGklENZWEJ) within the Astropy community. A concrete first step would be to add a bounding box that would restrict the oversampling to some region around a source containing a majority of its flux. Further development can then build on this. For example, the oversampling factor may be allowed to vary based on the gradient of the model. 

(Optional)
If more complex sampling is desired, it may be necessary to re-project to the data grid after model evaluation. Re-projection would likewise require flux-conservation. The [_reproject_](http://reproject.readthedocs.org/en/latest/reproject/index.html) package contains a 'flux-conserving' mode based on [Montage](http://montage.ipac.caltech.edu/index.html), a fast and scalable astronomical mosaic building software. Reproject is still in an experimental phase and requires further development. While this is far beyond the scope of this project, I can begin to contribute valuable improvements. One need that I can address is the ability to re-project images and models to and from HEALPIX using [healpy](https://github.com/healpy/healpy). 

**Interactive Web App Demonstration** (5-6 weeks)
During the second half of the project, I will develop an interactive web application of the fast model rasterization methods to showcase the new capabilities to the astronomical community. I will use [JS9](http://js9.si.edu/), a web-based implementation of DS9, the standard software for displaying astronomical FITS images. The existing Python interface [pyJS9](https://github.com/ericmandel/pyjs9) will allow for the development of on-the-fly re-computation and rasterization of models given user inputs. There are a number of ways that this could proceed. What I envision is a display of the data, model, and residual images. The user can interact with the images in all of the familiar ways with JS9 (zoom, scale, pan, etc.) but also be able to adjust the PSF parameters to compute a new model and residual in near real-time. A user-friendly, "flashy" product will be beneficial in terms of exposure for both the Astropy and JS9 projects. For this demo, I plan to use data images from the Murchison Widefield Array Epoch of Reionization experiment and the source catalogs that I've built as part of my PhD [research](http://www.mwatelescope.org/images/documents/2014-tempe/talks/SessionG_CarrollPatti_MWA_EoR_Catalog_MachineLearning.pdf) (publication in prep.). 


**Model Serialization** (optional, 1-2 weeks)
Given time, another improvement to the model class that can be implemented fairly quickly, would be the ability to store model fit parameters in a common format such as JSON, YAML, or XML. This simple addition would allow researchers to use Astropy more easily in conjunction with other analysis and visualization tools, increasing it's value to the community. Further, this improvement would be directly applicable to the web app demo in order to efficiently communicate the user-input model parameters between Javascript and Python.

**Approximate Timeline**

Community Bonding Period:
Research methods and become familiar with the Astropy API. Communicate with mentors and community to develop a concrete plan of action and agree on API for additions to the Model class. 

Week 1: Add bounding box parameters to Model class

Weeks 2-3: A a mode to _astropy.convolution.discretize_model_ to sample the model based on the bounding box parameters in the Model class. 

Week 4: Develop functions to evaluate the timing benchmarks and test model precision vs computation time.

Week 5: Add Healpix re-projection function to the _reproject_ package

Weeks 6-7: Begin Development of method to serialize model parameters. Midterm evaluation

Week 8: Build skeleton of the JS9 web application

Week 9: Develop the back-end code for model evaluation and rasterization

Week 10: Add input features for model parameters to the JS9 user interface

Week 11: Write to execute back-end analysis in response to user changes and update images

Week 12: Add model fit statistics or other data images and source lists. 

Week 13-14: Scrub code, write tests, improve documentation, final evaluation.


### Links to patches:
[Timing benchmark for make_gaussian_sources](https://github.com/astropy/photutils-benchmarks/pull/2#issuecomment-86595137)