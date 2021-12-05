Starting with Version 1.1, StableApproach allows virtual airlines (**VAs**) to create their own aircraft profiles.
## Setup for VA members
If you don't have StableApproach installed yet, see here: [Installation](https://github.com/Clamb94/StableApproach/wiki/Installation)\
When you have StableApproach installed and running successfully:
1) In X-Plane, open `Plugins->StableApproach->Settings`
2) _General_ tab: You'll find a text box to enter your VAs GitHub repository name, like: `{va_username}/StableApproach`
3) `Apply + Save`, a green `OK` should appear next to the text box, indicating a successful connection
4) You can close the settings window, everything else is automatic
 
## Setup a new VA
In general, configuration files and aircraft profiles are stored and managed on GitHub, for StableApproach itself, but also for virtual airlines.

1) To register a VA to be used with StableApproach, please create a free GitHub account for your VA. I recommend selecting your VA name as a username, since your members have to enter this username into StableApproach.\
In this documentation, I'll use `{va_username}` as the GitHub username of your account.
2) After registering an account, you need to create a **FORK** from this GitHub **repository**. A _fork_ is basically a copy of a present repository.\
To create your own fork of the StableApproach config, simply press the `Fork` button on the top right of this page.
3) The site which opens is your fork, at the top right, it should show:\
`{va_username}/StableApproach` \
`forked from Clamb94/StableApproach`
4) Different VAs may support different features of StableApproach. Those features are defined in the plugin_version.json\
See below for explanation of this file

### plugin_version.json
As different VAs may support different StableApproach features, each VA can define it own settings within the `plugin_version.json` file within their own fork.
This file is loaded when StableApproach launches and is used to activate/deactive certain StableApproach features. It's parsed as pretty simple JSON and should be easy to edit. You, as an VA, can edit those values within the "va" section:

`report_server.enabled`: `false` or `true`. Disable or enable sending of landing reports to your VA server. See below what is required to set this up\
\
`aircraft_profiles.use_custom`: `false` or `true`. true = Uses the VAs aircraft profiles (if available) located in the `aircraftConfigs` folder in your fork. \
`aircraft_profiles.revert_to_default`: `false` or `true`. true = If there is no profile available for this aircraft in your `aircraftConfigs` folder, it will try downloading the "official" StableApproach profile for this aircraft

### VA aircraft profiles
//TODO

### Receive landing reports
StableApproach can send the generated report to any serer of your choice, allowing it to be integrated into your VAs management/reporting system. \
//TODO


