***

<center><h1>Google Summer of Code 2016 Proposal<h1></center>


## Personal Details

- Name: Sharad Mirani
- Email: sharad157@gmail.com
- GitHub/Bitbucket: sharadmirani
- Skype: sharad.mirani
- IRC Handle: sharad
- Blog: https://sharadgsoc2016.wordpress.com/
- RSS Feed: https://sharadgsoc2016.wordpress.com/feed/
- PR Link: https://github.com/astropy/astropy/pull/4736, "Add get_moon function to astropy.coordinates"
- CV Link: http://home.iitb.ac.in/~sharad.mirani/CV.pdf
- Time-zone: IST (UTC+5:30)
- Primary Language: English
***

## University Information
    
- University: Indian Institute of Technology Bombay
- Major: Electrical Engineering
- Double Minor: Computer Science | Industrial Engineering and Operations Research
- Current year: 4th, Senior Undergraduate
- Graduation Date: June 2017
- Degree: Dual Degree (Bachelor + Master of Technology)
- Specialization: Communications and Signal Processing

***  

## Other GSoC Information
__Have you participated previously in GSoC? when? with which project?__ No. This is my first time. 

__Are you also applying to other projects?__
No. I'm applying only to Astropy, specifically for the Ephemerides and Astroplan projects.

__Expected working hours:__
My work will be done mostly in the night. 21:00 to 05:00 (IST) are ideal working times for me. But in general I can sleep and stay awake at any time of the day making it easier for me to work with people from different time zones.

__Holiday/Travel Plans and Availability:__
None. I will be available throughout the period of GSoC.

__Work Hours:__ Approximately 40 hours per week or the amount of time required to finish the tasks allocated for the week (whichever is higher).
***
## Background
I am a 20 year old mainly interested in Data Analysis and Astronomy. In my free time, I play nearly every racket sport, cricket and volleyball and binge watch TV series.

__Astronomy__:
I have represented India at :
- International Olympiad on Astronomy and Astrophyics 2011 and 2012 held in Poland and Brazil, respectively, bagging a Gold Medal at each event. In 2011, Team India was also awarded the Silver Medal in the team competition.
- Internation Astronomy Olympiad (Jr.) held in Ukraine where I got a Gold Medal with an International Rank 3.

Owing to this experience, I have served thrice as Student Facilitator for the Orientation-Cum-Selection Camp, handling academic arrangements and evaluation to select the Indian teams for International Astronomy Olympiads. Last year, the Indian team to the IOAA won 3 golds and the Best Team Award.

I have significant knowledge of theoretical astronomy, including astrometry, general relativity, positional astronomy and theoretical astrophysics, including high-energy phenomena, cosmology and so on. I have been working with Astropy for a course project in Astrophyiscs, and am familiar with the basic structure and coding style. I have worked on analyzing high energy spectra and ASM light curves from RXTE for fitting diskbb models to binary X-ray sources. Find the detailed report [here](http://home.iitb.ac.in/~sharad.mirani/RXTE_Report.pdf). I'm currently working on using Fermi and Astrosat CZTI data for detecting and localizing short gamma-ray bursts.

I have also been an integral part of Krittika - the Astronomy Club of IIT Bombay, leading a team of 5 dedicated members to organize 20 club sessions throughout the year 2014-15.

__Programming__: I have decent programming skills. I know and can code in Python efficiently and neatly. Writing readable and neat code, in my opinion, is very important especially in large codebases. I am currently learning how to use ``pytest`` and ``Sphinx`` so that once we start off, I can use it well.

Unfortunately, I do not have much experience with open source. But in my summer internship at Morgan Stanley - Strats & Modeling Division, I had the perfect experience required for this project. Essentially, I had to replicate and speed up the algorithm of pricing of financial products from C++ to Scala in a huge codebase. Writing tests for all the functions, devoting time to come up with the right API (and even variable names), experience with Git version control and writing the code in a sustainable and manageable manner is something I inculcated very well during this time. 

On the lines of linear programming, I have also done an internship in the Production & Quantitative Methods department of [IIM - A](http://www.iimahd.ernet.in/faculty-and-research/areas-and-groups/production-and-quantitative-methods.html) wherein I formulated & solved a constrained programming problem of survivable networks using IBM-ILOG CPLEX solver. In addition to that, I have a strong background in theoritical basics of optimization as I have been pursuing the wide range of courses as a part of my IEOR Minor.

All this being said, I am willing to learn about and implement algorithms that are new to me, and am usually enterprising and enthusiastic about work. I think I will make a good candidate for this project. Also, you can find the details of the projects mentioned above and more in my [CV here](http://home.iitb.ac.in/~sharad.mirani/CV.pdf).
***
## Project Information

### Proposal Title: Ephemerides for Solar System objects in Astropy along with Barycentric Correction

### Abstract:
An often-requested missing feature in Astropy is the ability to compute ephemerides: the on-sky location of Solar System objects like the planets, asteroids, or artificial satellites. I would start with implementing a ``get_moon`` and ``get_planet`` functions similar to the existing ``get_sun`` to familiarize myself with the major concepts in the astropy.coordinates subpackage. The later and more interesting part of the project will involve using the orbital elements that the JPL Solar System dynamics group has already complied (there is already a package to read these files: JPLEphem), and translate those into the Astropy coordinates framework. I plan to implement these algorithms and also collaborate with the mentors and Astropy community to develop an API to access this machinery. Also, with a good head start, extend it to other solar system objects (asteroids, etc.) and use the ephemeris parts to implement high-accuracy barycentric correction.

### Detailed Description

- To start with, I would try to replicate the ``get_sun`` function to add the ``get_planet``. The ``erfa.plan94`` provides us with the heliocentric positions and velocities of the planets. Using this data along with earth's position and velocity obtained from ``erfa.epv00``, we can find the position of planets including the relativistic effects of apparent directions due to the relative velocity and finally return a ``SkyCoord``. The ``erfa.plan94`` also provides us with the position of the Earth-Moon Barycentre which can be further exploited to add the ``get_moon`` function. I will add tests and make sure that this works fine for an array of times.

- For higher precision, we would have to resort to the computaions already compiled by the JPL Solar System dynamics group. Since this part need the user to have data files, I plan to create a separate module (with the permission of the community) to let the user choose on the basis of his needs. The one with more precision will need to load big data files which might take a bit more time than the current ``erfa`` routines.

- There already exists a JPLEphem framework to use this data efficiently. I would like to start with replicating the same API for the Astropy framework just to get an idea of its working. Later, we can come up with a more suitable API and I will make the tweaks accordingly.

- The JPL Solar System dynamics group has also generated similar files for:
    - [Asteroids](http://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/asteroids/)
    - [Comets](http://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/comets/)
    - [Satellites of other planets](http://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/satellites/)
    - [Artificial Satellites of Earth](http://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/stations/)

- All these objects can be easily inculcated in the module once we have a generalized, robust and well working model of the implementation of JPLEphem in the Astropy framework.

- The other accuracy I would like to incorporate in the calculation is the Barycentric Correction. Recently, it has been implemented for the position of earth and our velocity in the barycentric framework. I plan to improve the accuracy in the following ways: 
    - We use the more precise location and speed of earth using the JPLEphem.
    - We also add the effect due to position of the observatory and its rotation about the earth axis to get better results.
    - We have many libraries (some even in Python) like PINT or the pulsar timing packages tempo to compare our performance.
    
    
### Delivarables

1. ``get_moon`` and ``get_planets`` using the current ``erfa`` functions.
2. ``get_object_precise`` module to implement the JPLEphem's algorithm of extracting the datafiles in the Astropy framework primarily for our moon and other planets.
3. Extend the ``get_object_precise`` function to all the other Solar System objects, namely asteroids, comets, satellites of other planets and our own artificial satellites.
4. Improve upon the recently implemented barycentric corrections to include the better calculations of earth's parameters along with the effects of obervatory's topometric corrections.
5. Develop extensive and exhaustive tutorials and documentation for all the added modules.

### Detailed Timeline

This is a conservative sketch of how the project will proceed. I plan on keeping in touch with the mentor throughout the week and on getting code reviewed on a timely basis. This feedback has been incorporated in the schedule below. 

<center>
<table>
    <tr>
        <td></td>
        <td>Time Period</td>
        <td>Task</td>
    </tr>
    <tr>
        <td>0</td>
        <td>Pre-GSoC</td>
        <td>Polish the pull request to include some tests for the ``get_moon`` function. Document the functions properly along with the change log.</td>
    </tr>
    <tr>
        <td>1</td>
        <td>Community Bonding Period</td>
        <td>Get to know my mentors and people I'll be working with well, and set up a working timetable. Also, make firm the theoretical ideas which are to be implemented in the project. Get used to the Astropy code structure.</td>
    </tr>
    <tr>
        <td>2</td>
        <td>May 23 - May 27</td>
        <td>Implement the ``get_planet`` function along with writing the tests and proper documentation.</td>
    </tr>
    <tr>
        <td>3</td>
        <td>May 30 - Jun 3</td>
        <td>Understand and replicate the JPLEphem API in the Astropy framework.</td>
    </tr>
    <tr>
        <td>4</td>
        <td>Jun 6 - Jun 10</td>
        <td>Create the separate module which calculates the </td>
    </tr>
    <tr>
        <td>5</td>
        <td>Jun 13 - Jun 17</td>
        <td>Testing the working of the more precise JPL Ephem Calculations.</td>
    </tr>
    <tr>
        <td>6</td>
        <td>Jun 20</td>
        <td>Midterm evaluation starts. Have an exhaustive chat with mentors regarding the evaluation and parts of code that I might need to improve upon</td>
    </tr>
    <tr>
        <td>7</td>
        <td>Jun 20 - Jun 24</td>
        <td>Buffer time, submit midterm mentor evaluation once satisfactory progress is made</td>
    </tr>
    <tr>
        <td>8</td>
        <td>Jun 27</td>
        <td>Midterm evaluation deadline</td>
    </tr>
    <tr>
        <td>9</td>
        <td>Jun 27 - Jul 1</td>
        <td>Extend the JPL Ephem to calculate the position of more Solar System Objects like Moons of Other Planets and Asteroids.</td>
    </tr>
    <tr>
        <td>10</td>
        <td>Jul 4 - Jul 8</td>
        <td>Extend the JPL Ephem to calculate the position of the satellites of Earth.</td>
    </tr>
    <tr>
        <td>11</td>
        <td>Jul 11 - Jul 15</td>
        <td>Extensively test the implementation of JPL Ephem computations for all the applicable objects.</td>
    </tr>
    <tr>
        <td>12</td>
        <td>Jul 18 - Jul 22</td>
        <td>Implement the barycentric corrections.</td>
    </tr>
    <tr>
        <td>13</td>
        <td>Jul 25 - Jul 29</td>
        <td>Get acquainted to pulsar timing packages tempo and PINT to use it as a reference for the barycentric corrections.</td>
    </tr>
    <tr>
        <td>14</td>
        <td>Aug 1 - Aug 5</td>
        <td>Check the working of barycentric corrections as compared to the results from pulsar timing packages and PINT.</td>
    </tr>
    <tr>
        <td>15</td>
        <td>Aug 8 - Aug 12</td>
        <td>Put in more tests to check the working of the API as a whole.</td>
    </tr>
    <tr>
        <td>16</td>
        <td>Aug 15 - Aug 19</td>
        <td>_Final week_. Have an exhaustive chat with mentors to obtain a feedback regarding any changes needed. Tidy up the code, improve documentation and submit code sample. Write and submit the final mentor evaluation. Write a to-do list for future GSoCs.</td>
    </tr>
</table>
</center>

Note: The documentation for each week's code shall be done while writing the code. In any case, any code shall not stay undocumented for more than 2 weeks.

***

## References
- The JPLEphem documentation @ https://pypi.python.org/pypi/jplephem
- The datafiles generated by the JPL Solar System Dynamics @ http://naif.jpl.nasa.gov/pub/naif/generic_kernels/spk/
- Functionalities of ERFA @ https://github.com/liberfa/erfa