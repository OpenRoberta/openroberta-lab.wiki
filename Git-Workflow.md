## Step-by-step guide for team members

Command | Description
--- | ---
git clone https://github.com/OpenRoberta/openroberta-lab.git | get the repository for the first time
git checkout develop | get the work of the other developers ... 
git pull | … from the remote repository
git branch myFeature | create a feature branch ...
git checkout myFeature | … and start working with it. code in eclipse, write tests.
git status | list all files, that have been created, modified or deleted
git add <file1> <file2> | add one or more files for a commit. Better: "add --all" to add all changes.
git commit -m "reasonable message" | commit into your local feature branch. coding, adding, committing may happen many times. All changes are local.
! | now everything is committed, the work is done, others should take advantage of your work
git checkout develop | you need to know, what others have done since your branch. Thus: get their work ...
git pull | … from the remote repository. No problem here.
git checkout myFeature | you have to check, whether work of others conflicts with your work
git rebase develop | this is the crucial part. Read the comment about rebasing below! We assume, that the rebase finished successfully. Run all unit tests. If errors pop up, you have to solve conflicts. If you are a beginner, get help!
git checkout develop ; git merge myFeature | Hurry to checkout develop and merge your changes. If the rebase terminated with "fast forward", there should be no problem. The merge will terminate with "fast forward", too.
git push | push it to the remote repository
git branch -d myFeature | delete your feature branch, but you can continue to work with it. Don't care. Your work is saved in "develop".

## The benefit of rebasing

Consider the following situation: you have got the develop branch from the remote repository. You start to implement your new feature but other devloper do the same. Sometimes they are faster than you and push their changes to the remote develop branch before you do. You have a problem: is there a conflict between their work and your's?

In this situation you would consider it a big advantage, if you had started your work _after_ the other developers had pushed their changes. Thus you may ask the question: when I would apply my changes (i.e. my commits) on top of the actual develop branch, do conflicts arise or are my changes and the changes of the others compatible?

Exactly this question is answered by the command "git rebase develop". You are working in your branch "myFeature". Git returns to a common ancestor commit of both branches (that must exist, you departed from develop in the past!), saves all changes you have committed in your branch "myFeature" starting from that ancestor. Then it takes the _actual_ branch "develop" and applies your changes one after the other. There are two outcomes:

   + you didn't change resources that the other developers changed and the other developers didn't change resources you changed.
   + you are lucky, nothing to do. Git says "fast forward" to express that. Fine.

   + other developers and you changed the same resource, Git complains about a conflict. Fine too, but work.
   + use a merge-tool (e.g. that builtin into eclipse) to solve the conflict by copying, ignoring or editing the resources one after the other, then commit your edit. This will complete the rebase. You have solved the problem.

In both cases your branch now originates from the current develop. If you have rebased, do not forget to run all tests!

## Guide for contributors (Forks and pull requests)

* first you fork the openroberta-lab repository on github: open the repository page and in the top-right corner of the page, click `Fork`. You get a fork on github with URL `https://github.com/<username>/openroberta-lab.git`
* clone this repository to get a local copy of it. You should work on a feature branch (e.g. `feature/myAdditions`) derived from develop:
```bash
git clone https://github.com/<username>/openroberta-lab.git
cd openroberta-lab
git checkout develop
git checkout -b feature/myAdditions
```
* add the upstream repository to your local clone, because you want to synchronize on that repository and submit a pull request against it
```bash
git remote add upstream https://github.com/OpenRoberta/openroberta-lab
```
* now you can make changes in your feature branch, commit them and push them to your personal repository on github. Please write (more) tests and execute them often. Please use the formatter we supply in the Resources folder. This makes collaboration easy. Follow software engineering rules like KISS (keep it simple and stupid), DRY (don't repeat yourself), use meaningful names, ... ... .
* from time to time you should integrate changes from upstream into your feature branch. This is called _rebasing_. Sometimes you have to resolve conflicts, sometimes you are lucky and a fast-forward takes place (there is a special page explaining rebasing). After a rebase, if you push to your personal repository on github, you have to force the push:
```bash
git checkout feature/myAdditions
git fetch --all
git rebase upstream/develop
git push --force
```
* after you have finished your work, you can create pull request to ask for integration of your work into the upstream repository. You _must_ rebase immediately before you do that! On the github web page of your personal repository click the `Pull request` button on the upper left side, select the right branches and follow the instructions.
* if you continue to work and update your your personal repository on github by pushing local changes, this will update pending pull requests.
