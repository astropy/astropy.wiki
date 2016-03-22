### Organization: OpenAstronomy  
### Sub-org: Astropy
### Student Information
Name: Aniket Kulkarni  
Time zone: UTC +5:30  
GitHub: [aniketk21](https://github.com/aniketk21)  
### University Information  
University: College of Engineering, Pune  
Major: Computer Engineering  
Current Year and Expected Graduation date: Second Year, 2018  
Degree: B. Tech.  

### Bio:  
My name is Aniket Kulkarni and I’m a Second Year UG student at College of Engineering, Pune (COEP), India. My major is Computer Engineering.
I am very familiar with C and Python. I also have basic knowledge of Java. I have 6 months of experience with git/GitHub. I’m using Ubuntu for programming/college projects for nearly 2 years now. I’ve also completed 2 MOOCs on Python(see [1] and [2]). I’ve taken classes in Data Structures and Algorithms (DSA), Object Oriented Programming (OOP), Physics and Mathematics in college. I have basic familiarity with the Tkinter module for GUI.
I’m currently working on a Tic-Tac-Toe game in Python for a college project. This uses the PyGTK and GTK APIs. The minimax algorithm will be implemented in this project.

I’m familiar with basic Astronomy. I’ve attended talks on topics related to Astronomy organized by the Science Club and the Astronomy Club in my college.
My name is Aniket Kulkarni and I’m a Second Year UG student at College of Engineering, Pune (COEP), India. My major is Computer Engineering.
I am very familiar with C and Python. I also have basic knowledge of Java. I have 6 months of experience with git/GitHub. I’m using Ubuntu for programming/college projects for nearly 2 years now. I’ve also completed 2 MOOCs on Python(see [1] and [2]). I’ve taken classes in Data Structures and Algorithms (DSA), Object Oriented Programming (OOP), Physics and Mathematics in college. I have basic familiarity with the Tkinter module for GUI.
I’m currently working on a Tic-Tac-Toe game in Python for a college project. This uses the PyGTK and GTK APIs. The minimax algorithm will be implemented in this project.

I’m familiar with basic Astronomy. I’ve attended talks on topics related to Astronomy organized by the Science Club and the Astronomy Club in my college.  My name is Aniket Kulkarni and I’m a Second Year UG student at College of Engineering, Pune (COEP), India. My major is Computer Engineering.
I am very familiar with C and Python. I also have basic knowledge of Java. I have 6 months of experience with git/GitHub. I’m using Ubuntu for programming/college projects for nearly 2 years now. I’ve also completed 2 MOOCs on Python(see [1] and [2]). I’ve taken classes in Data Structures and Algorithms (DSA), Object Oriented Programming (OOP), Physics and Mathematics in college. I have basic familiarity with the Tkinter module for GUI.
I’m currently working on a Tic-Tac-Toe game in Python for a college project. This uses the PyGTK and GTK APIs. The minimax algorithm will be implemented in this project.

I’m familiar with basic Astronomy. I’ve attended talks on topics related to Astronomy organized by the Science Club and the Astronomy Club in my college.  

[1]: [MITx 6.00.1x on edX](https://www.edx.org/course/introduction-computer-science-mitx-6-00-1x-6)
[2]: [UMich Programming for Everybody on Coursera](https://www.coursera.org/learn/python)

### Project Proposal Information  

##### Proposal Title: Astropy: Implement Scheduling Capabilities for Astroplan  

##### Proposal Abstract:  
This project aims at providing basic scheduling capabilities for astronomical observations. It targets individuals as well as small-collaborations. We'd like to make the API feature-complete and to implement scheduling algorithm(s) for providing a rough schedule for an observing run. We'd also like to create a GUI for Astroplan where user can input parameters like _Location_, _Coordinates_, _Target_, _Time of Observation_, etc. and a rough schedule will be shown. An option to show graphs(Airmass vs. Time, Parallactic Angle vs. Time, and Sky Charts) will also be available.  

##### Proposal Detailed Description/Timeline:  

#####Description:
Many features like  
 * Calculating rise/set/meridian transit times, alt/az positions for targets at observatories anywhere on Earth   
 * Built-in plotting functions for standard observation planning plots (airmass, parallactic angle, sky maps)  
 * Determining observability of sets of targets given an arbitrary set of constraints (i.e., altitude, airmass, moon separation/illumination  

have been implemented previously in GSoC 2015. This project aims to build on this base. Existing modules viz. `astropy.coordinates`: for representing a variety of celestial/spatial coordinates, as well as converting between common coordinate systems, `astropy.time`: for conversions to/from various time standards, and the Astroquery package for accessing online astronomical data would be used. An algorithm to generate a rough schedule for observation would be developed. This algorithm will take into consideration various parameters like Observer Position, Target Position, Time of Observation, Movement of Target in a time window, and the time at which airmass in the atmosphere and light pollution from the Moon is minimum.   
`moon_rise_time()` and `moon_set_time()` are major functions that have not been implemented yet. These would be implemented.  
Also, a GUI using PyQT would be developed for Astroplan. This would make the Astroplan package more appealing and easy to use for the user. 

#####Deliverables:
 * An algorithm to generate a rough schedule for observations.
 * Additions to the Astroplan API. 
 * GUI for Astroplan.
  

#####Timeline:  
 * **22 Apr - 22 May (Community Bonding Period):**  
   * Get to know Astropy, Astroplan and related modules/packages in detail by reading documentation and writing small programs. Learn PyQT. Design a overall concept-map for the project by discussing with the mentor(s). 

 * **23 May - 29 May (week 1):**  
   * Discuss about missing features/classes in the API with the mentor(s) (`moon_rise_time()` and `moon_set_time()`in particular). Read information on these features/classes. Start writing pseudo-code for classes/features and start implementing them.  

   * Prioritize goals for weeks 1-4.  

 * **30 May - 5 June (week 2):**  
   * Discuss and implement important classes/functions.  
   * Write unit tests, docs.  

 * **6 June - 12 June (week 3):**  
   * Finish writing features/classes.  
   * Write tests.
   * Update docs.  

 * **13 June - 19 June (week 4):**  
   * Decide the components of the scheduling algorithm and dependencies. Discuss with mentor(s), write pseudo-code for classes and data-structures, and draw flowcharts.  

 * **20 June - 26 June (week 5): (Mid term evaluation)**  
   * Discuss and implement classes and data-structures for the scheduler. Write unit tests, docs.  
    
 * **27 June - 3 July (week 6):**  
   * Develop modules which will interact with the scheduler viz. Time, Coordinates, Sky charts, Graphs. These will be obtained from the existing modules.  

 * **4 July - 10 July (week 7):**  
   * Start implementing the overall scheduler. Take inputs from mentor(s).  

 * **11 July - 17 July (week 8):**
   * [Implementing scheduler] [TODO] [Advice from mentor]  

 * **18 July - 24 July (week 9):**  
   * Finish learning PyQT. Discuss about overall design of the UI, UX, components of the interface.

 * **25 July - 31 July (week 10):**  
   * Start with GUI development.

 * **1 August - 7 August (week 11):**  
TODO----GUI dev------ [Advice from mentor] 

 * **8 August - 14 August (week 12):**
   * Buffer week. In case anything remains.  
  
 * **15 August - 23 August (week 13): (Final week)**  
   * Code clean-up. Improve docs. Write final tests.
   * Submit code sample.   
 
##### Link to a patch/code sample, preferably one you have submitted to your sub-org: 
* [#4687](https://github.com/astropy/astropy/pull/4687): Add theta parameter to GaussianKernel2D [OPEN]
* [#4697](https://github.com/astropy/astropy/pull/4697): Make modeling render function convert to float [OPEN]
* [#4710](https://github.com/astropy/astropy/pull/4710): Update Cython version to >=0.19 in installation docs [OPEN] 

##### Links to additional information:  
* A project written in C to visualize Sorting Techniques/Algorithms can be found [here](https://github.com/aniketk21/Sorting-Algorithms).  
* Word games(Hangman and Anagram) written in Python can be found [here](https://github.com/aniketk21/word-games).
* Open Source Contribution: [#27](https://github.com/kivy-garden/garden.recycleview/pull/27) Fixed a typo in documentation of garden.recycleview in Kivy-garden.
  

### Other Schedule Information:  
I have my University Final Exams from 29 April - 12 May. After that I will be having viva-voce exams within 2-4 days.  
I commit to work for 40 hours a week (Mon-Sat). I am also willing to work on Sundays if my mentor(s) and I feel that I am falling behind with my project work.  
I may take a vacation of 4-5 days during the GSoC period. However, I will continue to work on the project during that period, although for lesser amount of time.

TODO: How to contact mentor during GSoC period? Communication channel, etc.  