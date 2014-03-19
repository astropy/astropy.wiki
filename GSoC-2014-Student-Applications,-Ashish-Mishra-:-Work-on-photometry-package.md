**University Information**

    University: Indian Institute of Space Science and Technology
    Major: Physical Sciences 
    Current Year and Expected Graduation date: 4th Year, September,2014
    Degree: B. Tech

***

**Project Proposal Information**

    Proposal Title: Astropy :  Work on photometry package
#Proposal Abstract
The project aims to do photometry based on WCS. WCS transformation allows us to switch between pixel space to world coordinates and vice-versa. Doing photometry based on world coordinates has its own advantages.                                                                                                            While analyzing an image, we measure the position of the astronomical object in the pixel space. Doing several similar analysis on the multiple images does not guarantee the unique coordinates for the object which makes the photometry difficult. With the WCS transformation, we switch to say equatorial cooridinate system where the object's coordinates are its right ascension (RA) and declination (Dec) which are fixed for a given object. Standard FITS uses a sequence of operations to transform the x, y coordinates of a pixel to RA and Dec. Thus this transformation ensures unique coordinates and doing photometry based on this will be a lot more easier. The project work is on the photutils package involving its integration into the core Astropy package.

#Project Plan
As the period from May 19 to August 18 is free for me, I am planning to give my maximum time to this project and I will try to familiarize myself with the coding stuffs beforehand. Below is the brief plan of my project work.

### Integration with astropy.wcs and astropy.coordinates(1 month)
During the first month, I'll focus on the integration of photutils package with the astropy.wcs and astropy.coordinates.
### Aperture photometry documentation(1/2 month)

### PSF/PRF documentation(1/2 month)

### Accuracy tests(1 month)

### Source detection (if time allows)        