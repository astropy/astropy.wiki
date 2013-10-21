Spectral Data Processing and Analysis Roadmap
---------------------------------------------

Purpose
.......

To try to coordinate the communities needs in this area so we don't end up with redundancy or inconsistencies in tools. STScI has specific funding to try to replace tools that exist in IRAF to do spectral data processing and data analysis. STScI also has funding to address 3-dimensional spectral data sets. We want our efforts to satisfy the needs of the community in general in Optical/UV/IR data (X-Ray and radio as well possibly, if they don't lead us too far astray). There are a lot of tools to replace so it is important to have a plan that

* Identifies which functionality is the most important to accomplish earlier
* Understands the total needs so the basics developed for doing the initial work are general enough to encompass all the work.

There has been some previous work (e.g., specutils), but much as awaited the development of the WCS approach that was going to be used, the modeling and fitting framework, and the units and quantities work.

Collecting Input from the Community
...................................

At the recent Astropy Coordination meeting it was recognized that this is a good time to try to start significant coordination on this kind of work. As a first step we are trying to gather from the community what they believe the most important first steps are. At the meeting it was said by a few that the focus should be on analysis tools rather than data processing (e.g., calibration, extraction, etc.). Is this view also held by the wider community?

We would like to understand the important workflows in individual's or group's processing and get answers to questions like:

* What kind of spectral data do you process
* What form does that data initially take (if FITS files, how stored in FITS files? Table columns? Table cell arrays? Image arrays?)
* If your priority is for spectral analysis tools:

  * what dimensionality?
  * how stored?

* What are the steps that you need to do in your most important projects?
* What do you use now to achieve that?
* What different things would you do if the appropriate tool was available? E.g., what kinds of new capabilities would you seek in such tools.
* What works least well right now in your workflow?
* Are you willing to answer follow-up questions from developers?
* Are you willing to provide data for use in testing new software (with expected results)?

Please email Jonathan Eisenhammer (eisenham at stsci.edu) If there is sufficient response, we may set-up a voting mechanism on the tools and capabilities). As appropriate, discussion should take place on the astropy mailing list (or astropy-dev if it involves issues of design and architecture).

Regardless of the amount of feedback, we will still outline the roadmap and plans for development on these pages to keep the community informed and encourage continuing feedback. 