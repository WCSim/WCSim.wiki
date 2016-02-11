Are you new to GitHub and/or WCSim? Then this is the tutorial for you!

## In this tutorial you will learn
* How to get a GitHub account and how to set up git
* How to fork and clone your own copy of WCSim
* How to compile WCSim 

## Setting up GitHub and Git  

### Sign up for an account on GitHub  
* Go to http://github.com
* Fill in the username, email, and password fields
* Click Sign up for GitHub  

![screen shot 2015-02-12 at 10 39 38 am](https://cloud.githubusercontent.com/assets/1578443/6170589/98d34774-b2a3-11e4-87cf-c48fa497ffba.png)

### Log on to GitHub to see your home page 

![screen shot 2015-02-12 at 10 41 17 am](https://cloud.githubusercontent.com/assets/1578443/6170604/b4c07696-b2a3-11e4-80ac-0dceff5c6e16.png)

### Click on the "Set up Git" box in the GitHub bootcamp section.    

![screen shot 2015-02-12 at 10 41 54 am](https://cloud.githubusercontent.com/assets/1578443/6170618/ca8b6814-b2a3-11e4-94f1-52ccb1dfcb53.png)

### Do the four steps under the Setting up Git heading  

* Download and install Git (probably unnecessary unless you are using your personal computer)
* Set your username and email using git config  

![screen shot 2015-02-12 at 10 42 41 am](https://cloud.githubusercontent.com/assets/1578443/6170630/e30e89de-b2a3-11e4-8ea2-99487eb27f4a.png)  

### Optional: Set up ssh keys or cache your GitHub password   

* If you want to clone with https (recommended) you don’t have to do this step. You can cache your password if you like, but otherwise you will just need to enter your password when you push your code to GitHub.  
* If you want to clone git using ssh, you must follow the steps to generate the ssh keys. 

![screen shot 2015-02-12 at 10 43 30 am](https://cloud.githubusercontent.com/assets/1578443/6170646/037bfa1c-b2a4-11e4-9bae-d3d5a6509640.png)

## Fork a copy of the WCSim code  

Go to the [main page](https://github.com/WCSim/WCSim) for the WCSim code. By default, this should show you the code contained in the development branch. 

* To fork a copy of the code, click the ![screen shot 2015-02-12 at 11 51 26 am](https://cloud.githubusercontent.com/assets/1578443/6172248/8b22e8e6-b2ad-11e4-833e-5fd5724a2574.png) button in the top right corner of the page. **You must fork the code in order to contribute to the development of WCSim.**  

### A note on using HTTPS vs. SSH  

Using https is the method with the quickest start up since you don't have to generate ssh keys. Older versions of git, however, may not support pushing using the https link provided on your fork's page. If you encounter this problem you can fix it by typing `git remote set-url origin https://USERNAME@github.com/USERNAME/WCSim.git `. You also must make sure you are connected in a way that allows a password prompt to pop up (or that you set up password caching). Sound like too much work? Use the ssh method instead (don't forget to set up your [ssh keys](https://help.github.com/articles/generating-ssh-keys/)). 

### Clone your fork to your computer  

You now have a forked copy of WCSim. In order to work with the code, you will need to clone a copy of your fork on to your computer. Here I will show the https link for cloning. If you are using the ssh method, click the ssh clone URL rather than the HTTPS one. 

* Go to the repository page for your fork, if you are not there already. The URL for this page should be https://github.com/USERNAME/WCSim, with your username substituted for USERNAME. 
* To clone a copy of your fork, copy the HTTPS clone URL from the panel on the right.  

![screen shot 2015-02-12 at 11 12 20 am](https://cloud.githubusercontent.com/assets/1578443/6171305/1560ab7a-b2a8-11e4-93d9-46fff6057bf6.png)  

* In your terminal, type `git clone` and paste the HTTPS clone URL. 

![screen shot 2015-02-12 at 11 19 22 am](https://cloud.githubusercontent.com/assets/1578443/6171493/0a4d5840-b2a9-11e4-97da-c004b0a00b35.png)  

## Compile your forked copy of WCSim  

WCSim requires ROOT and GEANT to be installed on your system. As of v1.2.0, WCSim is known to work with the gcc4.3 compiler and with GEANT 4.9.4.p01.  

* Check that your Geant paths are correctly set. See the document on [how to set up your Geant environment variables for WCSim](https://github.com/WCSim/WCSim/wiki/How-to-set-up-your-Geant-environment-variables-for-WCSim).
* In your terminal, go to the WCSim directory
* type: `make clean`, then `make rootcint`, then `make`.

![screen shot 2015-02-12 at 11 27 39 am](https://cloud.githubusercontent.com/assets/1578443/6171698/30adfbf6-b2aa-11e4-8ea2-a655a21dadf6.png)  

## Set your upstream remote  

You will need to set a remote to point to the main version of WCSim. This will be used when you need to merge changes made by other developers on main development branch to your local copy of the development branch (this process is more clearly described in the help document on [how to keep your branches up to date](https://github.com/WCSim/WCSim/wiki/How-to-Keep-your-Branches-Up-to-Date) ).  

To set the address of the upstream remote, type `git remote add upstream https://github.com/WCSim/WCSim.git`. To check that the remote has been set correctly, type `git remote -v`. You should see that your origin is set to your cloned version of WCSim and that your upstream is set to https://github.com/WCSim/WCSim.git. The exact address of your origin might be different depending on if you used the ssh or https method for cloning, but when you type `git remote -v` it should look something like this:
```
origin	git@github.com:USERNAME/WCSim.git (fetch)
origin	git@github.com:USERNAME/WCSim.git (push)
upstream	https://github.com/WCSim/WCSim.git (fetch)
upstream	https://github.com/WCSim/WCSim.git (push)
```  

## Test that your code is working  

To test that WCSim is working, try running one of the test macros. We will run WCSim.mac, which runs 10 electrons with 500 MeV of energy in the Super-Kamiokande detector.  

* type: `./bin/Linux-g++/WCSim WCSim.mac`

### You now have a working copy of WCSim! 

## Other things to try

### Exploring the WCSim page  

Go to the [organization page](https://github.com/WCSim) for WCSim. You will see two entries: WCSim and WCSim-Documentation. WCSim is where the code is located, while WCSim-Documentation contains the raw LaTeX file for the documentation. 
* Click on WCSim to get to the main code page. 
* Click the ![screen shot 2015-02-12 at 11 41 58 am](https://cloud.githubusercontent.com/assets/1578443/6172006/35e4ecf4-b2ac-11e4-8dde-b9d7e9177850.png)
 button on the top right of the page to get emails about changes to the code. 
* Click the ![screen shot 2015-02-12 at 11 58 16 am](https://cloud.githubusercontent.com/assets/1578443/6172382/70e44d34-b2ae-11e4-90b5-da8ea27f9cc1.png) button on the right hand panel of the page. This is where we put ongoing development ideas for the code. 
* The ![screen shot 2015-02-12 at 11 58 57 am](https://cloud.githubusercontent.com/assets/1578443/6172399/8a1d9cec-b2ae-11e4-9c93-24c942ce0671.png) button, also on the right hand panel of the page, provides a fun visualization of the statistics on WCSim development. 
* Try browsing through the WCSim code from the repository page. 

### Want to start playing around with the WCSim code? 
Try out the tutorials on [how to add your own photosensor ](https://github.com/WCSim/WCSim/wiki/Tutorial:-How-to-add-your-own-photdetector) or [how to make your own detector](https://github.com/WCSim/WCSim/wiki/Tutorial:-How-to-make-your-own-detector). Ready to make a code change and submit a pull request? Check out the help page on [how to manage your branches and make a pull request](https://github.com/WCSim/WCSim/wiki/How-to-manage-your-branches-and-make-a-pull-request).
