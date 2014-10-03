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

.htaccess note
=============
You will need to modify the the final line of the .htaccess file if you are using a subdirectory.

This is only required if you have not installed Arc in the root of your site.

Original line: 'RewriteRule ^(.*)$ /index.php?url=$1 [L,QSA]'

Change: 'RewriteRule ^(.*)$ /mydirectory/index.php?url=$1 [L,QSA]'

Where 'mydirectory' is the subdirectory you have place Arc. You will also need to specify the subdirectory in the config file.

Module introduction
============
Arc can install pre-packed modules by using the shipped installer. This module is only visible to site Administrators.<br />
The installer expects a Zip archive containing the correct module layout and Sql (if required).


Make up of a module
===================
Modules all have the same basic layout.<br />
{folder name} designates a directory and - designates a file.<br /><br />
{Arc module directory} -><br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{classes} -><br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- dispatch.php (Processes AJAX callbacks)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- index.php (The default module file)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- info.php (Module and menu information)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{css} -> (if the module contains custom CSS)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{js} -> (if the module contains custom JavaScript)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{administration} -> (if the module has administrative features)<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{sql} -> (directory used during installation of the module)          
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- install.sql (File used during installation for setting up the database)