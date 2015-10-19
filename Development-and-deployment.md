### Development and deployment

This is a step-by-step guide about how to create a local instance of the project, and how to develop and deploy it to the main server [found at newshub.webfactional.com](newshub.webfactional.com)

It doesn't matter if you are only working on front-end or only on back-end, it is still advised to install a local instance of the whole project containing both back- and front-end.

---

#### Setting up a python virtualenvironment

It is common sense to set up a virtualenvironment when workin with python, so that the packages installed for this project don't crash with other packages (which may have different releases). Installing virtualenvironment using `virtualenvwrapper` is quite straightforward, just follow the guide [found on this website](https://virtualenvwrapper.readthedocs.org/en/latest/)

Once you have installed virtualenvwrapper, activate one, so that all dependencies from now on will be installed there. Also, don't forget to start it up every time you start developing.

---

### Before the development

#### Cloning repositories

All of the members have read access to all of the repositories found under CUNewsHub organization. 

**First step**: create a new directory somewhere in your directory structure. Go into your directory in a terminal and clone the three repositories by the commands:
 
`git clone git@github.com:CUNewsHub/front-end.git`

`git clone git@github.com:CUNewsHub/back-end.git`

`git clone git@github.com:CUNewsHub/developer.git`

**IMPORTANT**: you need to have a ssh-key set up for your account to be able to clone the above repositories. To set up a ssh-key [visit this tutorial](https://help.github.com/articles/generating-ssh-keys/)

**Second step**: Now, you need to install the dependencies of the project. To do so, `cd` into `developer` and type the following command into the terminal: `pip install -r dependencies.txt`. ***Don't forget to switch on the virtualenvironment before running this command.***

#### Capistrano

Capistrano is a automated deployment tool, which we will be using to deploy the project to the webfaction server. It's written in ruby, but its fully compatible to deploy any project, written in any language.
More info [here](http://capistranorb.com/).

#### Installing Capistrano

You can install capistrano using the command `gem install capistrano`. You might need to use `sudo gem install capistrano` as the installation directory might have root privileges. 

In case you have ruby 1.9 or lower (which is the usual case), you first need to install net-ssh 2.9 using the command `gem install net-ssh -v 2.9`. Again, you might need to use `sudo`

---

### Development process

The following list shows how the development process should be done:

1.  Create some changes to any repositories locally.
2.  Test whether the changes made work as they supposed to.
3.  Push the changes onto GitHub.
4.  Run the deployment commands:
    * Go `cd` into `developer`
    * Run `cap fe-staging deploy` in order to deploy the current master branch of front-end repo to newshub.webfactional.com
    * Run `cap be-staging deploy` in order to deploy the current master branch of back-end repo to newshub.webfactional.com
5.  Test the changes on the online server
6.  Deploy the changes to the production server

**Notes**: 
-  There is no production server set up yet, as we are really early in the project.
-  Using the automated deployment commands, are only set up to deploy the master branches of each repository. Each time a change is proposed, a new branch should be created, and once the change is done, a pull-request should be made. This way, it is ensured that the master branch stays 'clean' in other words with lower probability of containing bugs.

