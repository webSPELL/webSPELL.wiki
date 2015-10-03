# If you're a developer
## Dependencies
To get a clean development system you need some tools:
* install npm and composer
* run `npm install`
* run `sudo npm install -g bower`
* run `bower install`
* run `composer install`

## Working with git
If you are new to Git here is a [introduction to the general contribution workflow](https://guides.github.com/activities/contributing-to-open-source/#contributing).

Before you start working on a Bugfix, Feature, Enhancement, etc. you want to contribute to webSPELL please follow these steps first:
* [Fork this repository](https://github.com/webSPELL/webSPELL-4.2.3/fork) to your own GitHub Account
* check out the Master branch and pull the latest changes
* create a new branch, based on the Master branch and give it a descriptive name

Once you have created your own branch you can start working. When you are finished, [create a Pull Request](https://github.com/webSPELL/webSPELL-4.2.3/compare).

Repeat this steps for every contribution you want to make. If you push more commits in a branch, even though you already created a PR, the commits will end up in the PR until it has been merged, keep that mind.

## Code Quality / Working with Grunt
In order to increase the code quality we started adding some helpers to the repository. Your Code will need to pass certain tests - to see if they do you will need to 

* install [Grunt](http://gruntjs.com/getting-started#installing-the-cli)
  * Follow these steps [Working with an existing Grunt project](http://gruntjs.com/getting-started#working-with-an-existing-grunt-project). 
* install [Composer](https://getcomposer.org/doc/00-intro.md)
  * run `php composer.phar install` - this will install the dependencies

Now you can run the Command `grunt test` which will test the Code style and quality and will give you instructions how to improve/fix your Code. Only commit changes that pass all tests.