# Proposal Abstract

Planning telescope observations using Python presently requires non-trivial amounts of coding in order to calculate rise/set times, airmass, parallactic angle and moon separation.  We'd like to build a flexible tool set or API by by defining classes, methods and I/O, as well as documentation. This would allow the user to produce tables, plots and scheduler input with just a few lines of code. Additional products may include a simple scheduler and GUI interface.

# Proposal Details

In order to plan and schedule telescope observations, one needs to have various pieces of information, including rise/set times for the Sun and moon, airmass/parallectic angle vs. time data, moon and target object separation, etc.  Astronomers need this information both on a short-term (nightly) and long-term (month/year) basis in order to pick out the best dates and times for individual observers and for scheduling use of shared telescopes. 

Currently, designing and implementing a Python-based workflow for planning observation runs is limited by:

- The time/programming experience it takes to code.

- The lack of inclusion of all necessary tools/functions in one package (namely Astropy).

- The diversity of needs among observatories and astronomers, including scientific goals and existing software/hardware systems.

Consequently, there is need in the community for a set of tools that allows individual observation projects to quickly pick out the information they need  and write short scripts that produce this data, whether it be tables, plots, or scheduler input. 

We propose to build this tool set as an Astropy-affiliated package.  It would be organized around an API defining the various classes, methods, object attributes, input and output formats, etc.

For instance, if an astronomer needs to know whether the moon will be too close to a relatively faint target object on a given night, she would compute their separation in the sky.  This could be accomplished via the API by creating two instances of objects of class "body", one each for the moon and the target.  Each "body" object would have attributes related to location, velocity, etc. given an input date/time and selection of a coordinate system.  The astronomer could then easily pull location information from each object, and produce tables giving the spatial or angular separation over the night in question.  These tables could then be fed to plotting scripts, queue schedulers or GUIs.

The end products of this project would include this API, complete with documentation and worked examples.  Additional products may include a set of methods used to produce commonly used plots (i.e., airmass or parallectic angle vs. time with marked start/end times for observing slots), a simple queue scheduler, and a simple GUI.

Milestones

    April 27 - May 25
        Identify existing tables/plots for airmass, parallectic angle, etc., for use in testing code.
        Set up repository framework on GitHub and announce call for testers.
    May 25 - June 1
        Determine all necessary calculations/parameters and identify which ones are already in Astropy, affiliated packages, or non-affiliated packages.
        Get familiarized with object-oriented conventions in Python/Astropy.
        Plan out API framework (possible classes: body, site, table, plot)
    June 1 - June 8
        Put together method or working example that duplicates functionality of get_sun() for the moon.
    June 8 - June 15
        Design site and body classes.
        Write methods connecting site and body objects.
    June 15 - June 22
        Test site and body classes.
        Incorporate fixes and tester feedback.
        Update docs and modify repo framework.
    June 22 - June 29
        Start design of table and plot classes.
        Work on midterm evaluation for Python.
    June 29 - July 1
        Finish Python midterm evaluation & submit by July 1.
        Work on midterm evaluation for Google.
    July 1 - July 3
        Finish Google midterm evaluation & submit by July 3.
    July 4 - July 12
        4th of July Holiday break & travel.
    July 13 - July 20
        Finish design of table and plot classes.
        Write methods connecting body and site to table and plot classes.
    July 20 - July 27
        Test table and plot classes.
        Incorporate fixes and tester feedback.
        Update docs and modify repo framework.
    July 27 - Aug 3
        Test workflow of body/site to table/plot classes.
        Incorporate fixes.
        Update docs.
    Aug 3 - Aug 10
        Design simple scheduler and/or simple GUI interface with classes.
    Aug 10 - Aug 17
        Test workflow of body/site to table/plot to scheduler or GUI.
        Incorporate fixes.
        Update docs and modify repo framework.
    Aug 17 - Aug 24.
        Continue testing and incorporating fixes.
        Clean up docs and repo.
        Work on Python midterm evaluation.
    Aug 24 - Aug 26
        Finish Python midterm evaluation & submit by Aug 26.
        Work on Google midterm evaluation.
    Aug 26 - Aug 28
        Finish Google midterm evaluation & submit by Aug 28.
