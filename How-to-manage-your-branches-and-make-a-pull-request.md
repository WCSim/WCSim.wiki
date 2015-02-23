## In this help document you will learn:
* How to create a branch
* The naming convention we will use for branches 
* How to commit using git
* How to make a pull request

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

Click the ![screen shot 2015-02-23 at 3 25 15 pm](https://cloud.githubusercontent.com/assets/1578443/6336378/39bee02e-bb70-11e4-82df-e57bb915cd16.png) button on the top right to create a pull request. Make sure that your base fork is set to **WCSim/WCSim** and that your base is set to **develop**. Your head fork should be **UserName/WCSim** and your compare should be **branchname**. It should look something like this: 

![screen shot 2015-02-23 at 4 45 54 pm](https://cloud.githubusercontent.com/assets/1578443/6338241/79ea700e-bb7b-11e4-89a0-b1622ea462e9.png)

Look through the changes to the code. Insertions are shown in green and deletions are shown in red. 

![screen shot 2015-02-23 at 4 53 30 pm](https://cloud.githubusercontent.com/assets/1578443/6338389/8795c0d6-bb7c-11e4-8c47-a6ca2ca9f75d.png)

When you are ready to submit your pull request, select the ![screen shot 2015-02-23 at 3 38 00 pm](https://cloud.githubusercontent.com/assets/1578443/6336642/f9c7ab5c-bb71-11e4-89af-59774d8a587f.png) button. 

## Review and discussion of the pull request  

Everyone involved in developing the WCSim code is now welcome to comment on your proposed change. People might have suggestions for how to improve your code, and you can implement these changes **without** submitting a new pull request. When the community is happy with the proposed code, it is merged into the development branch of WCSim by one of the WCSim administrators. 

