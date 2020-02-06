### Updating from 0.x to 1.x

If you're using an 0.x version of the application, I advise manually deleting previously installed plugins (the .dll files that start with 'd3d') from your /bin(64)/ folder *before* updating to the latest version. You can leave anything present in the /addons/folder.

### First-time installation
If you already have installed addons that use plugins to load with the game (e.g. ArcDPS, GW2Radial, d912pxy), I would recommend deleting them before installing the Addon Manager for the first time. This is because the Addon Manager uses the [addon loader](https://github.com/gw2-addon-loader) to load plugins when launching the game, and the plugins get stored in separate folders, not in /bin(64)/. Because of this, any other plugins in /bin(64)/ won't work --- in theory, they shouldn't break anything else, but I'd remove them just in case.