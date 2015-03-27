##Sub-organization information
### Sub-organization:
[Astropy](http://www.astropy.org/)

##Project proposal information
### Proposal Title:
Astropy: Efficient Modeling Fitting and Image Rasterization

### Proposal Abstract 

### Proposal Detailed Description/Timeline

Fitting models to sources in images is at the heart of astronomical research across the electromagnetic spectrum. However, convolving a source catalog with a point spread function to generate a sky model is computationally expensive and typically the limiting factor when fitting many sources in large images. Under-sampling results in large uncertainties and a loss of information at sub-pixel scales, so there must be a balance between resolution and CPU-time. By developing more efficient model fitting and image rasterization methods, higher precision can be achieved, translating directly into improved accuracy of scientific results. 

**Fast Model Rasterization** (5-6 weeks)
Currently, Astropy models have an _evaluate_ method that returns model values on a grid of pixel centers. A major challenge in rasterization of astronomical models however, is the need to maintain the model fidelity. For example, , if the PSF width of a source is on order of the pixel size, the model changes significantly across the pixel and a flux based solely on the sample at the pixel center would be erroneous. One approach to address this is by oversampling (e.g. [astropy.convolution.discretize_model] (http://docs.astropy.org/en/stable/api/astropy.convolution.discretize_model.html), but this is limited by computation time and is not efficient or feasible for large datasets.  It would be useful to add methods that allow for both fast and precise rasterization of models.

One potential approach, would be to add sampling information into the Model class that would essentially tell the rasterization function how to evaluate the model. The desire for this improvement has been [discussed](https://groups.google.com/forum/#!searchin/astropy-dev/sampling/astropy-dev/OcJKAKK9hfE/PtAGklENZWEJ) within the Astropy community. A concrete first step would be to add a bounding box that would restrict the oversampling to some region around a source containing a majority of its flux. Further development can then build on this. For example the oversampling factor may be allowed to vary based on the gradient of the model. 

If more complex sampling is desired, it may be necessary to re-project to the data grid after model evaluation. Re-projection would likewise require flux-conservation. The [reproject](http://reproject.readthedocs.org/en/latest/reproject/index.html) package contains a 'flux-conserving' mode based on [Montage](http://montage.ipac.caltech.edu/index.html), a fast and scalable astronomical mosaic building software. Reproject is still in an experimental phase and requires further development. While this would be beyond the scope of this project, I can begin to contribute valuable improvements. One need that I am able to address is the ability to re-project images and models to and from HEALPIX. 

**Model Class Development** (optional, 1-2 weeks)
Given time, one improvement to the model class that can be implemented fairly quickly, would be the ability to store model fit parameters in a common format such as JSON, YAML, or XML. This simple addition would allow researchers to use Astropy more easily in conjunction with other analysis and visualization tools, increasing it's value to the community. Further, this improvement would be directly applicable to the web app demo in order to communicate the user-input model parameters between Javascript and Python.

**Interactive Web App Demonstration** (5-6 weeks)
During the second half of the project, I will develop an interactive web application of the fast model rasterization methods to showcase the new capabilities to the astronomical community. I will use [JS9](http://js9.si.edu/), a web-based implementation of DS9, the standard software for displaying astronomical FITS images. The existing Python interface [pyJS9](https://github.com/ericmandel/pyjs9) will allow for the development of on-the-fly re-computation and rasterization of models given user inputs. There are a number of ways that this could proceed. What I envision is a display of the data, model, and residual images. The user can interact with the images in all of the familiar ways with JS9 (zoom, scale, pan, etc.) but also be able to adjust the PSF parameters to compute a new model and residual in near real-time. A user-friendly, "flashy" product will be beneficial in terms of exposure for both the Astropy and JS9 projects. For this demo, I plan to use data images from the Murchison Widefield Array Epoch of Reionization experiment and the source catalogs that I've built as part of my PhD [research](http://www.mwatelescope.org/images/documents/2014-tempe/talks/SessionG_CarrollPatti_MWA_EoR_Catalog_MachineLearning.pdf) (publication in prep.). 


**Approximate Timeline**
April 27 - May 25: Community Bonding Period
Research methods, communicate with mentors and community to develop a concrete plan of action.
Week 1: Begin work implementing 
Week 2: 
Week 3: 
Week 4: 
Week 5: 
Week 6: midterm evaluation
July 3: Midterm Deadline
Week 7: 
Week 8: 
Week 9: 
Week 10: 
Week 11: 
Week 12:
Week 13-14: Scrub code, write tests, improve documentation, final evaluation.
Aug 28: Final Deadline


### Links to patches: