Introduction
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


Functions
===================
<h3>arcDatabase</h3>
<h4>Description</h4>
Return the database object pre-configured for accessing the Arc database.
<h4>Parameters</h4>
None
<h4>Usage</h4>
<code>arcDatabase()->getByID("1");</code>

<h3>arcGetPath</h3>
<h4>Description</h4>
Return root document path of Arc or the root web path depending on parameter.
<h4>Parameters</h4>
No parameter or false will return the root web path and true will return the root document path.
<h4>Usage</h4>
<code>echo arcGetPath(); or echo arcGetPath(true);</code>