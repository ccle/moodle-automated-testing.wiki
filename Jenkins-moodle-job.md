Creating a Moodle job in Jenkins
================================

Jenkins works by running user created jobs.  There are lots of ways to configure jobs, but the main focus

## Adding a Moodle job

Still figuring this out, but some necessary steps:

* Create job configured for git repo
* Schedule a build
  * this will pull in the repo for the first time into the workspace
  * go to the workspace and do a `git submodule init && git submodule update`
* Set up for development
  * install composer
  * set up phpunit
  * set up behat