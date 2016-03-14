## Organization
OpenAstronomy

## Sub Organization
AstroPy

## Personal Information

**Name**: Kumar Ayush<br />
**Email**: cheekujodhpur@gmail.com<br />
**Telephone**: +91 946 88 54691<br />
**Time zone**: GMT +5:30<br />
**IRC**: <br />
**Github username**: cheekujodhpur<br />
**Homepage**: http://cheekujodhpur.github.io<br />
**Blog**:

## University Information

**University**: Indian Institute of Technology, Bombay
**Major**: Engineering Physics
**Current Year and Expected Graduation date**: Sophomore, graduating in 2018
**Degree**: B. Tech

## Project Proposal

**Title**: [AstroPy] Implement PSF photometry for fitting several overlapping objects at once<br />
**Abstract**: There are several ways to do photometry and the package currently implements aperture photometry (just add up all the flux in an image in some some area) and single source point-spread-function (PSF) fitting (fit a function such as a Gaussian to the image). In many situations, sources may overlap in the image, e.g. when observing a dense star cluster, so that we need to fit many functions at once. However, the simple brute-force approach “just fit a model with hundreds of parameters” if there are hundreds of stars usually fails.

This project includes looking at other astronomy codes to see how they tackle the problem; select, modify and improve an algorithm that fits into the astropy modelling framework; implement this in python; and, if it turns out that speed is a problem, move speed-critical parts to Cython. To verify that the new code works, we will compare it to the solutions of established PSF photometry codes.

**Timeline**: <br />
**Pull Request**: https://github.com/astropy/photutils/pull/335<br />
**Additional Information**: A lot of challenges become easier for me as I have used AstroPy extensively in my projects. Please take a look at my Astro [Projects](http://cheekujodhpur.github.io/projects).

I used photutils in December 2015 to study variable star populations and microlensing events in globular clusters. The relevant code for this is documented in the appendix of our report [here](http://cheekujodhpur.github.io/media/nius-2015.pdf).