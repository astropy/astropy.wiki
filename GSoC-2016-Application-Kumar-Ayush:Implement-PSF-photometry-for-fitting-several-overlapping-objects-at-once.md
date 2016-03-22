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

**University**: Indian Institute of Technology, Bombay<br />
**Major**: Engineering Physics<br />
**Current Year and Expected Graduation date**: Sophomore, graduating in 2018<br />
**Degree**: B. Tech

## Project Proposal

**Title**: [AstroPy] Implement PSF photometry for fitting several overlapping objects at once<br />
**Abstract**: There are several ways to do photometry and the package currently implements aperture photometry (just add up all the flux in an image in some some area) and single source point-spread-function (PSF) fitting (fit a function such as a Gaussian to the image). In many situations, sources may overlap in the image, e.g. when observing a dense star cluster, so that we need to fit many functions at once. However, the simple brute-force approach “just fit a model with hundreds of parameters” if there are hundreds of stars usually fails.

This project includes looking at other astronomy codes to see how they tackle the problem; select, modify and improve an algorithm that fits into the astropy modelling framework; implement this in python; and, if it turns out that speed is a problem, move speed-critical parts to Cython. To verify that the new code works, we will compare it to the solutions of established PSF photometry codes.

**Timeline**: <br />
<table>
  <tr>
    <th>Period</th>
    <th>Task</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>April 25-<br />April 29</td>
    <td><i>End of semester Examinations</i></td>
    <td>I will have my end semester examinations till April 30. I should spend this time studying for them, but I would want to get familiar with the people who have worked on photutils during my leisure time this week.</td>
  </tr>
  <tr>
    <td>May 2-<br />May 6</td>
    <td>Measuring the mountain</td>
    <td><a target="_blank" href="http://arxiv.org/abs/1212.0564">arXiv:1212.0564</a> provides a performance comparison for source extraction between DAOPHOT/ALLSTAR and SExtractor. Their emphasis is on the reliability of detection and quality of results in terms of magnitudes and centroids. <br />Inspired by the scientific methods used here, I would run a similar test comparing the performance of photutils and IRAF DAOPHOT/ALLSTAR in crowded stellar fields. It is intentional on my part to talk of 'stars' instead of 'objects' at this stage. 
<br /> You would notice and point out that I am already placing an emphasis on DAOPHOT. Being a part of IRAF, DAOPHOT stands to be the standard among professional astronomers as of now. Before we step into checking what else is available, I believe it is a safer bet to try imitating DAOPHOT's results</td>
  </tr>
  <tr>
    <td>May 9-<br />May 13</td>
    <td>What do we miss?</td>
    <td>There is an implementation for DAOPHOT's daofind in photutils.detection.findstars which supposedly naively attempts to fit for as many stars in a region without taking any special care for overlapped functions. I need to verify the current implementation in detail and then jot down the details of how we differ from the DAOPHOT implementation. <br /><i><b>#TODO</b>: Talk to mentor about the code</i></td>
  </tr>
  <tr>
    <td>May 16-<br />May 20</td>
    <td>The Best Strategy</td>
    <td>Making a critical assumption that I have a detailed idea of implementation, I will discuss during this week with the community about the possible approaches to integrate it with the current framework. If all goes well, these discussions will move straight ahead to gory details of the code such as which methods to edit; what object classes need to be defined or used, which parts may later need to be cythonized and so on. 
    </td>
  </tr>
  <tr>
    <td>May 23-May 27</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>May 30-June 3</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>June 6-June 10</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>June 13-June 17</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>June 20-<br />June 25</td>
    <td>Midterm Evaluation</td>
    <td>One day can be devoted to midterm evaluations.</td>
  </tr>
  <tr>
    <td>June 27-July 1</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>July 4-July 8</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>July 11-July 15</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>July 18-July 22</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>July 25-July 29</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>August 1-August 5</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>August 8-August 12</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>August 15-August 23</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>August 24-August 30</td>
    <td><i>Party</i></td>
    <td>I would take some time to visit the beautiful beaches in Mumbai or maybe take a weekend off to Goa.</td>
  </tr>
</table>

**Pull Request**: https://github.com/astropy/photutils/pull/335<br />
**Additional Information**: A lot of challenges become easier for me as I have used AstroPy extensively in my projects. Please take a look at my Astro [Projects](http://cheekujodhpur.github.io/projects).

I used photutils in December 2015 to study variable star populations and microlensing events in globular clusters. The relevant code for this is documented in the appendix of our report [here](http://cheekujodhpur.github.io/media/nius-2015.pdf).