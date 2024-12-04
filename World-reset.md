The world reset is a complete hard reset of the worl and timer time.

## How does it work

A world reset restarts the server and deletes all files in the `world`, `world_nether` and `world_the_end` folders. Deleted data includes the generated world, world seed, player position, player inventory, etc. Data that will not get deleted includes the whitelist, operator list, plugins, server properties, configs, etc. (See [ChallengesPluginNeo.java:98](https://github.com/CiryusMedia/ChallengesNeo/blob/master/src/main/java/com/ciryusmedia/challengenetwork/challengespluginneo/ChallengesPluginNeo.java#L98)). A reset can be triggered with the `/reset` command or by setting the `isReset` flag in the [`config.yml`](https://github.com/CiryusMedia/ChallengesNeo/blob/master/src/main/resources/config.yml) to `true` before starting the server.

**!Reloading the server with isReset flag active is not recommended or supported, I don't know what will happen!**

## Command

`/reset`

Initiates the reset sequence

## Permission

### challenge.reset

Lets someone execute the reset command, thus triggering a reset

Default permission level: `op` (Every operator has the permission)