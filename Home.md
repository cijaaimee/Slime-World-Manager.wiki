# Welcome to the Slime World Manager wiki!

Thank you for choosing SWM. If you have a question, check out the FAQ section!

## Getting started
* [Installing Slime World Manager](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Installing-Slime-World-Manager)
* [Using Slime World Manager](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Using-Slime-World-Manager)
* [Commands and permissions](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Commands-and-permissions)

## Configuration
* [Setting up the data sources](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Setting-up-the-data-sources)
* [Converting traditional worlds into the SRF](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Converting-traditional-worlds-into-the-SRF)
* [Configuring worlds](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Configuring-worlds)

## Using the API
* [Adding the API as a Maven dependency](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Adding-the-API-as-a-Maven-dependency)
* [Loading a world](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Loading-a-world)
* [Migrating a world](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Migrating-a-world)
* [Importing a world](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Importing-a-world)
* [Using other data sources](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Using-other-data-sources)

## FAQ

* Which Spigot versions is this compatible with?

Currently, SWM can run on any Spigot version from 1.8.8 up to 1.14.4.

* Can I override the default world?

Yes, you can! However, that requires doing some extra steps. Take a look at the [Installing Slime World Manager](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Installing-Slime-World-Manager) page.

* My server stops when booting up with a 'Failed to find ClassModifier classes' error.

That's because you haven't followed the extra steps needed for Spigot 1.14 correctly. Go to the [Installing Slime World Manager](https://github.com/Grinderwolf/Slime-World-Manager/wiki/Installing-Slime-World-Manager) and follow the steps described there.

* Is SWM compatible with Multiverse-Core?

Multiverse-Core detects SWM worlds as unloaded, as it cannot find the world directory, and then just ignores them. Although there should be no issues, MV commands won't work with SWM worlds.