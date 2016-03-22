## Student Information
**Name:**Bhautik Mavani<br/>
**Email**: mavanibhautik@gmail.com<br/>
**Github**: [mvnnn](https://github.com/mvnnn)<br/>
**Twitter**: [Bhautik Mavani](https://twitter.com/mvnbhautik)<br/>
**Time-zone**: UTC + 5:30

## University Information
**University**: [Dhirubhai Ambani Institute of Information & Communication Technology, Gandhinagar](http://www.daiict.ac.in/)<br/>
**Major**: Computer Science<br/>
**Current Year and Expected Graduation date**:Third year, 2017<br/>
**Degree**: B.Tech

# Programming details
## Platform details
I use Linux mint 17.3 "Rosa" as my primary work machine and **Atom** as my primary text editor because it's very promising new editor and provide a lot of new functionality.Sometimes I also use Sublime Text 3. I am very much familiar with Git and Github.

##Programming experience
I have 3-year programming experience in web developing and 2-year programming experience in python. I have done 3-month internship as a web developer and 1-month internship as a game developer. I had developed more then 6 web app and two website using HTML,CSS,javascript(es5 and es6), AngularJS, Jquery, BackboneJS, React, Bootstrap, materialize, material-UI in Front-end and Django,NodeJS in Back-end using database MongoDB and Mysql. I am doing programming using python, C and java. I have done Data Analysis and Statistics course on coursera. I'm proficient in Cython and Numpy. I like Python because of it's simplicity and readability and the large number of available open source libraries.


#Project Proposal Information
##Proposal Title
Implement Public API for ERFA
##Proposal Abstract

API is a software-to-software interface, not a user interface. With APIs, applications talk to each other without any user knowledge or intervention. APIs also allow user to access certain internal functions of a program. In the simplest terms, an API allows one piece of software to interact with another piece of software. So we can use this public API with another project easily and any third party user can also use this API. 
##Proposal Detailed Description
The main goal of this project is pulling erfa out and making it public API so that any project can use it without needing astropy. The basic idea of the project is to create a new python package that provides an Python interface to the C library "ERFA". ERFA is a licensed copy of another library called SOFA, containing low-level astronomy tools. Need to figure out “_erfa” dependency and set up this dependency in new public API erfa. Make changes in “_erfa” files in new erfa API. I set up for test erfa using pytest.
After remove _erfa from Astropy I need to change some files which is dependent in _erfa of Astropy and then I add “erfa” in “dependencies” and modify all dependent files which is dependent on _erfa. I write documentation for erfa and then build using sphinx.


##Timeline:
I have no other plans for this summer and I am quite sure that I'll be able to give 45-55 hours a week for the project. I am familiar with astropy codebase and development workflow. My classes starts in August but that won't be an issue as it will be beginning of the semester and academics load will be less and I'll be working with same pace. I'll be writing tests and documentation along with implementation.

22 Apr - 22 May: Community Bonding Period. Discuss more about the project with mentors, know the community.

23 May - 29 May : Start to build erfa public API

30 May - 5 June : 

6 June - 12 June :

13 June - 19 June :

20 June - 26 June :  Mid term evaluation

27 June - 3 July :

4 July - 10 July :

11 July - 17 July : Implementing a more complete test suite for the python side of the code.

18 July - 24 July :  important feature would be to set up a mechanism for defining long-version name aliases for each function.

25 July - 31 July : Modify some astropy code which is dependent on erfa. I remove “astropy/_erfa”, “cextern/erfa”, “licenses/ERFA.rst” and then I add “erfa” in “dependencies”. I replace erfa dependent module with new erfa. 

1 August - 7 August : Making the necessary changes to ensure everything continues to work in Astropy. Write documentation for erfa.

8 August - 14 August : Write remaining documentation for erfa

15 August - 23 August: Final week.

##Link to a patch/code sample, preferably one you have submitted to your sub-org
I was introduced to Astropy in January 2016,Since then I have been consistently contributing and learning from the great community.Here is a list of all pull requests in chronological order.
* https://github.com/astropy/astropy/pull/4511
* https://github.com/astropy/astropy/pull/4637
* https://github.com/astropy/astropy/pull/4608
* https://github.com/astropy/astropy/pull/4470

##Links to additional information
* http://intermediate-and-advanced-software-carpentry.readthedocs.org/en/latest/c++-wrapping.html
* https://docs.python.org/2/extending/extending.html
* Guidelines for writing documentation http://www.astropy.org/affiliated/
* To write documentation http://www.sphinx-doc.org/en/stable/