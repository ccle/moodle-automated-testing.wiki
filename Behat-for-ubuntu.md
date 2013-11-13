## Setting up Behat environment for Ubuntu 12.04

In order to run the Moodle Behat scripts, you will need to set up a full LAMP stack in Ubuntu.  This will mostly be about running a few commands and changing some permissions.

### LAMP stack

You will need Apache + MySQL + PHP.  Some of these may already exist on your system, you can usually check with a `-v` param, example: `php -v`.  If you get an error, then you'll need to install it.

```sh
sudo apt-get install apache2 mysql-common php5 phpmyadmin
```

During the install process you will be asked to set up passwords for your `mysql` root user.  This password will be required by `phpmyadmin` during its install process.  You will also need it to access your server.

This will install most of the dependencies.  Moodle might require some extra PHP modules which can usually be installed by running `sudo apt-get install php-module-name`.

### Permissions

Apache will set its document root folder in `/var/www`.  You will not normally be able to write to this directory, so we'll set up an Apache alias so that you can keep the Moodle project in your home folder.  Let's start by making a folder where you'll clone the Moodle project.

```sh
cd ~
mkdir sites
cd sites
git clone git@github.com:ucla/moodle.git
mkdir moodledata
chmod 777 moodledata
sudo chown www-data:www-data moodledata
```

This creates a `sites` directory and clones the Moodle project and also creates the moodledata directory and makes the `www-data` user the owner.  This will let Apache write to that folder later.

### Apache.conf

Now that you have a site in your home folder, you'll need to let Apache access it.  You do this by creating an alias in the `apache2.conf` file.  This will be located in `/etc/apache2/apache2.conf`.  Make the following addition at the end of that file:

```bash
Alias /moodle /home/alfonso/sites/moodle
```

Note that there are NO slashes at the end of those paths.  Also note that your home folder will likely have a different name.  After you save the file, restart Apache with `sudo service apache2 restart`.  You will now be able to access this site on `localhost/moodle`.