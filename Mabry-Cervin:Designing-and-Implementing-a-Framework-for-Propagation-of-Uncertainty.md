### Astropy: Designing and Implementing a Framework for Propagation of Uncertainty
Mabry Cervin
mpcervin@uncg.edu

# Abstract
Astropy is a project to establish a convenient and powerful framework for astronomy related data analysis. Astronomical data in most cases is a representation of physical measurement. Any such measurement has an intrinsic uncertainty which must be handled properly throughout any computations for the result to have physical meaning. The proposal here suggests a framework allowing the propagation of uncertainty within Astropy and outlines the steps to achieve it.

# Proposal
Propagation of uncertainty requires tackling both general programming issues (speed, space, modularity, etc) and physics/statistics issues (correlated data, operations that lack defined propagation methods, etc). The most efficient way to solve both types of issue is to design and implement a flexible, extensible framework for describing the uncertainty of data. 

  Automating uncertainty propagation would be an incredible feature for Astropy. It would allow astrophysicists to spend more time on tasks such as data collection and interpretation, rather than the tedious mathematics of uncertainty. It is a feature that can be kept general enough to be extended and useful throughout the lifetime of Astropy as a whole.

  The framework will be an affiliated package for Astropy. The first goal will be to integrate the functionality of the Python package Uncertainties with Astropy’s class Quantity. Making the uncertainty propagation framework an affiliated package will allow it to be powerful enough to be useful, but without needing complicated changes to what is a widely used core class.
 
 Once the framework supports using Uncertainties within Quantity, it will be extended to support more specific astronomy features such as alternative uncertainty distributions. Keeping the framework general and well documented will allow developers to adapt it to even more specific uses that they might encounter.

  Integrating the Uncertainties package will make the framework immediately useful for Astropy users and leverage existing open source code. The Uncertainties package supports uncertainty propagation by automatic differentiation which is a very low overhead technique and equivalent to the standard methods of propagation in physics and astronomy. While not all functionality of Uncertainties will work for Astropy, it will allow for rapid development of a more specific framework as more features can be developed in place. Changes made to the Uncertainties code will likely be general enough to be pushed back and benefit both projects.


  The interface for the uncertainty framework will be designed with heavy input from the community using Astropy. A large subset of the Astropy userbase will be able to benefit from automatic uncertainty propagation and the interface will need to fit into their existing workflow. The Astropy mailing list is very active and interface discussion will make excellent use of the GSoC Community Bonding Period.



  The framework will neatly solve many practical problems encountered when operating on large sets of physical data with uncertainty. This includes:

Correlated Error:

  Uncertainties in different data sets may be correlated. Performing an operation on two or more datasets with correlated error requires different methods when propagating error. Data can either be correlated intrinsically at the time of measurement (systematic correlation) or one set can be derived from another making those two correlated. The former can be handled by allowing astronomers to mark data sets as correlated and tracking those markers through sequential operations. The latter is handled by tagging data sets with a unique ID and storing the IDs in the resulting data set each computation. Methods for propagating error can either propagate the correlated error properly, or issue a warning and propagate as if there is no correlation. My pull request #984 is an initial implementation of the correlation tracking.


Tracking Random Variables:

  A given random variable with uncertainty can appear multiple times in a chain of computations. In many cases it is necessary to know what random variables formed a data set in order to properly determine the uncertainty for that data. E.g. given a data set ‘y’ formed by the addition of a random variable ‘x’ with uncertainty to another data set, subtracting ‘x’ back out of ‘y’ should leave the uncertainty of ‘y’ untouched by ‘x’. By tracking what variables go into forming a particular piece of data, such situations can be cleanly resolved. The existing Uncertainties package fully implements this in a transparent way.


# Roadmap:

April 21 - May 19
    Practice with Git, Sphinx (documentation tool), and test framework. Create github and mailing list for the affiliated package. Learn the Uncertainties package and begin participating on their developer mailing list.

May 19 - June 2
    Coding period begins. Create uncertainty propagation class that integrates the Uncertainties package with Quantity. Focus on getting the framework to a minimal, but testable state using the existing Uncertainties framework for Numpy arrays.

June 2 - June 16
    Make sure simple operations (addition/subtraction/multiplication/division) from Uncertainty work as expected. Write tests for each operation. Begin mailing list discussions for Astropy specific requirements.

June 16 - June 30
    Verify that all Uncertainties operations (including trig functions, log, etc) work and have tests. Verify that random variable tracking from Uncertainties works and has tests. Using mailing list discussions evaluate what changes need to be made to Uncertainties code.
    
June 30 - July 14
    Add code to track and warn about correlated data sets (based off pull request #984). Identify mailing list suggestions that are critical and begin implementing and testing them. Make sure that framework is in a usable state.

July 14 - August 4
    Continuing to use mailing list feedback, identify steps to fully integrate the package into Astropy. Make sure tests and documentation are fully up to Astropy standards.

August 4 - August 18
    Implement feedback from mailing list. Make sure all tests are working. Write documentation including guides and tutorials for using framework features. End of coding period.

August 18
    Prepare and submit evaluations and sample code. Monitor the framework’s use in Astropy and continue developing where necessary to make it a useful package.






# Biographical:
* Name - Mabry Cervin
* Email - mpcervin@uncg.edu
* Telephone - 
* US Eastern Timezone
* Github Username - Epitrochoid
* Blog URL - mexcess.blogspot.com
* RSS Feed - http://mexcess.blogspot.com/feeds/posts/default?alt=rss
* IRC Nick - 
* Skype Username - 

I am a junior level undergraduate at the University of North Carolina Greensboro double majoring in Physics and Computer Science, seeking a BSc, and expecting to graduate in 2015.  My primary interest is in computational physics with a focus on astrophysics/cosmology. I am a long time user of Linux and almost exclusively a user of open source software. Astropy is a perfect intersection of those three topics and I am excited for the possibility of working with the project and participating in GSoC.

  I am comfortable programming in C/C++, Haskell, Python, Lua, and Java. My computer science courses are taught using Java, and I have had a deep interest in Haskell and functional programming for the past two years. I have programmed in VHDL on the Xilinx FPGA platform, and I have worked in C on the Arduino.

  GSoC has been an incredible gift to open source software. I would like to participate in the program both to give back to FOSS and because it would be an extraordinary experience for me. The subject of my proposal is relevant to my academic interests, both physics and computer science, and would provide valuable exposure to the application of them. GSoC is uniquely set up to foster new contributors to open source software. The program would allow me to grow my programming skills, not just in coding, but also in interacting with other developers, applying coding to physics, and producing code that is useful to others.

I have two contributions, one when I applied last year. Both are to the Astropy project.    
* https://github.com/astropy/astropy/pull/2211
* https://github.com/astropy/astropy/pull/984


Related physics coursework:
* General Physics with Calc I&II
* General Physics Lab I&II
* Astrophysics
* Microinterfacing for Scientists
* Computational Physics I&II (currently enrolled in II)
* Modern Physics (currently enrolled)

Related computer science coursework:
* Introduction to Computer Science
* Data Structures I&II
* Foundations of Computer Science I&II
* Software Engineering (currently enrolled)


  I am also a musician playing drums and piano. I perform in a band that has recorded an album and toured the east coast. Our Soundcloud page is available at:
https://soundcloud.com/burn-doordoordoordoor
