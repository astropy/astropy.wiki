# Motivation
Coding takes me to a parallel world where I can control and communicate with my devices. Its analogous to having a superpower with which I can help make the world more technologically advanced. This requires a lot of commitment and that thirst to increase my knowledge horizon beyond limits.Thus, I seize all opportunities that enhance my “superpowers”. I love taking up different challenges everyday, and enjoy knowing that I will be able to do something new if I learn something new. So, I would love to participate in this program, as I wish to strengthen my programming capabilities while also contributing something for the open source world.
Also, in my high school, I was part of an astronomy club called S.P.A.C.E. I attended astronomy all-night star gazing sessions and also went for various seminars on astronomy. I was also selected to visit Turkey with a team of astronomers to experience the total solar eclipse in 2006.
So, as an astronomy lover, big data enthusiast and a python developer, I would like to contribute to astropy for the coming summer.
Programming Background
Being a computer science major, I have coded day and night for a few years now. If someone asks me my written languages, I say English, Hindi, Java, Python. In my spare time, I solve algorithmic challenges on websites like codeforces, topcoder, euler etc (mainly in python)
I have been programming in python for the past 3 years. I have developed a sentiment analysis engine to extract sentiment from a given review in python. I developed a crawler, parser, and prediction engine for the same. I took an online course on computation investment in which I developed a market simulator in python. I also have worked on some data mining projects in python involving use of numpy arrays. 
My design and analysis skills might come in handy for this project. I have acquired them through a couple internship experiences, both in start-up environments, in which I took up complete responsibilities to develop and design a specific component. I have also developed an automated financial trading system platform for my final year project in university. I developed it from scratch, so it has exponentially improved my high level design skills.
Project Proposal Information
# Project Description
The project aims to develop readers and writers for various spectra formats. One of the most common ways to store spectra is in FITS files. A FITS file consists of one or more Header Data Units (HDUs). Each HDU comprises of a header unit and a data unit. The header unit describes what the data in the data unit means. There are various possible mappings which are described in FITS headers. These mappings define a relation between the absolute values given in the FITS data units to the real values. 
For instance, an array of data is defined as [0, 1, 2, 3….100]
The following type of transformation functions can be defined in the header files:
Linear mapping: Example f(y) = 2x + 1
	Then the transformed array would be [0, 3, 5, 7...201]
Log Linear mapping: Example f(y) = 10**x
	The transformed array would be [1, 10, 100, ….10**100]
Polynomial mapping*: Example f(y) = x**2 + x - 1
	The transformed array would be [-1, 1, 5, 11….10099]

In a FITS header, various keywords are reserved to define these constants in the functions. *The polynomial functions can be described using the Chebyshev format, or the Legendre format. 
In a spectra FITS file, the data units correspond to flux values at varying wavelengths. The mapping can describe
(a) a meaningful physical quantity from a given pixel value (a pixel value is a point in the data array)
(b) the wavelength (or frequency or energy) at a particular pixel value

To save space, there can be multiple arrays recorded in the same FITS file. In that case, for each row, there will be a mapping definition in the header unit. This is known as the multispec system.
# Project Timeline
Community Bonding Period April 21 — May 18
Read documentation, contribute to astropy, and get familiar with current code in specutils project
Week 1
May 19 — May 25
Read up on the exact format of spectral data in FITS files. Design an architecture on top of the current project to parse various types of mappings. Make sure that the architecture is extendable to support more formats in the future.
Week 2
May 26 — June 1
Write a FITS parser for linear mapping of spectral data. Design data structures to support easy access of the functions defined. Write documentation and prepare test cases for linear format. 
Week 3
June 2 — June 8
Study the log-linear mapping in detail. Implement the parser for log-linear header format. Make sure the values correspond to the expected values by adding test cases. If necessary, prepare custom FITS files for testing purposes. Again, write documentation as well.
Week 4
June 9 — June 15
Time for the complicated stuff. Understand the Chebyshev Polynomial Dispersion Function. Implement the parser for this format. Make sure that the calculation is efficient. If its taking time, figure out ways to improve efficiency. Similar to last few weeks, do the documentation and the testing side by side.
Week 5
June 16 — June 22
Use this week to tackle the Legendre Polynomial Dispersion Function. Again making sure the calculations are efficient. Testing and documentation done side by side.
Week 6
June 23 — June 29
Hopefully, by this time the individual readers will be properly implemented, tested and documented. This week will be devoted to combining the readers and implementing the multispec system parser. Documentation and testing.
Week 7
June 30 — July 6
It’s time to move on to the writers. Following the past format, design the architecture for the writes, making sure its extendable and maintainable. Start working on the writer for the linear format.
Week 8
July 7 — July 13
It’s time to speed things up. I will be mostly familiar with the formats. So complete the linear and log-linear format writers this week. Testing should be easier as the readers are already present. The reading, writing cycle should product the exact same file as the original (unless there are some exceptional cases where things need to be changed)
Week 9
July 14 — July 20
This week will be devoted to writing polynomial writers. Work on writing the Chebyshev and the Legendre formats. Documentation and testing to be done side by side as usual. If this takes a lot of time, then push some work to next week.
Week 10
July 21 — July 27
Complete what’s left from the previous week. Working on combining the writers of various formats. Begin testing the system as a whole (readers + writers) as the majority of the work is complete. Make sure the mentors are happy with the system.
Week 11
July 28 — August 3
It’s time for the extra features. Whether these will be implemented or not depends on a lot of factors. It might be the case that there are unexpected difficulties or extra effort needs to be made for some things. It could also be the case that the work finishes faster than expected. Then extra features can be started earlier. The new formats which can be added are Linear Spline Dispersion Function, Cubic Spline Dispersion Function, Pixel Array Dispersion Function and Sampled Array Dispersion Function.
Week 12
August 4 — August 10
Same as last week. Achieve whatever maximum is possible. Discuss with mentors if they would want some other features in these weeks. If there is any spare time, contribute to the astropy project, as I will be very proficient with FITS format by this time. 
Buffer Week
August 11 — August 18
Complete any remaining documentation, implement some final tweaks. 
# Other information
Link to a patch: https://github.com/astropy/astropy/pull/2196
# Holidays
Might go for vacation in the summer. Not sure of the exact dates yet, but if any time is lost, I will catch up by working on weekends/overtime.
