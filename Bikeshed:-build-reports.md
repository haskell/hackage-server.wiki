Use cases
---------

In (roughly) descending order of importance:

* Did it build?
    + On the server?
    + On other people's machines?

* If it failed, where's the build log?

* Does it have docs?
    + Uploaded automatically, or manually?

* What was it built with (GHC and Cabal version, dependencies, architecture and OS)?


Tentative design
----------------

### Status indicator

Add "Build status" field in the package description. Field value is in the format:

> Succeeding/failing as of 2014-05-13 [last success] [last failure] [all 42 reports]

* Succeeding/failing links to relevant report.

* Only one successful report should be needed for "succeeding" status. A missing C library, or Cabal hell, or a cosmic ray triggering a bug in the CPU shouldn't be reason to invalidate the whole package.

* Date is necessary, since old packages may not build any more.

If there are no reports yet:

> Unknown [no reports yet]

* "no reports yet" links to reports list.


### List of reports

TODO


### Individual report

TODO


Really far off ideas
--------------------

* Travis integration -- so we can report test results as well