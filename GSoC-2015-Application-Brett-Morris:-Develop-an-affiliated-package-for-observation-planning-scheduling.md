Application [template](https://wiki.python.org/moin/SummerOfCode/ApplicationTemplate2015)

### Sub-organization information

Sub-organization with whom you hope to work: Python  Software Foundation - Astropy

### Student Information

Name: Brett Morris

Email: bmmorris@uw.edu

Telephone: 631 860 5116

Time zone: Pacific

Source control username(s): GitHub - [bmorris3](https://github.com/bmorris3)

Twitter: [@brettmor](https://twitter.com/brettmor)

Home Page(s): http://brettmorr.is/

Blog(s): http://bmmorris.blogspot.com/

GSoC Blog RSS feed: http://bmmorris.blogspot.com/feeds/posts/default?alt=rss


### University Information

University: University of Washington (Seattle)

Major: Astronomy and Astrobiology

Current Year and Expected Graduation date: Second year, 2018

Degree (e.g. BSc, PhD): PhD

### Bio

My name is Brett Morris, I'm a second year graduate student at the University of Washington, working on a PhD in Astronomy and Astrobiology. My graduate research focuses on characterization of exoplanets primarily with ground-based, near-infrared transmission spectroscopy. I have six years experience coding in Python for astronomical research, and two years experience with git/GitHub.

As an undergraduate, I created and led a team that built an open source photometry package in Python for amateur astronomers called OSCAAR. You can view the project at [0]. This project grew out of photometry tools that I developed for detection of exoplanets at the University of Maryland's small observatory. Once I demonstrated that my photometry package was robust against the challenges associated with data from small observatories, there were several other undergrads interested in using the package for their own work. I taught myself how to use git and formed a team of undergraduates to assist me in developing and maintaining an open source package that we could all use. 

I used GitHub to collaborate with my fellow contributors as we became dispersed throughout the country. My proudest moment working on the project involves my most frequent contributor, Dharmatej Mikkilineni. Dharmatej worked for a summer on OSCAAR's GUI, and used his experience working on OSCAAR as his primary work experience when he applied for a contract job at Google. He got a contract job there, and then later a full-time position. I feel honored to have created a platform and community that others have to gain experience and flex some programming muscle. The package has been adopted by several amateur astronomers for backyard detections of exoplanets, and was featured in a NASA press release [2].

I'm currently advising two sophomore undergraduates at the University of Washington on a research project for credit. We are using observations to put constraints on the frequency of transiting planets orbiting white dwarfs. We're maintaining an open source repository for this project, primarily because I think knowledge of Python and git are the two most useful deliverables I can give undergraduates interested in STEM careers. Our repository is accessible at [0.5].

I have a strong preference to work on is the task: Develop an affiliated package for observation planning / scheduling. As an observer, I have written several Python toolkits for planning observations with PyEphem, an established Python package for computing ephemerides. One of them, for example, is currently used by the ASTR497 undergraduate observational astronomy course at UW to predict exoplanet transits visible from our small observatory (see transitephem on GitHub [4]). I've also written more rigorous versions that have enabled me to plan and execute my own observations at Keck Observatory and the Apache Point Observatory, which take into consideration which stars are visible given a telescope's pointing limits, which stars are at safe separations from the Moon, etc. I've been meaning to migrate this code from PyEphem to astropy for some time, and this project would be the perfect way to do so, while making the tools I develop available to everyone with thorough documentation (internally, and on the blog).

I've contributed basic pull requests to astropy at [5, 6].

Links:

[0] OSCAAR on GitHub: http://oscaar.github.io/OSCAAR/

[0.5] SPAMS on GitHub: https://github.com/bmorris3/SPAMS

[1] NASA Press Release on OSCAAR: http://www.nasa.gov/content/goddard/nasa-funded-program-helps-amateur-astronomers-detect-alien-worlds/

[2] OSCAAR reference #1: http://adsabs.harvard.edu/abs/2013AAS...22221717M

[3] OSCAAR reference #2: http://adsabs.harvard.edu/abs/2014AAS...22334709M

[4] transitephem: https://github.com/bmorris3/transitephem

[5] PR #1: https://github.com/astropy/astropy/issues/3114

[6] PR #2: https://github.com/astropy/astropy/issues/3604

### Project Proposal Information

Proposal Title: "Astropy: Observing planning/scheduling tools"

##### Abstract
We propose a new astropy-affiliated package for planning and scheduling astronomical observations. This package will allow observers to enter a table of astronomical targets and a range of observing dates in order to retrieve (1) the sky-coordinates for their targets, (2) rise/set times, moon/sun separation angles, airmass ephemerides, and other essential positional criteria necessary for determining the observability of a target, and (3) a roughly optimized observing schedule for the list of targets. The planning computations will optionally allow for flexible user input of the limitations imposed by their observatory, such as: telescope pointing limits, buffer time needed to acquire targets (for slewing/guider acquisition). This project will take advantage of the already-developed infrastructure for these calculations un the coordinates, time, and table modules of astropy, and the Astroquery package - an astropy-affiliated package. 


##### Proposal Detailed Description

You are an astronomer, and you've just written up the science justification for a proposal for time at Big Telescope Observatory. You've read the relevant literature, you've designed an astronomical experiment that can be tested with new observations, and you know which targets you need to observe. Great! Now you need to check the availability of various celestial targets given many constraints: your observatory's geographic location, the time of year in the proposal semester, magnitude limits, minimum separation from the Moon, maximum airmass, finite observing schedule blocks (first half or second half of the night?), etc. What's the most efficient way to manage these computations? And once you've calculated which targets are accessible, how do you plan an efficient observing schedule to observe as many targets as possible, at the best times?

We propose a solution to this common logistical challenge faced by observational astronomers. By combining many powerful tools already contained in the well-established package astropy, we will create a complimentary astropy-affiliated package designed specifically to aid astronomers in planning and scheduling observations of celestial targets at any observatory. 

This project will take advantage of my experience as an observational astronomer who has built several such observation planning modules using an alternative package to astropy (PyEphem). As a result of the limited scope of the alternative module, the previous observation planning packages that I developed required me to invent many layers of functionality, including: an interface for querying web databases to retrieve coordinates of targets, careful handling of time conventions, and juggling many different table output options for collaborators who prefer to view the candidate target tables in FITS, ascii, CSV, and other formats.

Astropy already has solutions to each of these smaller problems, so our proposed project will link together the very general components of astropy to produce a versatile and powerful toolkit specifically for planning and scheduling observations at ground-based observatories. The (astropy-affiliated) Astroquery package can resolve target names and retrieve their celestial positions. The astropy.coordinates module allows for clean and simple computations on the positions of targets in the sky. The astropy.time module facilitates highly precise timing and quick conversions to/from a variety of time standards. Finally, the astropy.table module to enables us to exchange flexible inputs/outputs to/from our code - to satisfy any collaborators preferred file-type. 

Astropy does not yet have simple functions for calculating ephemerides for solar system objects, like the Moon, which will be important for creating a useful planner. I am interested in collaborating with others to help promote that much-needed code base, but for the purposes of this GSoC project we will use PyEphem or python-skyfield to do these basic computations. We will be cautious to keep the portions of code that access these packages modular and replaceable for the day when astropy supports these computations.

Deliverables: 

To construct the new package, we will:

* Construct an Astroquery interface layer that obtains sky coordinates (and magnitudes when available) for targets of interest. This layer can be run optionally, if the user does not already have positions for the targets.
* Interface with astropy.table to enter inputs for the planner/scheduler (and later outputs) into an easily accessible, consistent data structure. 
* Use astropy.coordinates and astropy.time to determine where targets will be in the sky at times of interest, and apply cuts in altitude, airmass, magnitude, etc. 
* Implement a complementary telescope/observatory module that allows users to specify limitations imposed on the observations by their hardware, apply cuts to targets based on these limits.
* Implement a scoring/penalty system for ranking targets to create a roughly optimized observing schedule -- a true optimization scheme might be outside of the scope of this project, but suggesting a rough schedule should be feasible. 
* Develop demonstrations and tutorials for using the new tools in the form of iPython notebooks, published on the blog, and the astropy tutorials page.


##### Timeline

* Week 1-2 (May 25): Engage mentors/collaborators for must-have features not already mentioned by my proposal, prioritize goals for the first half of the project. Implement basic classes, get to know the details of astropy.

* Week 3-4 (June 8): Develop proof-of-concept code that can take a list of potential targets as input and generates ephemerides for each target on specific nights including altitude, airmass, lunar separation, etc. Query mentors/collaborators for feedback.

* Week 5-6 (June 22): Develop observatory module that allows users to input observatory/telescope constraints to aid the scheduler, developed next. Develop observability charts and other visualization tools with matplotlib (and maybe automated finder chart queries?). Complete mid-term evaluations.

* Week 7-8 (July 6): Implement the scheduler – design a penalty system for determining which observations should be made at a given time in order to produce the most efficient observing schedule. This module will take a range of times and a list of observational priorities as inputs, and return an optimized observing schedule. Also implement options for prioritizing timed events, like occultations and eclipses that must be observed at particular times.

* Week 9-10 (July 20): Share the preliminary scheduler with mentors/collaborators to solicit for feature requests from observers with a wide range of scheduling needs (from brown dwarf spectroscopy at Keck Observatory to exoplanet photometry with balloon-born observatories). Create example observatory input files with default observing constraints at some major observatories.

* Week 11-12 (August 3): At this point, given sufficient time or collaborative input from the community, we can choose to implement some basic solar system ephemeris features - like moon rise/transit/set times - which would interface with JPL's HORIZONS ephemerides. 

* Week 13-14 (August 17): "Pencils down" - time to write tests, and documentation, polish code.

* Week 15-16 (August 27): Submit final evaluation, promote code on the blog and Twitter.




*** 

Note: Python requires all students to submit a patch. This does not need to be accepted and merged into your project, but it does need to be online and available for potential mentors to inspect. It should be a patch for the sub-org with whom you will be working if accepted for GSoC, unless your mentors specifically indicate to you that another code sample would be acceptable. Contact your mentors if you are unsure what would be an appropriate patch to submit.
Links to additional information
(e.g. other projects, resources, code you've written, relevant information. You may wish to include a link to your resume here to help mentors evaluate your experience level.)


Other Schedule Information

Please indicate any vacations or other time off that you may be taking or expecting to take over the course of the summer. Any time that you would not be expecting to work should be noted here, along with a reason. (e.g. "June 12-15th, travel for my sister's wedding" "May 30, midterm exam") Google expects you to work 40h/week for the entire GSoC period, so consider how you will make up any lost time (you may have to start coding during community bonding, for example).
Note: We don't penalize students for needing adjustments to schedule if they're up-front about them and have a plan to mitigate any issues. However, we *have* failed students for lying about their availability and subsequently falling behind in their work. Be honest!
Please indicate any other commitments you have that you think we should know about. (e.g. part time-jobs, large volunteer projects, summer courses)
Have you applied with any other organizations? If so, do you have a preferred project/org? (This will help us in the event that more than one organization decides they wish to accept your proposal.)


Sub-organization specific information

If your sub-org requests any additional information, please don't forget to include it here!


Notes for submitting a proposal

The information requested above is generally required for us to be able to contact you and evaluate your proposal. Please feel free to add information to this template and to format it in whatever way you think will be most effective in conveying your intentions. You may wish to check with your sub-organization to see if they have any additional requirements.

We strongly recommend that you join the respective IRC channels for the sub-organizations you are applying to, and any relevant development mailing lists to the projects you are interested in working on to learn more about the community. You may wish to get your prospective mentors to read your proposals in advance so they can help you refine them.

Students should be contacting the mentors and the sub-organizations about projects and proposals. It is ultimately the mentors for each project who select students, so they are your most valuable resource for what constitutes a great proposal.

Mentors are often available on IRC, as well as the respective sub-organizations mailing lists. The mailing list for each sub-org is listed here: SummerOfCode/2015. As a reciprocal courtesy students are expected to also be regularly available on IRC and/or available via e-mail and reasonably responsive to questions and requests for improvements. Students are encouraged to help other students with proposals and help answer questions in IRC or the mailing lists.

If for any reason you have not been able to find a mentor who can help you with your proposal, or you have a question that you think will be relevant to more than just your sub-organization, you can direct your questions to the soc2015-general@python.org mailing list. You should sign up here before you post: http://mail.python.org/mailman/listinfo/soc2015-general/ If you absolutely need to get in touch with the Python org admins, you can do so using the mail alias soc2015-general-owner@python.org