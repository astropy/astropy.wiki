We have a continuous integration server set up in a Jenkins instance hosted by Shining Panda.

[Jenkins Dashboard](https://jenkins.shiningpanda.com/astropy/)

This server also produces built documentation here:

[Latest Astropy Documentation](https://jenkins.shiningpanda.com/astropy/job/astropy-doc/lastSuccessfulBuild/artifact/docs/_build/html/index.html)

@mdboom and @astrofrog have accounts.

Shining Panda itself is testing for Debian Squeeze with the following combinations:

   - py2.6/numpy1.4, py2.6/numpy1.5, py2.6/numpy1.6
   - py2.7/numpy1.4, py2.7/numpy1.5, py2.7/numpy1.6, py2.7/numpy-git-master
   - py3.1/numpy1.6
   - py3.2/numpy1.6, py3.2/numpy-git-master

@astrofrog is running a Jenkins instance on Mac OS 10.7 (though is unable to publish to Shining Panda due to the requirement of  using a web proxy at his installation). The Jenkins instance is set up to send out email notifications to people that break the build of the master branch.

@iguananaut has Windows XP builds that are published to Shining Panda