# Invent N98-Magerun
## Information
- Version:  Alpha.0.1
- Release Date:  May 12, 2017

Invent is ment to speed up module development. This will NOT replace development. The goal is to be able to build all php file as boilerplate templates and build and manipulate exist xml structures to include or improve existing xml.

## Installation
The easiest method to install this extension is to create a directory if it doesn't already exist at 

    mkdir ~/.n98-magerun/modules

Then clone the plugin into that directory

    git clone https://github.com/wesleywmd/Invent.git ~/.nn98-magerun/modules/invent

For more in depth installation instruction and other method see the n98-magrun documentation for modules [here](https://github.com/netz98/n98-magerun/wiki/Modules).

## Commands
- exists - Checks by Module Name if the proper files already exist to be a module.
- create - Creates a new module.
- destroy - Deletes the etc/modules xml file and the proper module directory.
- acl:exists - Checks if the given acl path exists in the current Magento project.
- helper:audit - Displays Object information for a given helper that is in the current Magento project.
- helper:create - Creates a boilerplate Helper class file and registers your helpers in the config.xml file.
- model:audit - Displays Object information for a given model that is in the current Magento project.