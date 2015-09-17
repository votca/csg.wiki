# Introduction #

This is a small guide on how to make a release.

# Major release #
something like 1.2 -> 1.3

  * Check for open issues
  * Update [changelog-csg](https://github.com/votca/csg/blob/master/CHANGELOG.md) and [changelog-ctp](https://github.com/votca/ctp/blob/master/CHANGELOG.md), see changes since last release:
```
git log --no-merges v1.2..master
```
  * Checkout master branch: `git checkout master`
  * Merge stable into default if not already done: `git merge stable`
  * Checkout stable branch: `git checkout stable`
  * Merge master into stable: `git merge master`
  * run testsuite
  * test build on AIX and Mac OS
  * test if manual has documentation for all xml options
  * run [make_release.sh](https://github.com/votca/admin/blob/master/scripts/make_release.sh) from the admin repository
  * update reference file on www.votca.org using `make upload` in the manual
  * send email to the mailing list
  * add a news item to www.votca.org
  * send email to the distribution packager
  * Increase version number in the master branch
  * Move remaining open issue to the next release
  * Remove old release tag from issues

# Bugfix release #
something line 1.2.1 -> 1.2.2
  * Checkout stable branch: `git checkout stable`
  * Update [changelog-csg](http://www.votca.org/development/changelog-csg) and [changelog-ctp](http://www.votca.org/development/changelog-ctp), see change from last release:
```
git log --no-merges v1.2.1..stable
```
  * run testsuite
  * test build on AIX and Mac OS
  * test if manual has changed and build it
  * run [make_release.sh](https://github.com/votca/admin/blob/master/scripts/make_release.sh) from the admin repository
  * update reference file on www.votca.org if needed
  * send email to the mailing list
  * add a news item to www.votca.org
  * send email to the distribution packager
