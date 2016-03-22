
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

    Both astropy and Sherpa (https://github.com/sherpa/sherpa/) provide modelling and fitting capabilities; however, Sherpa’s features are way more advanced providing far more build-in models, a larger choice of optimizers and a real variety of fit statistics. Whereas Astropy's functional state-based interface is much more user friendly. Astropy is also more widely used. The main goal is the bring Sherpa’s optimizers and fit statistic functions to astropy. A more hopefull goal is to develop a bridge between both packages such that a user can use a astropy models completely interchangably with Sherpa models and fitters. This will give astropy users access to fitting capabilites that required many years of developer time and that are unfeasable redevelop from scratch.

Deliverables:

    Main:
        Sherpa optimization routines embeded within astropy fitters and have them use astropy models.
        The ability to select and use of all sherpa's fit statistic functions while fitting.
   
    Extended:
        Have sherpa models imported through astropy act like astropy models.

Proposal Detailed Description/Timeline:

    22 Apr - 22 May:
        Community Bonding Period. Familliarise myself with Sherpa's and astropy(Fitting)'s structures. Get to know mentor(s).
    23 May - 29 May:
        Fitter: Write classes which can act as an interface passing astropy model parameters to Sherpa optimizers the correctly (methord: levmar)
    30 May - 5 June:
        Fitter: Continued (method: simplex and neldermead)
    6 June - 12 June:
        Fitter: Continued (method: moncar and contingency)
    13 June - 19 June:
        Fit statistic: Allow selection of fit statistic in fitter classes. 
    20 June - 26 June:
        Mid term evaluation 
    27 June - 3 July:
        Fit statistic: contingency
    4 July - 10 July:
        Fittter & Statistic: Testing
    11 July - 17 July:
        Sherpa Models to astropy models: Start making an interface so Sherpa models look like astropy models (user-side)
    18 July - 24 July:
        Sherpa Composite models: Allow mathmatical operations to produce composite models.
    25 July - 31 July:
        Sherpa Composite models: contingency
    1 August - 7 August:
        Final Testing and Clean up
    8 August - 14 August:
        Documentation & Tutorial
    15 August - 23 August: Final week

    
Link to new optimizer PR:
    [pull request](https://github.com/astropy/astropy/pull/4702)
