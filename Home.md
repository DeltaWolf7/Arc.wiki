Welcome to the Arc wiki!

Here you can find some of the information needed for installing an using the Arc framework.

Requirements
============
 - Any web server supporting URL Rewrites (Apache recommended)
 - PHP5+
 - MySQL

Installation
============
1. Place all the files on your server in the directory of your wbsite.
2. Import the provided sql/arc.sql file into your MySQL database.
3. Modify the config.php.dist file, change the database settings and any other information required.
4. Rename the config.php.dist to config.php.

Default username/password
=========================
Username: 'user@localhost'

Password: 'password'

.htaccess Note
=============
You will need to modify the the final line of the .htaccess file if your using subdirectories.

This is only required if you have not installed Arc in the root of your site.

Original line: 'RewriteRule ^(.*)$ /index.php?url=$1 [L,QSA]'

Change: 'RewriteRule ^(.*)$ /mydirectory/index.php?url=$1 [L,QSA]'

Creating Modules
================
For steps on how to create modules, see [Creating Modules](https://github.com/DeltaWolf7/Arc/wiki/Creating-Modules)