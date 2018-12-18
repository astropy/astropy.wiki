**(DRAFT ONLY: WORK IN PROGRESS)**

This is a summary of
[main meeting document](https://docs.google.com/document/d/1E5XvHvSQp3TvDtRjcU6W9SQRMA3YeRwgyJz13d-0OvY/edit?usp=sharing)
for [Astropy Coordination Meeting at NOAO in Tucson, AZ](https://github.com/astropy/astropy/wiki/TucsonMeeting2018), which ran from
December 3-7, 2018. The meeting was generously hosted by NOAO, Gemini, and LSST.

There following people, ordered alphabetically by last name, were present
at least partly throughout the meeting (people who only showed up during
sprint days are not included):

* Tom Aldcroft (Center for Astrophysics | Harvard & Smithsonian)
* Ken Anderson (Gemini Observatory; remote)
* Matteo Bachetti (INAF-Osservatorio Astronomico di Cagliari; remote)
* Jim Bosch (Princeton University; remote)
* Larry Bradley (STScI; remote)
* Simon Conseil (CRAL, Univ Lyon1, CNRS; remote)
* Matt Craig (Minnesota State University Moorhead)
* Steve Crawford (STScI)
* Kelle Cruz (CUNY Hunter College)
* Lia Corrales (University of Michigan)
* Dan D’Avella (STScI; remote)
* Nadia Dencheva (STScI)
* Gregory Dubois-Felsmann (Caltech/IPAC; remote)
* Nick Earl (STScI)
* Glenn Eychaner (Datalab/NOAO/AURA)
* Mike Fitzpatrick (NOAO)
* Adam Ginsburg (NRAO)
* Tatiana Goldina (Caltech/IPAC; remote)
* Perry Greenfield (STScI)
* Leanne Guy (LSST; remote)
* Tim Jenness (LSST)
* Stephanie Juneau (NOAO)
* Kathleen Labrie (Gemini Observatory)
* Pey Lian Lim (STScI)
* Stuart Mumford (The University of Sheffield)
* Robert Nikutta (NOAO)
* Dara Norman (NOAO)
* John Parejko (University of Washington; remote)
* Tim Pickering (MMT Observatory)
* Adrian Price-Whelan (Princeton University)
* Bruno Quint (SOAR Telescope; remote)
* Tom Robitaille (Aperio Software Ltd.)
* Trey Roby (Caltech/IPAC; remote)
* David Shupe (Caltech/IPAC)
* Jonathan Sick (LSST)
* Chris Simpson (Gemini Observatory; remote)
* Brigitta Sipocz (DIRAC Institute, University of Washington)
* Megan Sosey (STScI)
* Joanna Thomas-Osip (Gemini Observatory; remote)
* Erik Tollerud (STScI)
* James Turner (Gemini Observatory; remote)
* Marten van Kerkwijk (University of Toronto; remote)
* Ben Weaver (NOAO)

# Main Meeting

## Monday (Dec 3, 2018)

*The focus for this day was the Astropy core package.*

### Status of Astropy Core Package

Tom Aldcroft presented the status of the Astropy core package to start off
relevant discussions. This was followed by subpackage maintainers providing
updates to their respective subpackages. There had been great progress since
the last meeting; e.g., dropping Python 2 support in 3.0, implementing APE 14
for WCS, velocities in coordinates, new `uncertainty` subpackage, and
performance enhancements in 3.1. Furthermore, citation of Astropy in other
works was increasing rapidly, partly a reflection of community and journal
standards. On the Google Summer of Code (GSoC) side, Astropy had been active
since 2013, mentoring 2-7 students per summer.

Sustainability remains an open issue, as top 15 contributors were responsible
for 85% of the commits and 80% of the comments. Several subpackages (i.e.,
`cosmology`, `io.ascii`, `io.misc`, `io.fits`, `io.votable`, `modeling`, `samp`,
`stats`, `table`, `time`, and `wcs`) were in need of help. For a complicated
subpackage such as `io.fits`, it was particularly difficult to find a lead
maintainer without institution support. Perhaps ASDF would replace FITS but
not in the near future. Meanwhile, `io.misc` should probably have at least
one maintainer per format (e.g., HDF5 and ASDF).
There was also a need for more people on the team with broader knowledge of the
code base; i.e., contributors who are comfortable with reviewing code that
is not "theirs." In addition, there was desire to expand the team of core
contributors, more so than one-time contributors.

### Release of 3.1: How Did We Do?

Nadia Dencheva presented a post-3.1 release analysis. The release, which
happened during the meeting, involved 250 pull requests (34 were related to
performance enhancements) and 107 contributors (60 of which were new).
There were some significant speed-ups and new benchmarks
(e.g., `convolution`, `coordinates`, `stats`, and `units`). However, not all
concerns from the performance survey were addressed (e.g., `io.ascii`,
`io.fits`, `modeling`, and `table`).

The lack of adherence to feature freeze deadline led to extra burden on the
release manager. Some ideas to improve the process were discussed, including
but not limited to separating "feature" and "code" freezes.

### unyt and units

Despite the success, Astropy still had work to be done. Among them was
consolidating `units` subpackage with `unyt`, which originated from the `yt`
project. David Shupe led this discussion, along with Erik Tollerud and
Marten van Kerkwijk. Astropy's `units` subpackage is not very accessible
outside the astronomy community, yet there were reasons to not replace it
altogether with `unyt` (e.g., overhead of refactoring with little performance
gain and reliance on `sympy`).

Therefore, it was deemed beneficial to instead implement an interoperability
layer between them. Such a project, albeit experimental, could possibly be
funded by NUMFocus or GSoC. Marten was to spearhead this effort, starting
with [#8213](https://github.com/astropy/astropy/pull/8213).

There was also a `Coord` package by LSST DESC, which duplicated
functionality of `coordinates` subpackage; This was brought up but not
discussed in great detail.

### Breakout Session: NDData

*To be written...*

## Tuesday (Dec 4, 2018)

The focus for this day was the Astropy ecosystem.

## Wednesday (Dec 5, 2018)

The focus for this day was Astropy and the astronomy community.

# Sprints

Sprint were held on Thursday and Friday (Dec 6-7, 2018).

Lia Corrales gave an NOAO lunch talk titled "Collaborations in the Extreme:
The Rise of Open Code Development in the Scientific Community" on behalf of
Kelle Crus. Meanwhile, Brigitta Sipocz also talked about "The Astropy Project:
A Community Python Ecosystem for Astronomy".

Adrian Price-Whelan also gave a colloquium titled
"The Dynamic Milky Way in the Gaia Era" across the street at Steward
Observatory.