Introduction
============
Arc can install pre-packed modules by using the shipped installer. This module is only visible to site Administrators.

The installer expects a Zip archive containing the correct module layout and Sql(if required).


Make Up Of A Module
===================
Modules all have the same basic layout.
'''
{Arc module directory} >

                       {classes directory}

                          - dispatch.php (Processes AJAX callbacks)

                          - index.php (The default module file)

                          - info.php (Module and menu information)

                          {css directory} if the module contains custom CSS

                          {js directory} if the module contains custom JavaScript

                          {administration directory} if the module added administrative features
'''
  