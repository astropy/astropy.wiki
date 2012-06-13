This page documents the steps to releasing a stable version of Astropy

(below are just some random things to remember, feel free to reorder/expand/add)

Releasing
=========

* Make a tar file
 
  - Using `python setup.py sdist` should ensure that no extraneous files are included

* Ensure that it compiles in an environment without Cython

  - This is done on with each revision by the ShiningPanda `astropy-sdist` test.

* Upload tar file to GitHub

* Ensure that website and front page of docs are updated to reflect the fact there is now a stable release

* Add package to PyPI (I think we should have the tar file hosted on GitHub so that we can keep track of download statistics). Here's an example of a package where the tar file is on GitHub: http://pypi.python.org/pypi/APLpy/0.9.8

Advertising
===========

We shouldn't necessarily advertise on all these channels for very first release:

* astropy and astropy-dev mailing lists

* Twitter (@astropy)

* Facebook

* Institutional python mailing lists (CfA, MPIA, etc.)



