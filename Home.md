# LORENE: Langage Objet pour la RElativité NumériquE

This is a git mirror of the LORENE library CVS at [https://lorene.obspm.fr/](https://lorene.obspm.fr/). The repo is set up using `git-cvsimport`



## git-cvsimport

From the documentation:

> `git-cvsimport` imports a CVS repository into Git. It will either create a new repository, or incrementally import into an existing one. Splitting the CVS log into patch sets is done by cvsps. At least version 2.1 is required.

> **WARNING**: git cvsimport uses cvsps version 2, which is considered deprecated; it does not work with cvsps version 3 and later. If you are performing a one-shot import of a CVS repository consider using cvs2git or cvs-fast-export.

> **WARNING**: for certain situations the import leads to incorrect results. Please see the section ISSUES for further reference.

> You should never do any work of your own on the branches that are created by git cvsimport. By default initial import will create and populate a "master" branch from the CVS repository’s main branch which you’re free to work with; after that, you need to git merge incremental imports, or any CVS branches, yourself. It is advisable to specify a named remote via -r to separate and protect the incoming branches.

`git-cvsimport` does not apparently come with the standard git installation. On recent Ubuntu do

```
sudo apt-get install git-cvs
```



## Set-up the mirror

Set the CVS root of Lorene

```
CVSROOT=":pserver:anonymous@octane.obspm.fr:/cvsroot" 
```

and do the import

```
git cvsimport -C lorene -r cvs -o cvs -k -d $CVSROOT Lorene
```

Note that this creates a new git repository, so it should be done only once. The command can take time (a long coffe.)



## Updates (or cvsimports)

In order to import changes from the CVS 

 * Make sure you're in the root directory of your git repository. If you're anyplace else, it will try to do a fresh cvsimport that will again take forever.
 * Make sure you're on your master branch so that the changes can be merged (or rebased) into your local/topic branches.

then do

```
git cvsimport -r cvs -d $CVSROOT Lorene
```

Alternatively, set the configuration options

```
git config cvsimport.module Lorene
git config cvsimport.r cvs
git config cvsimport.d $CVSROOT
```

and simply do

```
git cvsimport
```



## Local changes, exporting, cloning

Local changes should be made on branches different from `master`, and merged to `master` only to export them back to CVS.

Local changes may be exported back to CVS in a couple of commands, see [this link](https://stackoverflow.com/questions/584522/how-to-export-revision-history-from-mercurial-or-git-to-cvs/586225#586225) in case you really want to do that.

For more than one user, it is best to have a single git repository to do the cvsimport. All the other repositories should be a clone (the cloned repository can do the export back). The thing to take care of is that the cloned branch should not track the central git repository. By default, this is how git clone configures your repository but this is easily remedied:

```
git clone git@github.com:computationalrelativity/lorene.git
cd lorene
git config --unset branch.master.remote
git config --unset branch.master.merge
```

and then

```
git pull origin master
```

