To configure a world, open the 'worlds.yml' file inside the SWM config folder. Here is an example of a worlds.yml file:
```yaml
worlds:
    slimeworld:
        source: file
        loadOnStartup: false
        readOnly: false
        spawn: 87, 83, 115
        allowMonsters: false
        allowAnimals: false
        difficulty: peaceful
        pvp: true
    test:
        source: mysql
        loadOnStartup: true
        readOnly: false
        spawn: 302, 150, 266
        allowMonsters: false
        allowAnimals: false
        difficulty: hard
        pvp: true
    my_great_world:
        source: mongodb
        loadOnStartup: false
        readOnly: true
        spawn: 940, 2, -370
        allowMonsters: false
        allowAnimals: false
        difficulty: peaceful
        pvp: false
```

Then, save it and reload it by using the /swm reload command. You're good to go!