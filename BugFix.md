# What is a bug fix? #
A bug fix is a change, which corrects for something, but do **not** add new features.

# Fixes in the stable release #
From time to time there are bugs in the stable release. These possible also needed to be added to the development (`master`) branch as well

# How to #

  * Checkout the stable branch (if bug exist in the stable release as well): `git checkout stable`
  * Fix the bug
    * Possibly a user has exported a changeset, so import it: `git am file`
    * Possibly a user send a patch, so apply it: `patch -p1 <file.patch`
  * Commit the change: `git commit -m "bla bla (fix #XXX)`. The string 'fix #XXX` will prompt github to close the issue with number XXX.
  * Merge it into the default branch
    * `git checkout master`
    * `git merge stable`
    * Possibly fix conflicts
      * `edit file`
      * `git add file`
    * `git commit -m "merge with stable"`
    * `git push`


# Contribute a bug fix #

Make sure your username and email is correct for committing, check the output of:
```
git config user.name
git config user.email
```
To change it use
```
git config user.name "First Last"
git config user.email "abc@def.org"
```

If you have not done it already, checkout the source and go there:

```
git clone https://github.com/votca/csg.git csg
cd csg
```

Fix the bug and have a look at your changes with `git diff`.

Commit your change and create a patch out of it:

```
git add -u
git commit
git format-patch HEAD^
```

Send the patch to devs@votca.org