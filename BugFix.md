# What is a bug fix? #
A bug fix is a change, which corrects for something, but do **not** add new features.

# Fixes in the stable release #
From time to time there are bugs in the stable release. These possibly also needed to be added to the development (`master`) branch as well, this is done by merging the up.

# How to #

  * Checkout the stable branch (if bug exist in the stable release as well): `git checkout stable`
  * Fix the bug
    * If a user has exported a changeset using `git format-patch` ([see below](#for-users-contribute-a-bug-fix)), so import it: `git am file`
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


# *For Users*: Contribute a bug fix #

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

Commit your change:

```
git add -u
git commit
```


## Pull-request using github ##
[Fork the repository](https://help.github.com/articles/fork-a-repo/) and push your changes there:
```
git push https://github.com/USER/csg.git
```
replace `USER` by your github handle. After pushing open a [pull-request](https://help.github.com/articles/using-pull-requests/#initiating-the-pull-request).

## Mail us the patch ##
If you don't like github, export your commit:
```
git format-patch HEAD^
```
and send the patch (the `0001-` file) to devs@votca.org

