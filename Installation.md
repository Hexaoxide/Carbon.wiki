# Installation

To install Carbon, all you need to do is drop the plugin into your server's `plugins` folder, and start the server. The rest of the file creation will be handled by the plugin the first time you start it. 

## Setup

Setting up Carbon is fairly simple. For the basics, you go into the [configuration folder](Basic-Configuration) and edit the default channel settings to have the attributes you desire it to have. This includes a set of system messages that appear when the default channel is interacted with, the formats for groups named `default` and `staff`, and several context options, all of which apply by default to any channel you create. To override these, simply **add the settings in another channel name below and within that channel, those added settings will apply.**

Most of the settings in the default configuration are intended as examples, and it is encouraged that you modify them in order to achieve your desired chat format. [Contexts](Contexts), which are options included in the config, are disabled by default, though they can be also easily be modified to match your desired specifications.

## Requirements

For Carbon to start up, you need LuckPerms. This is in order to retrieve groups, prefixes, and other essential formatting from a competent permissions plugin ([See Luckperms](https://github.com/lucko/LuckPerms)).

## Compatibility

So far, this plugin is only tested on Spigot and Paper 1.18.1. Even so, no versions/server softwares are guaranteed to work, though they may and probably will.