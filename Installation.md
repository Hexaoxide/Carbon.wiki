## Choosing a configuration

Currently, Carbon supports two different setups:
1) Carbon is installed on one or more backends (but not the proxy)
   - For 2+ servers a messaging service is used to communicate (i.e. Redis), and external database storage must be used
2) Carbon is installed on Velocity (but not the backends)
   - Currently, only single-proxy setups are supported (multi-proxy support is planned)

Each setup has its pros and cons, but in general, option 1/installed on all backends is more fully featured and should be preferred when possible.

## Installation

To install Carbon, all you need to do is drop the plugin into your server's `plugins` (or `mods`) folder, and start the server. The rest of the file creation will be handled by the plugin the first time you start it. 

## Setup

Setting up Carbon is fairly simple. For the basics, you go into the [configuration file](Basic-Configuration) and edit the default settings to have the attributes you desire it to have. Then you edit the [default channel](Channel-Configuration) the way you'd like, and add however many more channels you want. Finally, you set up [Permissions](Permissions) so that your users can use the plugin as needed.

Most of the settings in the default configuration are intended as examples, and it is encouraged that you modify them in order to achieve your desired chat format. [Contexts](Contexts), which are options included in the config, are disabled by default, though they can be also easily be modified to match your desired specifications.

## Requirements

For Carbon to start up, you need LuckPerms. This is in order to retrieve groups, prefixes, and other essential formatting from a competent permissions plugin ([See Luckperms](https://luckperms.net)).

When installing it on Velocity on wanting to support 1.19.1+ Clients you need to install [SignedVelocity](https://modrinth.com/plugin/signedvelocity) on the Proxy and all Backend Servers. 

## Compatibility

- Paper 1.21.1+
- Fabric 1.21.1
- Velocity 3.4.0-SNAPSHOT+
- ~~Sponge API 11 (1.20.1)~~

*Sponge module is awaiting updates.*