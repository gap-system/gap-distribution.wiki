# Preparations for the release


## Is now a good time for a release?

* We aim at making a minor release every several months and a major release once or twice per year. 

* Actual schedule may be corrected - critical bug fixes may need an urgent minor release, and substantial changes may require more time for a major release. 

* Usually, if a previous minor release has been made a couple of months ago, and there is a substantial amount (say, 15 or more) of updated packages and/or changes in the core GAP system, there may be a time for a release.


## Are regression tests of the release branch in a good state?

Evaluate weekly and nightly Jenkins CI tests (the following links are accessible only within University of St Andrews network).

* For the minor release: https://gap-ci.cs.st-andrews.ac.uk/job/GAP-minor-release/ and its downstream projects

* For the major release: https://gap-ci.cs.st-andrews.ac.uk/job/GAP-major-release/ and its downstream projects

Minimal requirements for the test suite to pass:

* no diffs in `testinstall` and `teststandard` with and without packages (checked automatically)
* no diffs in `testmanuals` with default packages loaded (checked automatically) and no break loops or crashes in other two variants of the test (checked manually)
* no errors and warnings when GAP is loaded (checked manually)
* `testpackagesload` should be able to load all packages in all 4 configurations (checked automatically)
* most of the packages should be loadable in `testpackagesload` test (checked manually using the summary at the end of the test log file; requires action in case of essential regressions)
* no critical regressions in package tests in `testpackages` (checked manually using the summary at the end of the test log file (which then can be copied to https://github.com/gap-system/gap/wiki/Status-of-standard-tests-in-GAP-packages); requires action in case of essential regressions)


## Is there anything else to be released?

* Are there any outstanding issues and/or pull requests under the GitHub milestone for the coming release (see https://github.com/gap-system/gap/milestones)? Should they be resolved/merged or left for another release?

* Are there any issues with updated packages that should be resolved either by picking up their next updates? In case package updates are delayed, but it is necessary to proceed with the release, follow instructions at https://github.com/gap-system/gap-distribution/tree/master/DistributionUpdate/PackageUpdate to use their previous releases.


## What should be highlighted in the overview of changes in this release?

* Add an overview of the coming release to the Changes manual, either as a new section for a minor release or a new chapter for a major release.

* For a minor release, use appropriate milestone at https://github.com/gap-system/gap/milestones, but also check the release branch for any obvious omissions.

* For a major release, use appropriate milestone at https://github.com/gap-system/gap/milestones, and also check https://github.com/gap-system/gap/wiki/Changes-between-GAP-4.8-and-GAP-4.9 (or another similarly named page) which may be a better place to work on a draft of a high level overview of changes and new features in a major release.

# Evaluating release candidate

* Evaluate weekly and nightly tests
* Download and install yourself
* Try manually on Windows
* Prepare and test Windows installer

# Publishing release
* Publish files
* Update the website
* Announce the release
* Create a GitHub milestone for the next release (if not yet)
 