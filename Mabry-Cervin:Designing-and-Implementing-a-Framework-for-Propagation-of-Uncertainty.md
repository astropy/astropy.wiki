### # Astropy: Designing and Implementing a Framework
### # for Propagation of Uncertainty
### # Mabry Cervin
### # mpcervin@uncg.edu

Abstract:
    Astropy is a project to establish a convenient and powerful framework for astronomy related data analysis. Astronomical data in most cases is a representation of physical measurement. Any such measurement has an intrinsic uncertainty which must be handled properly throughout any computations for the result to have physical meaning. The proposal here suggests a framework allowing the propagation of uncertainty within Astropy and outlines the steps to achieve it.

Proposal:
    Propagation of uncertainty requires tackling both general programming issues (speed, space, modularity, etc) and physics/statistics issues (correlated data, operations that lack defined propagation methods, etc). The most efficient way to solve both types of issue is to design and implement a flexible, extensible framework for describing the uncertainty of data. 
    Automating uncertainty propagation would be an incredible feature for Astropy. It would allow astrophysicists to spend more time on tasks such as data collection and interpretation, rather than the tedious mathematics of uncertainty. It is a feature that can be kept general enough to be extended and useful throughout the lifetime of Astropy as a whole.

The statistical side of the uncertainty propagation framework will be split into two propagation techniques. The first will be the standard methods of propagating uncertainty for a Gaussian distribution described by the standard deviation. This technique has the benefit of having very low performance overhead. It suffers from only allowing one type of distribution and requiring all mathematical operations to have a well defined propagation method.
    The second technique will be to generate a sample set from the expected distribution, bundle it with the measured data, and apply all data operations to both the data and the sample set. For each mathematical operation applied to the data, the sample set will represent the expected distribution. This technique will require additional overhead for each data operation and additional memory for storing the sample set. Extending it for additional probability distributions is as simple as providing the method to generate the necessary sample set, however. Additionally this technique does not require propagation methods to be defined for each data operation.

    The interface for the uncertainty framework will be designed with heavy input from the community using Astropy. A large subset of the Astropy userbase will be able to benefit from automatic uncertainty propagation and the interface will need to fit into their existing workflow. The Astropy mailing list is very active and interface discussion will make excellent use of the GSoC Community Bonding Period.
    The logic of the framework will be an uncertainty class that can represent either standard Gaussian uncertainty or a generated sample set. The uncertainty will attach to the data and handle propagation through mathematical operations on the data transparently. Using the framework will require a small amount of initialization (primarily choosing the expected error distribution), but an absolute minimum of interaction afterwards.
    The framework will also make it easy for Astropy users and developers to define their own methods for propagating Gaussian error and for generating sample sets for new distributions. This will keep the framework future proof and allow users to make use of the framework even for operations and distributions that are uncommon.

    The framework will neatly solve many practical problems encountered when operating on large sets of physical data with uncertainty. This includes:

Correlated Error

    Uncertainties in different data sets may be correlated. Performing an operation on two or more datasets with correlated error requires different methods when propagating error. Data can either be correlated intrinsically at the time of measurement (systematic correlation) or one set can be derived from another making those two correlated. The former can be handled by allowing astronomers to mark data sets as correlated and tracking those markers through sequential operations. The latter is handled by tagging data sets with a unique ID and storing the IDs in the resulting data set each computation. Methods for propagating error can either propagate the correlated error properly, or issue a warning and propagate as if there is no correlation. 

Tracking Random Variables

    A given random variable with uncertainty can appear multiple times in a chain of computations. In many cases it is necessary to know what random variables formed a data set in order to properly determine the uncertainty for that data. E.g. given a data set ‘y’ formed by the addition of a random variable ‘x’ with uncertainty to another data set, subtracting ‘x’ back out of ‘y’ should leave the uncertainty of ‘y’ untouched by ‘x’. By tracking what variables go into forming a particular piece of data, such situations can be cleanly resolved.

Roadmap:

April 21 - May 19
    Practice with Git, Sphinx (documentation tool), and test framework. Begin discussing interface details on the developer mailing list. Start diagramming proposed interfaces.

May 19 - June 2
    Coding period begins. Finalize diagrams for interfaces. Begin defining the uncertainty class prioritizing the interface and features needed to get to a testable state.

June 2 - June 16
    Add code to track and warn about correlated data sets. Begin working on propagation for Gaussian error using NDUncertainty as a template. Start discussion on the developer mailing list for requirements and expectations for propagation via distribution samples.

June 16 - June 30
    Implement methods for propagating Gaussian error through basic operations (addition, subtraction, multiplication, division). Write test code and verify that framework is in a limited, but usable state.

June 30 - July 14
    Begin defining the interface and structure of the distribution sample set method of propagation. Continue discussion on mailing list to finalize.

July 14 - August 4
    Implement logic and tests for sample set propagation. Implement Gaussian and Poisson sample set generators and test performance versus traditional uncertainty propagation. Get feedback from mailing list.

August 4 - August 18
    Implement feedback from mailing list. Make sure all tests are working. Write documentation including guides and tutorials for using framework features. End of coding period.

August 18
    Prepare and submit evaluations and sample code.





Biographical:

Name - Mabry Cervin
Email - mpcervin@uncg.edu
Telephone - 
US Eastern Timezone
Github Username - Epitrochoid
Blog URL - mexcess.blogspot.com
RSS Feed - http://mexcess.blogspot.com/feeds/posts/default?alt=rss
IRC Nick - 
Skype Username - 

I am a junior level undergraduate at the University of North Carolina Greensboro double majoring in Physics and Computer Science, seeking a BSc, and expecting to graduate in 2015.  My primary interest is in computational physics with a focus on astrophysics/cosmology. I am a long time user of Linux and almost exclusively a user of open source software. Astropy is a perfect intersection of those three topics and I am excited for the possibility of working with the project and participating in GSoC.

    I am comfortable programming in C/C++, Haskell, Python, Lua, and Java. My computer science courses are taught using Java, and I have had a deep interest in Haskell and functional programming for the past two years. I have programmed in VHDL on the Xilinx FPGA platform, and I have worked in C on the Arduino.

    GSoC has been an incredible gift to open source software. I would like to participate in the program both to give back to FOSS and because it would be an extraordinary experience for me. The subject of my proposal is relevant to my academic interests, both physics and computer science, and would provide valuable exposure to the application of them. GSoC is uniquely set up to foster new contributors to open source software. The program would allow me to grow my programming skills, not just in coding, but also in interacting with other developers, applying coding to physics, and producing code that is useful to others.

I have two contributions, one when I applied last year. Both are to the Astropy project.    
https://github.com/astropy/astropy/pull/2211
https://github.com/astropy/astropy/pull/984

Related physics coursework:
General Physics with Calc I&II
General Physics Lab I&II
Astrophysics
Microinterfacing for Scientists
Computational Physics I&II (currently enrolled in II)
Modern Physics (currently enrolled)

Related computer science coursework:
Introduction to Computer Science
Data Structures I&II
Foundations of Computer Science I&II
Software Engineering (currently enrolled)


    I am also a musician playing drums and piano. I perform in a band that has recorded an album and toured the east coast. Our Soundcloud page is available at:
https://soundcloud.com/burn-doordoordoordoor
