##### Student Information:

Name: Michele Costa

Time zone: GMT

GitHub: nocturnalastro

Email: m.t.costa@keele.ac.uk

##### University Information

University:
    Astrophysics Group, Keele university

Major: Astrophysics

Current Year and Expected Graduation date: 4th Year, January 2017

Degree: PhD

###Programming Experience

I have been using python for approximately 3 years (astropy, numpy, scipy, etc...) to do many of the tasks which I have to perform during my research project. A particular time that python has been most useful was when the system admin was having an issue with installing a software package. This is used to run multiple instances of some software in parallel to speed up the generation of models. So I rewrote it using basic python packages allowing it to be run on most computers. I also wrote a data reduction pipeline for my group which wraps a pre-existing software but automates many of the required steps and adds a GUI in some situations in which point and click is more useful. This would be my first contribution to large open source project and git is still vary new to me.

##### Project Proposal Information

Proposal Title:

Astropy: Bridge sherpa and astropy fitting

Proposal Abstract:

Both astropy and Sherpa (https://github.com/sherpa/sherpa/) provide modeling and fitting capabilities; however, Sherpa’s features are way more advanced providing far more build-in models, a larger choice of optimizers and a real variety of fit statistics. Whereas Astropy's functional state-based interface is much more user friendly. Astropy is also more widely used. The main goal is the bring Sherpa’s optimizers and fit statistic functions to astropy. A more hopeful goal is to develop a bridge between both packages such that a user can use a astropy models completely interchangeably with Sherpa models and fitters. This will give astropy users access to fitting capabilities that required many years of developer time and that are unfeasible redevelop from scratch.

Goals:
* Sherpa optimization routines embedded within astropy fitters and have them use astropy models.
* The ability to use of all sherpa's fit statistic functions while fitting.
* Have sherpa models imported through astropy act like astropy models.

Proposal Detailed Description:

`astropy.modeling` currently has a set of fitters these are classes which are comprised of an optimizer and a statistic functions. Currently only the least-squares statistic is available and the optimizers are limited. Sherpa on the other hand has larger choice of optimizers and a fit statistics. Sherpa has a `Fit` class which can be used as a template of how to pass parameters to sherpa's optimizers however it will need to be modified to allow astropy type models. The statistics all have the same construction so should fit into a modified fitter class with relative ease. We will then use the models which occur in both sherpa and astropy to check the new code is working correctly.

Sherpa has many more models than currently within astropy however there usage is very different as is there structure. A common usage of both models is that mathematical operations can be used to create compound models which act as a single model. If they are to work together some form of wrapper is required to allow sherpa models to act like astropy models.

Timeline:

    22 Apr - 22 May:
        Community Bonding Period. Familiarize myself with Sherpa's and astropy(Fitting)'s structures. Get to know mentors.
    23 May - 29 May:
        Fitter: Write classes which can act as an interface passing astropy model parameters to sherpa optimizers the correctly (method: "levmar")
    30 May - 5 June:
        Fitter: Continued (method: "simplex" and "neldermead")
    6 June - 12 June:
        Fitter: Continued (method: "moncar" and "gridsearch")
    13 June - 19 June:
        Fit statistic: Allow selection of fit statistic in fitter classes.
    20 June - 26 June:
        Mid term evaluation
    27 June - 3 July:
        Fit statistic: Continued
    4 July - 10 July:
        Fitter & Statistic: Testing, Documentation & Tutorial
    11 July - 17 July:
        Sherpa Models to astropy models: Start making an interface so Sherpa models work like astropy models
    18 July - 24 July:
        Sherpa Composite models: Allow mathematical operations to produce compound models.
    25 July - 31 July:
        Sherpa Composite models: Make compound models with a mix of sherpa and astropy models behave as expected such as allowing inter model constraints.
    1 August - 7 August:
        Final Testing and Clean up
    8 August - 14 August:
        Models: Documentation & Tutorial
    15 August - 23 August: Final week
        Documentation: Work flow documentation for new object orientated scheme.  

Link to new optimizer PR:
    [pull request](https://github.com/astropy/astropy/pull/4702)
