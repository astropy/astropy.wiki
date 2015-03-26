##Sub-organization information
### Sub-organization:
[Astropy](http://www.astropy.org/)

##Project proposal information
### Proposal Title:
Astropy: Efficient Modeling Fitting and Image Rasterization

### Proposal Abstract 

### Proposal Detailed Description/Timeline

Fitting models to sources in images is at the heart of astronomical research across the electromagnetic spectrum. However, convolving a sky model with the point spread function is computationally expensive and typically the limiting factor when fitting source models to data. Under-sampling results in large uncertainties and a loss of information at sub-pixel scales, so there must be a balance between resolution and CPU-time. By developing more efficient model fitting and image rasterization methods, higher precision can be achieved, translating directly into improved accuracy of scientific results. 

**Related Work**

**Approximate Timeline**
Community Bonding: Research methods, formulate API, become familiar with the existing framework.

Weeks 1-4 Implement basic missing features in the astropy.modeling package:
  - Fit parameter uncertainties
  - Poisson fit statistic
  - PSF-convolved models
  - Serialization of model parameters fit result
      - e.g. YAML, JSON or XML

Weeks 5-8: Develop methods for fast and precise rasterization of models:
  - Sparse subsampling
  - Resampling on model dependent grids
  - Anti-aliasing

Weeks 9-12: Build a showcase demo web application:
  - Develop a web browser based GUI
  - Display data, model and residual images
  - Display model and fit parameters.
  - Allow the user to adjust parameters
  - Allow the user to zoom and pan


**Bio**
I am a PhD candidate in Astronomy with plans to pursue a data science career in industry. The hacking has always been my favorite part of the research process, and I enthusiastically engaged with the still budding astroinformatics and “big data” movement. Although I’m an adept scientific hacker, the science result is the end-goal and the quality of the code used to get there is undervalued. The GSoC will allow me to grow as a developer while contributing to a project that is highly regarded within the field. The proposed work meshes well with my research, and it will be fun to incorporate my own data into the testing and demos. While academia isn’t right for me right now, I plan to keep one foot in the door and continue contributing to Astropy and other open source projects. With a number of telescopes slated for first-light within the next decade, computational expertise will be imperative to stay afloat in the oncoming flood of data. 

My research is focused on source-finding and classification in radio images from the Murchison Widefield Array using a novel approached based on machine learning techniques. The motivation was to minimize the number of assumptions and retain time-series information allowing for a self-consistent measure of source confidence in the presence of noise and artifacts.

### Links to patches:
