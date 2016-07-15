## Setting up Behat environment for Ubuntu

In order to run the Moodle Behat scripts, you will need to set up a full LAMP stack in Ubuntu.  This will mostly be about running a few commands and changing some permissions.

### LAMP stack

You will need Apache + MySQL + PHP.  Some of these may already exist on your system, you can usually check with a `-v` param, example: `php -v`.  If you get an error, then you'll need to install it.

```sh
sudo apt-get install apache2 mysql-common mysql-server php5 phpmyadmin libapache2-mod-php5 php5-mcrypt
```

During the install process you will be asked to set up passwords for your `mysql` root user.  This password will be required by `phpmyadmin` during its install process.  You will also need it to access your server. If you need to reset your `mysql` root user password, please read: https://dev.mysql.com/doc/refman/5.5/en/resetting-permissions.html

This will install most of the dependencies.  Moodle might require some extra PHP modules which can usually be installed by running `sudo apt-get install php-module-name`.

### Download & Run Selenium

On the [Selenium downloads](http://docs.seleniumhq.org/download/) page, download Selenium Server. In a separate terminal, navigate to your Downloads folder and run `java -jar <selenium jar download>` to start Selenium. Selenium must be running when you want to run Behat tests.

### Permissions

Apache will set its document root folder in `/var/www`, so we'll set up a soft link so that you can keep the Moodle project in your home folder.

```sh
cd ~/Projects
git clone git@github.com:ucla/moodle.git behat-ccle
cd behat-ccle
git submodule init && git submodule update 
sudo mkdir /opt
cd /opt
sudo mkdir moodledata
sudo chmod 777 moodledata
sudo chown www-data:www-data moodledata
```

This creates the moodledata directory and makes the `www-data` user the owner.  This will let Apache write to that folder later.

Now that you have a site in your home folder, you'll need to let Apache access it.  You do this by creating creating a soft link in the `/var/www folder` to your `behat-ccle` folder:

```sh
cd /var/www
sudo ln -s /home/alfonso/Projects/behat-ccle/
```
### Apache config

Edit your Apache config file with `vim /etc/apache2/apache2.conf`. Find the part of the file that contains `<Directory /file/path>` tags and add the following:

```
<Directory /path/to/your/moodle/directory>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
```
At the very end of the `apache2.conf` file, add the line `Alias /ccle /path/to/your/moodle/directory`. The path to your moodle directory will likely look something like `/home/yourname/Projects/behat-ccle`.

Restart Apache with `sudo service apache2 restart`. You may see the error `AH00558: apache2: Could not reliably determine the server's fully qualified domain name...`, but this is just a warning. As long as you receive an [OK] message, you will now be able to access this site on `http://localhost/ccle`.

### Behat config

In your `~/Projects/behat-ccle` folder, run `ln -s local/ucla/config/shared_behat_moodle-config.php config.php` to link the two files.

You will need to add the following configs to your `config_private.php`:

```sh
$CFG->behat_wwwroot = 'http://127.0.0.1/ccle';
$CFG->behat_prefix = 'bht_';
$CFG->behat_dataroot = '/opt/moodledata/behat';
```

### Setting up Moodle

You will need to set up a database and config file.  I've found it easier to simply import a pre-loaded database dump than to have Moodle go through the install process.  Here is a fine specimen: https://test.ccle.ucla.edu/vagrant/new_moodle_instance.sql

That Moodle sql dump requires that your Moodle `config_private.php` file contains this salt `$CFG->passwordsaltmain = 'a_very_long_salt_string';`.  The file should also contain `$CFG->wwwroot = 'http://localhost/ccle'`.  Your config should look something like:

```php
$CFG->wwwroot   = 'http://localhost/ccle';
$CFG->dataroot  = '/opt/moodledata';
$CFG->admin     = 'admin';
$CFG->directorypermissions = 0777;
$CFG->passwordsaltmain = 'a_very_long_salt_string';
```

### Installing composer

To install composer, do the following:

```sh
cd ~/Projects/behat-ccle
curl -sS http://getcomposer.org/installer | php
```

That's it!  Now switch Moodle to acceptance testing mode by running the following.  If this is the first time you run it, Composer will install all the dependencies required.

```sh
php admin/tool/behat/cli/init.php
...
...
Acceptance tests environment enabled, to run the tests use:
 vendor/bin/behat --config /opt/moodledata/behat/behat/behat.yml
```

If you run into problems, try restarting the Apache server `sudo service apache2 restart`. Also be sure that Selenium is running.

### Troubleshooting
If you see error messages that say "This is not a behat site!" try running 
```sh
php admin/tool/behat/cli/util.php --drop
```
and then running the init step again.

If FireFox and Selenium are not running, you might have incompatible versions. As of this writing, a known working combination would be: Selenium 2.47.1 and FireFox 40.0.

It is a good idea to turn off autoupdating for FireFox.  
1. Select the Menu button in the upper-right corner, then choose “Options“.  
2. Select “Advanced“.  
3. Choose the “Update” tab.  
4. Select "Never check for updates"  

You might need to revert to an older version of FireFox: https://ftp.mozilla.org/pub/firefox/releases/

### Downgrading Firefox
You will need to download the FireFox 40.0 tarball into the /tmp folder and extract it to the /opt folder. After extracting the tarball, the FireFox executable will be located in the /opt/firefox directory. 
```sh
wget https://ftp.mozilla.org/pub/firefox/releases/40.0/linux-x86_64/en-US/firefox-40.0.tar.bz2 -P /tmp
sudo tar -xjf /tmp/firefox-40.0.tar.bz2 -C /opt
```
In order for Selenium to find the FireFox executable, you will need to create a symbolic link in the /usr/bin directory to the new FireFox executable. 
```sh
sudo ln -s /opt/firefox/firefox /usr/bin/firefox
```
Optionally, if you would like the FireFox icon to show up in the Launcher, you will need to download the FireFox icon and a corresponding .desktop file.
```sh
sudo wget http://people.mozilla.org/~faaborg/files/shiretoko/firefoxIcon/firefox-512-noshadow.png -O /opt/firefox/icons/firefox-esr-icon.png 
sudo wget https://www.dropbox.com/s/0bpbe3wsruixmlx/firefox-esr.desktop -O /usr/share/applications/firefox-esr.desktop 
```
Then turn off automatic updates: https://support.mozilla.org/en-US/kb/update-firefox-latest-version#Configuring_update_options