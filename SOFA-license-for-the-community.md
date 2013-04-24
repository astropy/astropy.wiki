# Summary

The Astropy project and members of the astronomical community recognize the
great value in the International Astronomical Union's SOFA service, which "has the task of establishing and maintaining an accessible and authoritative set of algorithms and procedures that implement standard models used in fundamental astronomy."  The SOFA Software Collection provides a definitive and well-tested implementation of these algorithms and allows astronomers and software developers to rely on the
C or FORTRAN libraries in their own works.  

A number of open-source projects have adopted the SOFA Software Collection to
provide fundamental time and coordinate manipulation functions.  These projects
include Astropy, PyAST, Starlink, PAL, DS9 _**[PLEASE FILL IN HERE]**_.

Prompted by the package managers for popular linux distributions Debian and Fedora,
the [SOFA Software License](http://www.iausofa.org/tandc.html)  has come under scrutiny and been declared "Non-free".  The next section provides a detailed discussion of the rationale.  The impact is
that projects which use SOFA at any level cannot be included in the standard
package repository for these distributions.  This pathway for installing software
is very common among astronomers _[link to survey?]_ and the projects represented in this
letter consider it a requirement for their project.

The current SOFA Software License therefore presents a problem in that we are unable to fully
support our user community while including the SOFA Software Collection.  We have made several attempts to contact the SOFA board and engage in a discussion concerning the SOFA license and how we might move
forward to a solution that is compatible to all parties.  Unfortunately we have been
unsuccessful and have not received any formal response from previous inquiries.

If the license conflict cannot be resolved then several projects will be forced to discontinue use of the SOFA library.  This entirely defeats the purpose of the IAU sanctioning a reference
implementation of these fundamental algorithms. 

_We feel that the IAU SOFA service_
_can work under License terms that protect all their interests and copyrights while allowing_
_the astronomy community to benefit from their work._  We are petitioning the SOFA board to
engage our community in a constructive discussion of how to adjust the SOFA License accordingly.

# Why the SOFA license is non-free
_**[SOME BACKGROUND in FREE SOFTWARE LICENSES]**_.
The exact definition of free software may change between the different groups that advocate its use (the Free Software Foundattion and the Open Source Initiative being two of the most prominet), but all agree that free software allow users to run the program for any purpose, copy and modify the code and redistribute the program, either modified or in its original form.

Free software licenses can be broadly grouped in "copyleft" and "non-copyleft" licenses. Copyleft licenses (being the GNU Public License the most prominent) enforce that derived works must be licensed under the same license of the original work. Non-copyleft licenses allow redistributors to combine the licensed material with other license terms, potentially adding further restrictions to a derived work. 

Free software licenses may incompatible if, when combined together in a derived work, they contain contradictory conditions. In this context, A license is said to be "compatible with the GPL" if the software can be combined with software under the GPL. The derived software must be licensed under the GPL. Some examples of "GPL compatible" licenses are: MIT, X, BSD with 2 clauses and BSD with 3 clauses. In the other hand, the original BSD license (BSD with 4 clauses) is incompatible with the GPL.

Compatibility with the GPL is important because the GPL (in its different versions) is the most used free software license. One example here is [SAOImage DS9](http://hea-www.harvard.edu/RD/ds9/site/Home.html), which includes much software that is licensed under GPL. Therefore, a binary distribution of DS9 requires to release all its source code (including contained third party packages) under GPL. Since DS9 also incorporates SOFA and SOFA cannot be distributed under GPL, a binary distribution (as for example in [their download page](http://hea-www.harvard.edu/RD/ds9/site/Download.html)) is illegal.

One specific point is the inclusion of SOFA in software distributions. Distributions are today a major way for the user to install the software. They exist for Linux (Fedora, Debian), but also for other operating systems (f.e. Fink for MacOS X). Many Distributions apply specific rules to the inclusion of software. Examples are the [Debian Free Software Guidelines](http://www.debian.org/social_contract) or the [Fedora Packaging Licensing Guidelines](https://fedoraproject.org/wiki/Packaging:LicensingGuidelines).

For Fedora, the SOFA License was reviewed in the ["Fedora Legal" mailing list](http://lists.fedoraproject.org/pipermail/legal/2012-November/002014.html). According to the review:

  * Clause 3c forbids the redistribution of modified copies of SOFA unless the names of the routines are modified. _This clause negates the freedom to redistribute SOFA in modified form._
  
  * Clause 4 forbids the use of SOFA to "bring disrepute" by "inappropriate use" or "inappropriate modification". Apart that the "inappropriate" term is not clearly defined, _this clause negates the_
_freedom to use SOFA for any purpose_.

The review in the [Debian legal mailing list](http://lists.debian.org/debian-legal/2012/02/threads.html#00026) has a similar outcome. Although SOFA is now going to be part of the next Debian distribution, it is expected to get a major licensing ticket which leads to its removal from Debian if the license is not immediately changed according to the Debian rules.
_**[MORE TO COME]**_

# Proposed changes or alternative licenses
_**[IDEAS]**_
  * _Do not write your own license_: Intellectual Property and Copyrigth laws are very complex. Unless you can afford a team of lawyers, it is easier to choose an existing license
  
  * _Do choose an existing license_: Avoid unnecessary license proliferation

  * _Choose a license compatible with packages currently using SOFA_: 
  
  * _Choose a license compatible with the GPL_: it is the most used license out there
  
  * _Do not use GPL_: This restricts its incorporation in non-GPL programs, like IDL applications.