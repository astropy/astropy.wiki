# Sub-organization information
Astropy

# Student Information
Name -Shahnawaz Ahmed

IRC - sahmed95

Github username - sahmed95

Email - shd339@gmail.com

Blog - http://sahmed95.blogspot.in/

# University Information

University: BITS Pilani K K Birla Goa Campus

Major: Physics, Electrical and Electronics Engineering

Current Year and Expected Graduation date: 2nd Year, August 2018

Degree: M.sc.(Hons.) in Physics, B.E.(Hons.) in Electrical and Electronics Engineering


# Programming experiences

I started exploring Machine Learning last summer and have used Python as my preferred programming language ever since. I have ported a few octave implementations of machine learning algorithms like SVM, Neural Networks etc to python using Numpy and Matplotlib. As part of my summer project, I worked on a neural network model to predict malignancy of breast cancer masses based on data from around 900 patients.

For collecting data related to real estate price fluctuations I developed scripts for web scrapping using BeautifulSoup and Regular Expressions. 

I run an automated service for lawyers which notifies them of their cases via an SMS after searching a list of cases from the website of the High Court. This involved a fair use of regular expressions and I learnt the basics of NLTP while developing the service. This was my first experience of implementing a real world service using python and I managed to grow a customer base of over 80 lawyers who tested my service. This project also introduced me to Google App Engine and scheduling.    

I have also used NetworkX to create graphs outlining relationships between suburbs of Mumbai city based on the correlations between the price fluctuations in real estate. I am currently exploring javascript libraries like d3js for data visualization. 

I did a 2 month summer course in Java Programming and have completed one semester of Programming with C.

This is my 3rd year of using Linux and I have completely changed my preference to open source softwares (Replacing Photoshop with GIMP, Adobe Studio with Audacity)

I prefer sublime text for writing code. 

With regards to Astropy, I am familiar with the coordinates package, its use and structure. I have also fixed some issues (3495,3505) for Astropy and I am getting familiar with the workflow for Astropy developers. Being new to open source development, I have been reading up on good practices and the pythonic way of writing code. 

This will be my first time contributing to open source and I believe that it will be a learning opportunity for me. I am quick learner and I intend to use this opportunity to dive into the world of open source development.

My physics background suits perfectly for the project I intend to take up. I have dealt with coordinate transformations in Classical Mechanics using Euler angles and other transformation matrices. I have also completed one semester of Introductory Astronomy and hence have beginner level knowledge of astronomical coordinate systems. More on this at the end of the application. 


# Project Proposal Information

Astropy : Implement framework for handling velocities and velocity transforms in astropy.coordinates

## Proposal Abstract

The coordinates subpackage in Astropy currently only supports transforming positional coordinates. Astropy intends to develop a consistent framework for also transforming velocities (e.g., proper motion to proper motion, or proper motion to cartesian) with full support for barycentric, galactocentric, and LSR motion. I wish to lay the first stone in building this framework by implementing a new class to handle velocities and carry out transformations similar to the existing class for handling coordinates (SkyCoord).
 
Keeping in mind the discussion on the planned architecture of the astropy.coordinates subpackage by astropy mentors, this framework will try to provide a more user-friendly interface while splitting the class hierarchy.

This project is a huge new addition and a very important core feature implementation. As a result, it will require a lot of review, core development, collaboration and feedback from astropy developers before getting merged as a core package. However, this GSoC project can be the first attempt towards implementing a unified handling of coordinates and velocities in Astropy and can be an affiliated package.

### Deliverables
* Create a new class to store velocity in the existing astropy coordinates systems (Galactic, ICRS, FK4, FK5) 

* Write functions for handling velocity transformations (Use SOFA/ERFA library) 

* Write an Ipython notebook explaining the use of the velocity object

## Detailed description

SkyCoord will serve as the reference for the implementation of the velocity framework. The same concept of “transformation graph” will be used to search for the shortest path from the starting velocity to the target. Like the coordinate transformations, this allows only the simplest transformations to be defined, and the package will automatically determine how to combine those transformations to get from one system to another.

* The first part of the project will deal with making a new class for storing velocities in the format already used for coordinates. This means that the user can create velocity objects as easily as : 
``` python
v = SkyVel(x=0, y=1, z=2, unit='km_per_sec', frame = 'ICRS')
```
The units can be formed as u.kilometer/u.second by using a combination of available fundamental units from astropy.units. 

This can be followed by storing velocities in cylindrical, spherical, lon/lat and polar representations.   

The next step will be adding support for different frames such as Galactic, FK4, FK5, etc and running validation tests to check for all cases of input and dealing with missing values of input or mis-match between specified frame and the values supplied.

...More details on defining velocity storage class  
  
* Transformations

There are several code snippets available online which carry out these transformations and they will help with the implementation in a pythonic way written along the lines of SkyCoord class. Some examples are as follows : 

http://www.lpl.arizona.edu/~ianc/python/_modules/astrolib.html
https://pythonhosted.org/Astropysics/coremods/coords.html
http://idlastro.gsfc.nasa.gov/ftp/pro/astro/glactc_pm.pro

I intend to use these examples to start with simple implementations for transforming proper motion to cartesian velocities and vice versa. Since the position of the object will be required to calculate angular velocities (proper motion), the velocity class can inherit SkyCoord and take an input giving the position of an object.

The call for transformation will be similar to the coordinate transformation call (.transform_to())

Once proper motion transformations are implemented using standard transformation matrices, the next step would be to look at the use of ERFA/SOFA libraries for transformation using Cython. This will ensure that the conversions follow strict IUA guidelines. 
...More on transformations 

# ..Time line

* 
*


# Physics background

I am in my 2nd year of a 5 year dual degree in Physics (M.sc.) and Electrical & Electronics Engineering (B.E.). I am very passionate about Physics and plan to make a career in academics and research. I started exploring scientific computing after doing a project for my Introductory Astronomy course which dealt with Quantification of dark matter in the solar system using Galaxy Rotation Curves. I realized the importance of having good programming skills as a physicist and ever since I have tried to learn more about scientific computation. I have completed a semester of Classical Mechanics using both Lagrangian and Hamiltonian formulations and have dealt with coordinate and velocity transformations (using Euler angles). This is one of the reasons that draws me to the project. I am currently working on a project in statistical analysis in which I am trying to study the time evolution of a network representing the relationship between real estate price fluctuations among different suburbs of Mumbai city.