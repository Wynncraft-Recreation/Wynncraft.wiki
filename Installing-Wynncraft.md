## Running The Wynncraft Plugin
Before continuing, be sure to check out the prerequisites of the plugin. This contains information on the supported databases and the server infrastructure requirements themselves. Now that you've got your server up and running and accepted the Minecraft EULA, you can find the steps to installation and setup below:

1. If your PaperMC server is currently running, please gracefully shut down your server via the stop command or using the `CTRL + C` shortcut.
2. Download Wynncraft either from the [SpigotMC resource page](https://www.spigotmc.org/resources/wynncraft.122402/) or the [Hangar resource](https://hangar.papermc.io/GucciFox/Wynncraft) directly. Be sure to download the latest version to get the most stable and up-to-date fixes.
3. Place the downloaded plugin JAR into your servers `plugins` folder and restart your server if it is running, or start your server.
4. Upon the initial plugin startup, populate the values accordingly in the `config.yml` file in the `plugins/Wynncraft` folder. Most values will have default values that aim to conform with the Wynncraft SDK, but in the case you aren't using the SDK, please populate the values.
   - Note: Your migrations and Wynncraft database information CAN be the same, but it is suggested to create a separate database.
   - All values are documented with comments
5. Restart your server. This will use the new configuration values and initialize the plugin with the proper models and migrations. Additionally, this will do the configuration of the database tables and databases.

## Not Sure What To Do?
Please see the other pages in this wiki for more information on the capabilities and features of the plugin.

