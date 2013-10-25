# Spectral Data Processing and Analysis Roadmap

## Purpose

To try to coordinate the communities needs in this area so we don't end up with redundancy or inconsistencies in tools. STScI has specific funding to try to replace tools that exist in IRAF to do spectral data processing and data analysis. STScI also has funding to address 3-dimensional spectral data sets. We want our efforts to satisfy the needs of the community in general in Optical/UV/IR data (X-Ray and radio as well possibly, if they don't lead us too far astray). There are a lot of tools to replace so it is important to have a plan that

* Identifies which functionality is the most important to accomplish earlier
* Understands the total needs so the basics developed for doing the initial work are general enough to encompass all the work.

There has been some previous work (e.g., specutils), but much as awaited the development of the WCS approach that was going to be used, the modeling and fitting framework, and the units and quantities work.

## Collecting Input from the Community

At the recent Astropy Coordination meeting it was recognized that this is a good time to try to start significant coordination on this kind of work. As a first step we are trying to gather from the community what they believe the most important first steps are. At the meeting it was said by a few that the focus should be on analysis tools rather than data processing (e.g., calibration, extraction, etc.). Is this view also held by the wider community?

To this end, a short survey has been developed that we are asking you, the spectral analysis community, to fill out. The survey can be found at:

>**Survey: [Spectral Data Processing and Analysis Roadmap](https://docs.google.com/forms/d/12oT0cAjh-B1yxOQ51zLQrD_cHCRNfrDw2PNS5nGmg7k/viewform)**

Please take the time to let us know what is desired. If you have any questions, issues with the survey, or otherwise simply wish to send email, then contact Jonathan Eisenhamer using the address [astropy.spectra at gmail.com](mailto:astropy.spectra@gmail.com) If there is sufficient response, we may set-up a voting mechanism on the tools and capabilities). As appropriate, discussion should take place on the astropy mailing list (or astropy-dev if it involves issues of design and architecture).

Regardless of the amount of feedback, we will still outline the roadmap and plans for development on these pages to keep the community informed and encourage continuing feedback. 