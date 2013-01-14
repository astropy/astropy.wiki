# The first step is to fork the repository from which you can work. Clone the fork and start a new working repository.

# It is generally better if you issue pull requests from a
branch that is not your master branch.  So, the next step is to create branch.  It is best if the branch has a name related to the code.   For example,  assuming "origin" is your fork
and "upstream" is the main astropy repo, then the branching process would look like:

   git fetch upstream
   git branch robust-statistics upstream/master
   git checkout robust-statistics
   ... do your coding and commits ...
   git push origin robust-statistics

That creates a new branch called "robust-statistics" thats based on an
up-to-date master from the astropy repo.  Then after you've done your
coding, it pushes the branch up to your github repo. The reason for
this is threefold: First, it lets you work on multiple branches at the
same time instead of just one.  Second, it keeps you from accidentally
pulling in the upstream master into your branch (which you basically
never want to do).  Third, when we merge, the name of the branch
appears in the commit message.  So it's mildly helpful if the name is
more descriptive than "master".
