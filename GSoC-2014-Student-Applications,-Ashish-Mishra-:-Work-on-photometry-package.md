**University Information**

    University: Indian Institute of Space Science and Technology
    Major: Physical Sciences 
    Current Year and Expected Graduation date: 4th Year, September,2014
    Degree: B. Tech

***

**Project Proposal Information**

    Proposal Title: Astropy :  Work on photometry package
#     Proposal Abstract
The project aims to do photometry based on WCS. WCS transformation allows us to switch between pixel space to world coordinates and vice-versa. Doing photometry based on world coordinates has its own advantages.                                                                                                            While analyzing an image, we measure the position of the astronomical object in the pixel space. Doing several similar analysis on the multiple images does not guarantee the unique coordinates for the object which makes the photometry difficult. With the WCS transformation, we switch to say equatorial cooridinate system where the object's coordinates are its right ascension (RA) and Declination (Dec) which are fixed for a given object. Standard FITS uses a sequence of operations to transform the x, y coordinates of a pixel to RA and Dec. Thus this transformation ensures unique coordinates and doing photometry based on this will be a lot more easier. The project work is on the photutils package involving its integratiion into the core Astropy package.

## Project Plan
1. Implement support for using non-pixel coordinates (see the
'Integration with astropy.wcs and astropy.coordinates' section in the
API document).

- Work on significantly improving the documentation for aperture
photometry, including real-life examples.

- Create the documentation for the PSF/PRF functionality that is
currently under review and will be merged by then.

- Carry out tests of the accuracy of the current implementations,
using real data and other photometry tools (DAOPhot, Sextractor, etc.)

- And if time allows, implement any other aspects of the API document
that have not yet been implemented, such as source detection.
        