# Welcome to the BTS_MBDS_Sharepoint wiki!

### Hello my fellow MBDS Students, in order to collaborate in this repo please follow the next steps:

0.- Preliminaries
1.- Fork the target repo to your own account.
2.- Clone the repo to your local machine.
3.- Check out a new "topic branch" and make changes.
4.- Push your topic branch to your fork.
5.- Use the diff viewer on GitHub to create a pull request via a discussion.
6.- Make any requested changes.
7.- The pull request is then merged (usually into the master branch) and the topic branch is deleted from the upstream (target) repo.


## 0.- Preliminaries: 

**0.1** Create a Github account 

**0.2** Set-up Git on your machine: https://docs.github.com/en/enterprise-server@2.20/github/getting-started-with-github/set-up-git

**0.3 **Create folder in your system where you will store locally all the content from the repo, open a terminal/console and navigate to the folder you just created (example: cd /myfolder/).

## 1.- Follow the steps from here: 

https://docs.github.com/en/enterprise-server@2.20/github/getting-started-with-github/fork-a-repo

## 2.- Clone the repository by doing:

If you have a SSH key enabled:

`git clone git@github.com:techno1731/BTS_MBDS_Sharepoint.git .`

If you don't have one or don't know what SSH key is do:

`git clone https://github.com/techno1731/BTS_MBDS_Sharepoint.git .`

## 3.- Create your own branch to avoid deleting and/or modifying files by mistake (change "name" for your name or whatever you like that no one else can think about) but first you need to set up the remote to update from:

To get latest content from the master branch do:

**3.1.-** Create a "remote" to update from by doing:

With SSH:

`git remote add upstream git clone git@github.com:techno1731/BTS_MBDS_Sharepoint.git .`

Without SSH:

`git remote add upstream https://github.com/techno1731/BTS_MBDS_Sharepoint.git .`

("upstream" is just to refer to the master branch you can also name it "origin" or however you like, except master don't use that)

Verify it was added correctly by doing:

`git remote -v`

You should see the connection. 

**3.2.-** Sync all commits done to master branch

`git fetch upstream`

**3.3.-** Update local directory with latest commits.

first change to the master branch by doing:

`git checkout master`

then do: 

`git merge upstream/master`

**3.4** Now do you own branch 

`git branch sharepoint-name`

`git checkout sharepoint-name`

Now you are ready to collaborate!!

## 4.- Push to github Add/modify or delete files LOCALLY, and when you are happy with your changes simply do:


`git add .`


("." is for all files/folders, you can also add a single file by adding the path to the file and the file name example: git add newfile)

then do the commit and add a short description (or a longer one using your favorite editor which is Vim XD):

`git commit -m "Fixed documentation typos, added new ipython notebook for tensorflow learning"`

4.1 Verify what will be committed to make sure you are everything is OK.

`git status`

3.2 Push the changes to your branch on github.

`git push --set-upstream upstream sharepoint-name`

5.- Pull request:

At this point, you are ready to make a pull request to the original repository.

You should navigate to your forked repository, and press the “New pull request” button on your left-hand side of the page. 

You can modify the branch on the next screen. On either site you can select the appropriate repository from the drop-down menu and the appropriate branch. Once you have chosen, for example, the master branch of the original repository on the left-hand side, and the new-branch of your forked repository of the right-hand side, GitHub will alert you that you are able to merge the two branches because there is no competing code. You should add in a title, a comment, and then press the “Create pull request” button.

At this point, the maintainers of the repo will decide whether or not to accept your pull request. They may ask for you to edit or revise your code prior to accepting the pull request.