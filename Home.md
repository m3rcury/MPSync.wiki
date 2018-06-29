# Description

MPSync is a new process plugin that allows you to synchronize ALL your MediaPortal databases as well as thumbs from one main client onto a central location and then have any other client synchronize its database from this central location. Synchronization is done at record level and there is no copying of whole databases. This plugin caters also for thumbs synchronizations.

[Like the application and is it useful for you? Help support the development and ![](https://www.paypal.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=7MDF77KKTGKAJ&lc=MT&item_name=MPSync%20support&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted)


# Setting Up

The plugin settings are rather simple as can be seen from the below screenshot.

![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(1)%20MPSync_settings.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(10)%20MPSync_Configuration.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(2)%20MPSync_database_paths.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(3)%20MPSync_database_advanced_settings.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(4)%20MPSync_database_other.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(5)%20MPSync_database_watched_status.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(6)%20MPSync_folder_list.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(7)%20MPSync_thumbs_paths.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(8)%20MPSync_thumbs_advanced_settings.jpg)
![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/(9)%20MPSync_status.jpg)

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

![](https://raw.githubusercontent.com/m3rcury/MPSync/master/Wiki/screens/Suggested%20setup.jpg)