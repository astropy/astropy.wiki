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

Free software licenses can be broadly grouped in "copyleft" and "non-copyleft" licenses. Copyleft licenses (being the GNU Public License the most prominet) enforce that derived works must be licensed under the same license of the original work. Non-copyleft licenses allow redistributors to combine the licensed material with other licence terms, potentially adding further restrictions to a derived work. 

Free software licenses may incompatible if, when combined together in a derived work, they contain contradictory conditions. In this context, A license is said to be "compatible with the GPL" if the software can be combined with software under the GPL. The derived software must be licensed under the GPL. Some examples of "GPL compatible" licensess are: MIT, X, BSD with 2 clauses and BSD with 3 clauses. In the other hand, the original BSD license (BSD with 4 clauses) is incompatible with the GPL.

Compatibility with the GPL is important because the GPL (in its different versions) is the most used free software license.

Fedora Linux distributes only Free Software. The SOFA License was reviewed in the ["Fedora Legal" mailing list](http://lists.fedoraproject.org/pipermail/legal/2012-November/002014.html). According to the review:

  * Clause 3c forbids the redistribution of modified copies of SOFA unless the names of the routines are mofified. _This clause negates the freedom to redistribute SOFA in modified form._
  
  * Clause 4 forbids the use of SOFA to "bring misrepute" by "innappropriate use" or "innappropriate modification". Apart that the "innappropriate" term is not clearly defined, _this clause negates the_
_freedom to use SOFA por any purpose_.
   
_**[MORE TO COME]**_

# Proposed changes or alternative licenses
_**[IDEAS]**_
  * _Do not write your own license_: Intellectual Property and Copyrigth laws are very complex. Unless you can afford a team of lawyers, it is easier to choose an existing license
  
  * _Do choose an exisnting license_: Avoid unnecessary license proliferation

  * _Choose a license compatible with packages currently using SOFA_: 
  
  * _Choose a license compatible with the GPL_: it is the most used license out there