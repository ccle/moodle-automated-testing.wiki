## Setting up Behat for Windows 7+

These instructions were created for Windows 7, but it's highly likely that everything applies to Windows 8.  To get started, you'll need to get a pre-packaged version of [Moodle 2.5+ with XAMPP](http://download.moodle.org/windows).  This contains a zip file with everything you need to get Moodle 2.5 running.  After you extract the file you can run the `Start Moodle.exe` file and that will load everything you need.  

## Installing Git

You will also need [git for Windows](http://git-scm.com/downloads).  You will need this to clone our UCLA repo, but also to install Git Bash, a command line environment that we'll use to run the behat scripts and selenium server.  When you install make sure to enable the 'Git Bash in context menu' option.  This will let you 'right-click' on any folder and start Git Bash in that context.  Also allow Git Bash to be added to your Windows Path.

### Configuring your server 

You will now need to get your hands a little dirty.  We'll be changing the the document root of the apache server so that we can load our custom version of Moodle.  in your `server` folder find the following file: `apache/conf/httpd.conf`.  You will have to edit this file in two locations to change the document root so that we point to a folder called `www` instead of `moodle`.

```sh
# DocumentRoot "C:/Users/PathTo/MoodleWindowsInstaller-latest-25/server/moodle"
DocumentRoot "C:/Users/PathTo/MoodleWindowsInstaller-latest-25/server/www"

# And also change
# <Directory "C:/Users/PathTo/MoodleWindowsInstaller-latest-25/server/moodle">
<Directory "C:/Users/PathTo/MoodleWindowsInstaller-latest-25/server/www">
```

This assumes that you have a folder `www` inside the `server` folder.  Save the changes and restart the server.  If you go to `localhost`, you will see a blank page instead of the pre-loaded vanilla Moodle.

### Setting up 

### Selenium server

Get the [standalone Selenium server](http://www.seleniumhq.org/download/).  This requires you to have Java on your system.  If you've installed Git Bash, you'll be able to run the server like so (assuming  you open Git Bash in the folder containing the jar file):

```bash
java -jar selenium-server-standalone-2.37.0.jar
```

