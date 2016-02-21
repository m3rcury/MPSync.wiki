# Description

MPSync is a new process plugin that allows you to synchronize ALL your MediaPortal databases as well as thumbs from one main client onto a central location and then have any other client synchronize its database from this central location. Synchronization is done at record level and there is no copying of whole databases. This plugin caters also for thumbs synchronizations.

Like the application and is it useful for you? Help support the development and 

## Setting Up

The plugin settings are rather simple as can be seen from the below screenshot.

![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(1)%20MPSync_settings.jpg)
![](MPSync/Wiki/screens/(1) MPSync_settings.jpg)
![](MPSync/Wiki/screens/(2) MPSync_database_paths.jpg)
![](MPSync/Wiki/screens/(3) MPSync_database_advanced_settings.jpg)
![](MPSync/Wiki/screens/(4) MPSync_database_other.jpg)
![](MPSync/Wiki/screens/(5) MPSync_database_watched_status.jpg)
![](MPSync/Wiki/screens/(6) MPSync_folder_list.jpg)
![](MPSync/Wiki/screens/(7) MPSync_thumbs_paths.jpg)
![](MPSync/Wiki/screens/(8) MPSync_thumbs_advanced_settings.jpg)
![](MPSync/Wiki/screens/(9) MPSync_status.jpg)

The settings will vary depending on the role of the client you are running the plugin on. Let us take the settings on the Master client.

## Master Setup

The client DB path should be the path where the local Mediaportal databases are located on the client.
The server DB path should be the path where the centralized databases are located.
Synchronization direction should be as in the picture, i.e. from client to server.
Synchronization mode, should be "Propagate both additions and deletions".

## Client Setup

The client DB path should be the path were the local Mediaportal databases are located on the client.
The server DB path should be the path where the centralized databases are located.
Synchronization direction should be from server to client.
Synchronization mode, should be "Propagate both additions and deletions".
Same can be done for the thumbs setup.

## Other options available are:

Synchronization direction can be set to be: 1. from source to target 1. from target to source

For these two options above, the mode can be: 1. Propagate both additions and deletions 1. Propagate additions only 1. Propagate deletions only

## Recommendation

When setting up for the first time, it is suggested that you backup your databases just in case you set it up incorrectly resulting in data loss.

## Suggested Setup

http://cdbsync-plugin.googlecode.com/svn/wiki/screens/Suggested%20setup.jpg