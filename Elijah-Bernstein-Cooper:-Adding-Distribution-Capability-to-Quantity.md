# GSoC 2015 Application (Draft)
***
## Sub-organization

[Astropy](http://www.astropy.org/)

## Student Information

- **Name**: Elijah Bernstein-Cooper
- **Email**: e.bernsteincooper@gmail.com
- **Telephone**: (608) 628-8288
- **Time zone**: Central
- **IRC network**: astro.wisc.edu
- **Source Control Username**: Github: [ezbc](https://github.com/ezbc)
- **Twitter**: [ebernste1](https://twitter.com/ebernste1)
- **Home page**: http://www.astro.wisc.edu/~ezbc/
- **Blog**: http://ezbc.github.io/website/blog.html
- **RSS Feed**: http://ezbc.github.io/website/atom.xml

## University Information

- **University**: University of Wisconsin Madison
- **Degree**: Pending PhD in Astronomy
- **Expected Graduation Date**: 2017

## Background
I'm a second-year PhD student in astronomy at the [University of Wisconsin Madison](http://www.astro.wisc.edu/) using large 3D and 2D observations to determine how molecular hydrogen forms. 

I have written more than 10,000 lines of code in Python to accomplish my research. This includes using libraries such as Astropy, Numpy and Scipy for array and matrix manipulation, minimization, and statistical analysis of a variety of observational data. One [example project](https://bitbucket.org/ezbc/planckpy) I've developed is to extract the Planck satellite archival data in HEALPix projection to smaller regions in Cartesian projection. I've written many [Python modules](https://bitbucket.org/ezbc/python_modules) and [analysis scripts](https://bitbucket.org/ezbc/scripts_and_logs) for personal use as well.

## Project Proposal Information

### Proposal Title

### Proposal Abstract

### Proposal Detailed Description & Timeline

1) This project would be with Erik Tollerud and Adrian Price-Whelan.  It's probably the hardest one listed in that a lot of it will require thinking about just how this will fit into the existing coordinate API and hence may require some trial and error, as well as interaction with the community about how things will be most understandable for others. You might want to check out [APE5](https://github.com/astropy/astropy-APEs/blob/master/APE5.rst) for an overview of the design philosophy (which this project should fit in with).

2) Adding distribution subclass to Quantity class.

* The distribution class will be a subclass of Quantity where one of the axes is just samples from a distribution.  It will have convinience methods to let a user treat it like a quantity based on the median or something like that when it makes sense, but the core of it will just be a Quantity with an extra dimension.
* First you'll need to finalize the API for the Distribution class you'll be adding.  I and some of the other astropy devs have a pretty good idea of what this should look like, but some of the details like the exact name of certain methods still need to be determined.
* Once that's done, you can start implementing this API.  This includes writing a comprehensive test suite to make sure it works the way we think it should
* Next, we'll want to add some functionality to make it easy to create common distributions like Gaussian/Normal or Poisson distributions, given a particular quantity.
* After that, we'll need to write a section of the documentation about how to actually use it.
* *If* there's time remaining at that point, we can consider adding more generalized tricks like allowing some of the Distributions to act like analytic distributions, rather than samples.  But that's sort of "bonus" - once you've reached the last bullet point I'd consider the project done and sucessful.

## Other Schedule Information

