## In this help document you will learn:
* How to keep your local develop branch up to date
* How to create a branch
* The naming convention we will use for branches 
* How to commit using git
* How to make a pull request
* How to update your feature branch if the upstream code moves ahead

## Updating your development branch on your local fork

If there have been commits made to the main WCSim develop branch since you have forked your local copy, you will need to bring your local copy of develop up to date. 

* If you have not done so already, set the address for the upstream remote. To do this, type `git remote add upstream https://github.com/WCSim/WCSim.git`
* Make sure you are on your develop branch. To do this type: `git branch` and make sure you see ` * develop ` . If you are not on your develop branch, switch to the branch by typing `git checkout develop`. 
* To bring the code changes over to your local copy and then to merge the changes into your code, type: ` git pull upstream develop `.  
* Your local copy of develop is now up-to-date, but if you look at your forked copy of develop on GitHub, it will still be behind. This is because you haven't updated your origin. To do this, type: `git push origin`. Now your develop branch on GitHub should look up-to-date.  

## Making a branch in git

When we are working on the code, we will isolate our new work from our main code by making a branch. This will allow us to keep our main development branch unchanged, and will allow us to easily commit just the changes we want to make.

The naming convention for branches for code enhancements are feature/description. If the feature you are working on is in the issues section on GitHub, you can name your branch feature/issue#. If you are correcting a bug, your branch should be called bugfix/description or bugfix/issue#.  

To make a new branch on your local copy of your fork, go to the WCSim directory on your terminal and type: `git checkout -b <branchname> `  

Now if you type `git branch` you should see: ` * <branchname>`  

## Committing your code 

You can commit changes to your local copy as often as you want. To do this, type: `git commit -a -m "<commit_message>" ` These changes will not be visible on GitHub.  

When you feel that your code is ready to be added to the WCSim public development branch, make your branch visible on GitHub using the command: `git push origin <branchname> `  

## Make a pull request  

Pull requests allow others to review your changes to the code before it gets merged. To make a pull request, go to the website of your forked copy of WCSim. The address of this page should be something like: https://github.com/UserName/WCSim where UserName is your GitHub user name. If you have recently pushed a new branch to your fork, the option to make a pull request should be on this page.

![screen shot 2015-02-23 at 4 41 48 pm](https://cloud.githubusercontent.com/assets/1578443/6338179/f89f2620-bb7a-11e4-80b2-671fe4c4969b.png)  

If you do not see this option, select the ![screen shot 2015-02-23 at 3 06 53 pm](https://cloud.githubusercontent.com/assets/1578443/6336339/ec77051c-bb6f-11e4-9a50-ac06ba468a4c.png) tab on the right to go to the pull request screen.  

![screen shot 2015-02-23 at 3 24 36 pm](https://cloud.githubusercontent.com/assets/1578443/6336360/1fcad61e-bb70-11e4-9a4b-41ee9173c937.png)  

Click the ![screen shot 2015-02-23 at 3 25 15 pm](https://cloud.githubusercontent.com/assets/1578443/6336378/39bee02e-bb70-11e4-82df-e57bb915cd16.png) button on the top right to create a pull request. Make sure that your base fork is set to **WCSim/WCSim** and that your base is set to **develop**. Your head fork should be **UserName/WCSim** and your compare should be **branchname**. It should look something like this (note: if you see this message saying that your branch can't be automatically merged, see the section on what to do if [the upstream WCSim code moves ahead while I am working](https://github.com/WCSim/WCSim/wiki/How-to-manage-your-branches-and-make-a-pull-request#what-if-the-upstream-wcsim-code-moves-ahead-while-i-am-working)).

![screen shot 2015-02-23 at 4 45 54 pm](https://cloud.githubusercontent.com/assets/1578443/6338241/79ea700e-bb7b-11e4-89a0-b1622ea462e9.png)

Look through the changes to the code. Insertions are shown in green and deletions are shown in red. 

![screen shot 2015-02-23 at 4 53 30 pm](https://cloud.githubusercontent.com/assets/1578443/6338389/8795c0d6-bb7c-11e4-8c47-a6ca2ca9f75d.png)

When you are ready to submit your pull request, select the ![screen shot 2015-02-23 at 3 38 00 pm](https://cloud.githubusercontent.com/assets/1578443/6336642/f9c7ab5c-bb71-11e4-89af-59774d8a587f.png) button. 

## Review and discussion of the pull request  

Everyone involved in developing the WCSim code is now welcome to comment on your proposed change. People might have suggestions for how to improve your code, and you can implement these changes **without** submitting a new pull request. When the community is happy with the proposed code, it is merged into the development branch of WCSim by one of the WCSim administrators. 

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
* A good article on commands used to manage branches can be found [here](https://www.atlassian.com/git/tutorials/using-branches).
* The GitHub help article on making pull requests can be found [here](https://help.github.com/articles/using-pull-requests/).  
* The GitHub help article on keeping your fork synced can be found [here](https://help.github.com/articles/syncing-a-fork/).

