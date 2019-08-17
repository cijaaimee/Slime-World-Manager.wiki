| Command | Description | Permission |
| ------------- | ------------- | ------------- |
| /swm help | Shows all the commands the user has access to | None |
| /swm version | Shows the plugin version | None |
| /swm goto <world> [player] | Teleports yourself or other into a world | swm.goto |
| /swm load <world> | Loads a world from the config file | swm.loadworld |
| /swm create <world> <data-source> | Creates an empty world and saves it | swm.createworld |
| /swm unload <world> | Unloads a world | swm.unloadworld |
| /swm unlock <world> [data-source] | Unlocks a world <ins>(should only be used when the automatic unlock fails)</ins> | swm.unloadworld |
| /swm list [slime] [page] | Lists all worlds. To only list slime worlds, use the 'slime' argument | swm.worldlist |
| /swm migrate <world> <new-data-source> | Migrates a world from a data source to another | swm.migrate |
| /swm delete <world> [data-source] | Deletes a world | swm.deleteworld |
| /swm import <path-to-world> <data-source> [new-world-name] | Converts a world into the SRF and stores it inside a desired data source | swm.importworld |
| /swm reload | Reloads the config file | swm.reload |

Note that arguments within <> are required, and the ones within [] are optional.

If you want to grant someone access to all the commands, use the permission 'swm.*'.