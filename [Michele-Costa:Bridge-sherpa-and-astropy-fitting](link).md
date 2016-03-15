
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

##### Project Proposal Information

Proposal Title:

    Astropy: Bridge sherpa and astropy fitting

Proposal Abstract:

     Both astropy and Sherpa (https://github.com/sherpa/sherpa/) provide modelling and fitting capabilities; however, Sherpa’s features are way more advanced providing far more build-in models, a larger choice of optimizers and a real variety of fit statistics. Whereas Astropy's functional state-based interface is much more user friendly. Astropy is also more widely used. The main goal is the bring Sherpa’s optimizers and fit statistic functions to astropy; the stretch goal is to develop a bridge between both packages such that a user can use a astropy models completely interchangably with Sherpa models and fitters. This will give astropy users access to fitting capabilites that required many years of developer time and that are unfeasable redevelop from scratch.

Proposal Detailed Description/Timeline:

    22 Apr - 22 May:
        Community Bonding Period. Familliarise myself with Sherpa's and astropy(Fitting)'s structures. Get to know mentor(s).
    23 May - 29 May:
        Sherpa Models to astropy models: Start making an interface so Sherpa models look like astropy models
    30 May - 5 June:
        Sherpa Models to astropy models: Continued
    6 June - 12 June:
        Write Astropy model params to sherpa fitting functions
    13 June - 19 June:
    20 June - 26 June:
        Mid term evaluation
    27 June - 3 July:
    4 July - 10 July:
    11 July - 17 July:
        Astropy to Sherpa Fitter: Write class to astropy parameters to pass sherpa optimizers the correct parameters
    18 July - 24 July:
        Sherpa Fitter: Write checks to make sure that all required inputs are present
    25 July - 31 July:
        Testing and Clean up
    1 August - 7 August:
        Documentation & Tutorial
    8 August - 14 August:
        Documentation & Tutorial
    15 August - 23 August: Final week

Link to new optimizer PR:
    [pull request](https://github.com/astropy/astropy/pull/4696)
