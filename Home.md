Welcome to the Arc wiki!

Here you can find some of the information needed for installing and using Arc.

Requirements
============
 - Any web server supporting URL Rewrites (Apache recommended)
 - PHP5+
 - MySQL

Installation
============
1. Place all files on your server, in the root directory of your wbsite.
2. Import the provided sql/arc.sql file into your database.
3. Modify the config.php.dist file changing the database settings and any other information required.
4. Rename the config.php.dist to config.php.

Default username/password
=========================
Username: 'user@localhost'

Password: 'password'

.htaccess Note
=============
You will need to modify the the final line of the .htaccess file if you are using a subdirectory.

This is only required if you have not installed Arc in the root of your site.

Original line: 'RewriteRule ^(.*)$ /index.php?url=$1 [L,QSA]'

Change: 'RewriteRule ^(.*)$ /mydirectory/index.php?url=$1 [L,QSA]'

Where 'mydirectory' is the subdirectory you have place Arc. You will also need to specify the subdirectory in the config file.

Creating Modules
================
For steps on how to create modules, see [Creating Modules](https://github.com/DeltaWolf7/Arc/wiki/Creating-Modules)