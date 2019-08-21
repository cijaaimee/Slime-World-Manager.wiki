# General commands

## /swm help
Permission required: none.
Usage: `/swm help`.
Description: shows the plugin's help page, containing only the commands you have access to.

## /swm version
Permission required: none.
Usage: `/swm version`.
Description: shows the plugin version.

## /swm goto
Permission required: `swm.goto`
Usage: `/swm goto <world> [player]`
Description: Teleports yourself to a world. If you want to teleport someone else, you can specify it by using the _player_ argument. **Note that this command also works for traditional worlds, not just SRF worlds.**

# World Listing commands

## /swm list
Permission required: `swm.worldlist`
Usage: `/swm list [slime] [page]`
Description: Lists all worlds, including loaded non-SRF worlds. If you use the `slime` argument, only SRF worlds will be shown.

## /swm dslist
Permission required: `swm.dslist`
Usage: `/swm list <data-source> [page]`
Description: Lists all worlds contained inside a specified data source. Note that this commands doesn't just list the worlds that are inside the config file, but every world inside the data source.

# World Creation and Loading commands

## /swm import
Permission required: `swm.importworld`
Usage: `/swm import <path-to-world> <data-source> [new-world-name]`
Description: Converts a world into the SRF and stores it inside the provided data source. You can check out [this page](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Converting-traditional-worlds-into-the-SRF) for more information on how to use this command.

## /swm load
Permission required: `swm.loadworld`
Usage: `/swm load <world>`
Description: Loads a world from the config file. Note that after converting a world to the SRF world, you have to configure it. More on that [here](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Configuring-worlds).

## /swm load-template
Permission required: `swm.loadworld.template`
Usage: `/swm load-template <template-world> <world>`
Description: Creates a clone of the provided template world. This can be used to create many copies of the same world. **Note that all the clones created are temporary, as they will never be actually stored anywhere, and will be lost once the server is shut down.**

## /swm create
Permission required: `swm.createworld`
Usage: `/swm create <world> <data-source>`
Description: Creates an empty world and stores it in the provided data source. This command will also automatically save the world in the config file.

## /swm unload
Permission required: `swm.unloadworld`
Usage: `/swm unload <world>`
Description: Unloads a world from the server. **Note that this command also works for traditional worlds, not just SRF worlds.**

When loading a world without read-only mode enabled, SWM locks the world so no other server can load it at the same time, to prevent world corruption. However, if the server crashes, there is a possibility that this lock is never deleted.

**Note that you must only use this command when SWM tells you to, and your world might get corrupted if otherwise.** To make sure you are not doing this by mistake, you'll have to type the command twice.

# World Management commands

## /swm migrate
Permission required: `swm.migrate`
Usage: `/swm migrate <world> <new-data-source>`
Description: Transfers a world from the current data source it's stored in to the specified.

## /swm unlock
Permission required: `swm.unlockworld`
Usage: `/swm unlock <world> [data-source]`
Description: Removes the lock from a world, so it can be accessed without read-only mode.

## /swm delete
Permission required: `swm.deleteworld`
Usage: `/swm delete <world> [data-source]`
Description: Completely deletes a world. If a data source is not provided, the one specified in the config file will be used. **Note that this action is permanent, and there's no way to go back once the world is deleted.** To make sure you are not doing this by mistake, you'll have to type the command twice.

Note that arguments within <> are required, and the ones within [] are optional.

If you want to grant someone access to all the commands, use the permission 'swm.*'.