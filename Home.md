# Configurations
You can check all spawners configurations [here](https://github.com/LeandroTheDev/spawners_api/wiki/Spawners-Configurations)

# Creating Custom Spawner
To create a custom spawner you can check the [Template](https://github.com/LeandroTheDev/spawners_api/tree/main/Template) area this is a fully mod creating a simple spawner

### Step by Step
- Instanciate the spawner configuration using the Vintage Story patch json system by creating a file in [/assets/customspawner/patches/spawnersapi-blocktypes-spawners.json](https://github.com/LeandroTheDev/spawners_api/blob/main/Template/assets/customspawner/patches/spawnersapi-blocktypes-spawners.json)
```json
[
  {
    "op": "add",
    "path": "/variantgroups/0/states/-",
    "value": "drifter-normal-customspawner",
    "file": "spawnersapi:blocktypes/spawner.json"
  }
]
```
- Create the configuration for the spawner in [/assets/spawnersapi/config/drifter-normal-customspawner.json](https://github.com/LeandroTheDev/spawners_api/blob/main/Template/assets/spawnersapi/config/drifter-normal-customspawner.json), OBS: the name of the configuration needs to be the SAME as the patch value from previously step
```json
{
    "torchWillDisableSpawn": false,
    "spawnOnlyInGround": false,
    "spawnOnlyWith2Heights": false,
    "droppable": false,
    "freezeOnAllEntitiesSpawned": false,
    "healthAdditional": 1.0,
    "damageAdditional": 1.0,
    "entitiesToSpawn": [
        "game:drifter-normal"
    ],
    "lightLevel1": 10,
    "lightLevel2": 15,
    "lightLevel3": 25,
    "lightLevel4": 30,
    "maxSpawnedEntities": 3,
    "maxEntitiesSpawnAtOnce": 1,
    "xSpawnMaxDistance": 4,
    "ySpawnMaxDistance": 2,
    "zSpawnMaxDistance": 4,
    "xPlayerDistanceToSpawn": 16,
    "yPlayerDistanceToSpawn": 16,
    "zPlayerDistanceToSpawn": 16,
    "maxChancesToFindAValidBlockToSpawn": 15,
    "spawnerDrops": [],
    "extendedLogs": false
}
```
- Finally create the translation in [/assets/spawnersapi/lang/en.json](https://github.com/LeandroTheDev/spawners_api/blob/main/Template/assets/spawnersapi/lang/en.json)
```json
{
	"spawnersapi:block-spawner-drifter-normal-customspawner": "Drifter Spawner Custom"
}
```