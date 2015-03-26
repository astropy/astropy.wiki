##Sub-organization information
### Sub-organization:
[Astropy](http://www.astropy.org/)

##Project proposal information
### Proposal Title:
Astropy: Efficient Modeling Fitting and Image Rasterization

### Proposal Abstract 

### Proposal Detailed Description/Timeline

Fitting models to sources in images is at the heart of astronomical research across the electromagnetic spectrum. However, convolving a source catalog with a point spread function to generate a sky model is computationally expensive and typically the limiting factor when fitting many sources in large images. Under-sampling results in large uncertainties and a loss of information at sub-pixel scales, so there must be a balance between resolution and CPU-time. By developing more efficient model fitting and image rasterization methods, higher precision can be achieved, translating directly into improved accuracy of scientific results. 

**Model Rasterization** (5-6 weeks)
Currently, Astropy models have an _evaluate_ method that returns model values on a grid of pixel centers. A major challenge in rasterization of astronomical models is the need to maintain fidelity, e.g. flux conservation. One approach is oversampling (e.g. [astropy.convolution.discretize_model (http://docs.astropy.org/en/stable/api/astropy.convolution.discretize_model.html), but this is limited by computation time and is not efficient or feasible for large datasets.  It would be useful to add methods that allow fast and precise rasterization of models, similar to what graphics libraries do.

The [reproject](http://reproject.readthedocs.org/en/latest/reproject/index.html) package is a promising attempt at re-projection based on [Montage](http://montage.ipac.caltech.edu/index.html), a fast and scalable astronomical mosaic building software. Reproject is still in an experimental phase and requires further development and testing. PyOpenGL, Sherpa, and SkyMaker are other Python-based open source projects that address model rasterization issues. During the community bonding period, I will research and evaluate potential approaches, contribute to ongoing discussion (gammapy issues #232 and #233), and work with my mentors to to determine the best plan of action that is executable with an appropriate time frame. 

**Model Class Improvements** (optional, 2 weeks)

One improvement to the model class that can be implemented fairly quickly, would be the ability to store model fit parameters in a common format such as JSON, YAML, or XML. This simple addition would allow researchers to use Astropy more easily in conjunction with other analysis and visualization tools, increasing it's value to the community. Estimating the uncertainties on model parameters is another potential improvement that could be implemented fairly quickly given existing tools in scipy and scikit-learn. Development of the model class will require overhead time for API discussions though astropy-dev, which may be beyond the scope of this project and be left to future contributions. 

**Interactive Demonstration** (5-6 weeks)
During the final month of the project, I will develop an interactive web application of the fast model rasterization methods to showcase Astropy capabilities to the astronomical community. I will use [JS9](http://js9.si.edu/), a web-based implementation of DS9, the standard software for displaying astronomical FITS images. The existing Python interface [pyJS9](https://github.com/ericmandel/pyjs9) will allow for the development of on-the-fly re-computation of models given user inputs. I'll build on current functionality to run back-end analysis in response to user actions. For this demo, I plan to use data and source catalogs from my PhD research. This user-friendly "flashy" product will be beneficial in terms of exposure for both the Astropy and JS9 projects.   


**Approximate Timeline**


### Links to patches: