## In this help document you will learn:
* How to keep your local and remote develop branches up to date
* How to update your feature branch if the upstream code moves ahead  

## Updating your development branch

* If you have not done so already, set the address for the upstream remote. To do this, type `git remote add upstream https://github.com/WCSim/WCSim.git`
* Make sure you are on your develop branch. To do this type: `git branch` and make sure you see ` * develop ` . If you are not on your develop branch, switch to the branch by typing `git checkout develop`. 
* To bring the code changes over to your local copy and then to merge the changes into your code, type: ` git pull upstream develop `.  
* Your local copy of develop is now up-to-date, but if you look at your forked copy of develop on GitHub, it will still be behind. This is because you haven't updated your origin. To do this, type: `git push origin`. Now your develop branch on GitHub should look up-to-date.  

 ## What if the upstream WCSim code moves ahead while I am working?

If the files you are working on move ahead in the upstream code (if someone else's pull request is merged in, for example), you will need to update your feature branch to include these changes.  
* Make sure that you have committed your code changes to your feature branch by typing `git commit -a -m "<message>" `.
* Switch to your develop branch by typing: `git checkout develop `.
* Update your local develop branch in the same way as you did before you started your feature branch. Type `git pull upstream develop `, then update the origin by typing `git push origin`. 
* Switch back to your feature branch by typing ` git checkout <branchname> `. 
* Now, we will merge the changes that we just pulled on to our develop branch to our feature branch. To do this, type: `git merge develop`. 
* If there are no conflicts, you should see a fast forward message. Your feature branch is now up-to-date. 
* If you do get a conflict message, you will need to manually resolve them. There is a [helpful GitHub article](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/) which explains how to do this. 
* If you have already pushed your feature branch to the origin before updating, you will need to do this again. Type: `git push origin <branchname>` 

## Further Reading 
* The GitHub help article on keeping your fork synced can be found [here](https://help.github.com/articles/syncing-a-fork/).