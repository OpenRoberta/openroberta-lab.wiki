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

First you fork the [project](https://github.com/OpenRoberta/openroberta-lab#fork-destination-box) and prepare your repository. Follow these steps in a terminal:
```bash
# Clone the fork and checkout the 'develop' branch
git clone git@github.com:<username>/openroberta-lab.git
cd openroberta-lab
git checkout develop
# Add the [upstream remote](https://help.github.com/articles/configuring-a-remote-for-a-fork/)
git remote add upstream https://github.com/OpenRoberta/openroberta-lab
```
Now you can make changes, commit them and push them to your personal repository on github. From there you can make pull requests. Since upstream does not stand still you will ned to incorporate those changes from time to time, that is to [sync your fork](https://help.github.com/articles/syncing-a-fork/):
```bash
git fetch --all
git rebase upstream/develop
```
Now you can push (eventually using --force) your repo again. This will also update pending pull requests.
