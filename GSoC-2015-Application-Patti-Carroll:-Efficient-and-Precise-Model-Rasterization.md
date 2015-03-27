Please see the final application [here](http://www.google-melange.com/gsoc/proposal/review/student/google/gsoc2015/patti/5629499534213120?validated=True#)


##Python Software Foundation
##2015 Google Summer of Code Proposal 

###Sub-organization information
Astropy


###Student Information

Name: Patricia Carroll
Email: pa07carr@gmail.com 
Telephone: +1 (518) 729-0172
Time zone: PDT
Source control username(s): github.com/patti
Twitter: @astronomista
Home Page:  patti.github.io
LinkedIn: www.linkedin.com/in/pattica
Blog:  www.astronomista.blogspot.com
GSoC Blog RSS feed:  http://astronomista.blogspot.com/feeds/posts/default?alt=rss

University Information

University: University of Washington
Major: Astronomy
Expected Graduation date: 12/2015
Degree: PhD
  

###Background

I am a PhD candidate in Astronomy with plans to pursue a career in data science. The hacking has always been my favorite part of the research process, and I enthusiastically engaged with the still budding astroinformatics and “big data” movement. Although I’m an adept scientific hacker, this means that the science result is the end-product and the quality of the code used to get there is often undervalued. The GSoC will allow me to grow as a true developer while contributing to a project that is highly regarded within the field. The proposed work meshes well with my research, and it will be fun to incorporate my own data into the testing and demos. While academia isn’t right for me right now, I plan to keep one foot in the door and continue contributing to Astropy and other open source projects in the future. 

Summary of technical skills and experience:

- 8 years of experience coding in Python and familiarity with all of the standard astronomy and statistics packages
- Basic knowledge of SQL and relational databases
- Experience with Git version control 
- Experience with distributed computing
- Completed graduate level coursework in Statistics, Machine Learning, Python for Scientific Computing, and "Big Data" in Astronomy
- Participated in Astro Hack Week (Seattle, 2014), Astroinformatics (Sydney, 2013; travel grant recipient), and PyCamp (Seattle, 2011)

 

###Project Proposal Information

**Proposal Title**

Astropy: Efficient and Precise Model Rasterization


**Proposal Abstract** 
Fitting models to sources in images is at the heart of astronomical research across the electromagnetic spectrum. However, evaluating complex models precisely on large scales is computationally expensive. Under-sampling results in large uncertainties and a loss of information at sub-pixel scales, so there must be a balance between model resolution and CPU-time. By developing more efficient model rasterization methods in Astropy, higher precision can be achieved, translating directly into improved accuracy of scientific results. 

The two primary goals of this project are to 1) Develop a more efficient model rasterization method for Astropy, and 2) Develop a "showcase" web app demo using pyJS9 to interface Astropy with JS9 in the browser. 


**Proposal Detailed Description/Timeline**
The full proposal as described below is ambitious, and so parts marked as "optional" will be completed as time allows. While not explicitly stated, I recognize that a significant amount of the time required to develop production quality code will involve extended discussions on methods and API, writing documentation, and developing tests and benchmarks. These tasks are implied. 

 
**Fast Model Rasterization** (5-6 weeks)
Currently, Astropy models have an evaluate method that returns model values on a grid of pixel centers. A major challenge in rasterization of astronomical models however, is the need to maintain the model fidelity. For example, if the PSF width of a source is on order of the pixel size, the model changes significantly across the pixel and a flux estimated from a single sample at the pixel center would be erroneous. One approach to address this is by oversampling (e.g. astropy.convolution.discretize_model, but this is limited by computation time and is not efficient or feasible for large datasets. It would be useful to add methods that allow for both fast and precise rasterization of models.

One potential approach, would be to add sampling information into the Model class that would essentially tell the rasterizing function how to evaluate the model. The desire for this improvement has been discussed within the Astropy community. A concrete first step would be to add a bounding box that would restrict the oversampling to some region around a source containing a majority of its flux. Further development can then build on this. For example, the oversampling factor may be allowed to vary based on the gradient of the model.

(Optional)
If more complex sampling is desired, it may be necessary to re-project to the data grid after model evaluation. Re-projection would likewise require flux-conservation. The reproject package contains a 'flux-conserving' mode based on Montage, a fast and scalable astronomical mosaic building software. While promising, reproject is still in an experimental phase. Although the required development is beyond the scope of this project, I can begin to contribute valuable improvements. One need that I can address is the ability to re-project images and models to and from HEALPIX using healpy.

**Interactive Web Application** (5-6 weeks)
During the second half of the project, I will develop an interactive web application to showcase the fast model rasterization methods to the astronomical community. I will use JS9, a web-based implementation of DS9, the standard software for displaying astronomical FITS images. The existing Python interface pyJS9 will allow for the development of on-the-fly re-computation and rasterization of models given user inputs.

There are a number of ways that this could proceed. What I envision is a display of the data, model, and residual images. The user can interact with the images in all of the familiar ways with JS9 (zoom, scale, pan, etc.) but also be able to adjust the PSF parameters to compute a new model and residual in near real-time. I plan to use data images from the Murchison Widefield Array Epoch of Reionization experiment and the source catalogs that I've built as part of my PhD research (publication in prep.). 

Developing a user-friendly, "flashy" product will give positive exposure to both the Astropy and JS9 projects. Further, this web app can be expanded upon in the future to demo other Astropy capabilities. 


**Model Parameter Serialization** (optional, 1-2 weeks)
Given time, another improvement to the model class that can be implemented fairly quickly, would be the ability to store model fit parameters in a common format such as JSON, YAML, or XML. This simple addition would allow researchers to use Astropy more easily in conjunction with other analysis and visualization tools, increasing it's value to the astronomical community. Further, this improvement would be directly applicable to the web app demo in order to efficiently communicate the user-input model parameters between Javascript and Python.

**Approximate Timeline**

Community Bonding Period:

Research methods and become familiar with the Astropy API. Communicate with mentors and community to develop a concrete plan of action and agree on API for additions to the Model class.

Week 1: Add oversampling bounding box parameters to the Model class.

Weeks 2-3: Add a mode to astropy.convolution.discretize_model to sample the model based on the bounding box parameters.

Week 4: Develop functions to evaluate timing benchmarks and test model precision vs computation time.

Week 5: (optional) Add Healpix re-projection function to the reproject package.

Weeks 6-7: (optional) Develop method to serialize model parameters. Complete midterm evaluation.

Week 8-9: Build the skeleton of the web application user interface based on JS9, adding multiple image panels and input features for model parameter adjustments.

Week 9: Develop the back-end code for model rasterization and store the results to FITS format with the appropriate WCS header information.

Week 10-11: Use pyJS9 to tie in the back-end, execute the model analysis in response to user actions, and update the images with the results.

Week 12: (optional) Add features such as model fit statistics. Incorporate other data images and source catalogs. 

Week 13-14: Scrub code, write tests, improve documentation, final evaluation.


###Link to a patch
[Timing benchmark for make_gaussian_sources](https://github.com/astropy/<wbr/>photutils-benchmarks/pull/2)

 

###Other Schedule Information

- June 1-5: I'm attending the Penn State Summer School in Statistics for Astronomers. I'll begin coding May 18 to make up for lost time. 

- I'm applying for the Data Science for Social Good internship with the eScience Institute at the University of Washington. The GSoC would be my preferred project. 
 