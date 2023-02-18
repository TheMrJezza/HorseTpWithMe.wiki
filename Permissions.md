Permissions are an essential aspect of managing a server, allowing you to control which players have access to specific commands and features. As of MC version 1.19.3, HorseTpWithMe provides approximately 150 unique permission nodes available on a 'stock' server, which can seem overwhelming at first. This page aims to simplify the process of managing permissions by providing a comprehensive list of every permission node available, along with a description of what each one does. Whether you're a server owner, administrator, or developer, this guide will help you make informed decisions about which permissions to grant to your players.

## Being OP and using LuckPerms
Please note that the LuckPerms permission plugin overrides normal Bukkit behavior by default, which can cause compatibility issues if it's not configured correctly. If you're having permission issues while being an OP and you're using LuckPerms, you may need to adjust the configuration to ensure that it works correctly.

Specifically, you may need to set `apply-default-negated-permissions-before-wildcards` to `true` in the LuckPerms config. Alternatively, you can de-op to avoid these compatibility issues.

## The default permission
Permission Node: `horsetpwithme.default`

The **default permission** grants players basic access to the plugin's features without any additional configuration. It is designed to work 'out of the box' and is suitable for a standard survival server. By granting the **default permission**, players will automatically have access to following permissions:
* [[horsetpwithme.teleport.vanilla|Permissions#teleport-vanilla]]
* [[horsetpwithme.require_tamed|Permissions#require-tamed]]
* [[horsetpwithme.require_saddle|Permissions#require-saddle]]
* [[horsetpwithme.require_adult|Permissions#require-adult]]
* [[horsetpwithme.command.taptoggle|Permissions#tap-toggle]]
* [[horsetpwithme.match_vehicle_teleports|Permissions#match-vehicle-teleports]]


**Every player has access to this permission node by default.** We recommend removing the default permission from users before making other changes to their permissions. However, it is also possible to keep the default permission and add to it if you prefer.

## Teleport Vanilla
Permission Node: `horsetpwithme.teleport.vanilla`

The **teleport.vanilla** permission enables players to teleport any rideable entity, such as boats, minecarts, or horses, that are available in a vanilla Minecraft server. By granting the **teleport.vanilla** permission, players will automatically have access to following permissions: (_based on 1.19.3_)
* `horsetpwithme.teleport.boat`
* `horsetpwithme.teleport.donkey`
* `horsetpwithme.teleport.chest_boat`
* `horsetpwithme.teleport.horse`
* `horsetpwithme.teleport.skeleton_horse`
* `horsetpwithme.teleport.zombie_horse`
* `horsetpwithme.teleport.mule`
* `horsetpwithme.teleport.llama`
* `horsetpwithme.teleport.minecart`
* `horsetpwithme.teleport.minecart_chest`
* `horsetpwithme.teleport.minecart_command`
* `horsetpwithme.teleport.minecart_furnace`
* `horsetpwithme.teleport.minecart_hopper`
* `horsetpwithme.teleport.minecart_mob_spawner`
* `horsetpwithme.teleport.minecart_tnt`
* `horsetpwithme.teleport.pig`
* `horsetpwithme.teleport.strider`
* `horsetpwithme.teleport.trader_llama`

## Teleport Wildcard
Permission Node: `horsetpwithme.teleport.*`

The teleport wildcard permission enables players to teleport any entity in the game, making it a powerful tool for movement and exploration. Please note that this permission is only available on Spigot or a Spigot fork. By granting this permission, players will automatically have access to [[horsetpwithme.teleport.vanilla|Permissions#teleport-vanilla]], which allows teleportation of any rideable entity available in a vanilla Minecraft server. Additionally, this permission grants access to every [[entity-specific teleport permission|Permissions#teleport-specific-entity]] that is not covered by [[horsetpwithme.teleport.vanilla|Permissions#teleport-vanilla]]. Use this permission with caution, as it may disrupt the balance of gameplay and cause unintended consequences. _Teleporting the Ender Dragon comes to mind..._

## Teleport Specific Entity
Permission Node: `horsetpwithme.teleport.<entity_type>`

In addition to the wildcard permissions [[horsetpwithme.teleport.vanilla|Permissions#teleport-vanilla]] and [[horsetpwithme.teleport.*|Permissions#teleport-wildcard]], this permission allows players to teleport specific types of entities. To use this permission, replace `<entity_type>` with the name of the entity you want to allow players to teleport. 

For example, `horsetpwithme.teleport.pig` would allow players to teleport pigs. Any valid entity type can be used with this permission. The complete list of available permissions may vary.

For reference please see [[all entity-specific permissions for 1.19.3|Entity-Specific-Teleport-Permissions-Reference]] and [the current EntityTypes](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) within the latest version of Spigot. It's important to make sure to only use lowercase characters in permission nodes.

## Match Vehicle Teleports
Permission Node: `horsetpwithme.match_vehicle_teleports`

By default, HorseTpWithMe allows players to teleport both vehicles (e.g., boats, minecarts) and their passengers, as well as specific types of mobs that are considered safe to teleport (e.g., horses). However, starting from Minecraft 1.9, players are able to put a variety of mobs into boats and other vehicles, which has created some issues with teleportation.

To address this problem, HorseTpWithMe includes a special permission node called `horsetpwithme.match_vehicle_teleports`. When this permission is enabled, any entity that cannot be teleported for any reason cannot be teleported as a passenger either. This includes entities that are not considered safe to teleport, as well as entities that do not meet specific requirements (such as having a saddle when the user has `horsetpwithme.require_saddle`).

While this approach is not perfect, it provides a simple and effective way to prevent players from teleporting mobs that they are not supposed to be able to teleport. If you encounter issues with teleporting entities or passengers, you may want to consider enabling the `horsetpwithme.match_vehicle_teleports` permission.