It would be good to make sure that all Astropy sub-packages use the same system to print to standard output, so that messages can be filtered (e.g. debug vs production), captured, and automatically include useful information such as the origin of the message.

The purpose of this page is to keep track of the requirements for such a system:

* There should be at least three levels of output: debug, info, and warning

* It should be straightforward to filter levels by importance and customize the threshold level, both via a function/method and via the Astropy configuration file.

* It should be possible to capture logs/messages. One nice way to do this would be via a context manager, e.g.:

    with catch_logs():
        ...

  Furthermore, it would be nice to be able to do this based on the origin or importance of the message.

Open questions:

* How would warnings integrate with the standard warnings module?

* Do we want to be able to change the settings for filtering on a per-subpackage basis?

* Do we want this to somehow catch exceptions?

At the moment, #93 and #183 both contain example implementations, but should just be considered prototypes, as they are both still inadequate.