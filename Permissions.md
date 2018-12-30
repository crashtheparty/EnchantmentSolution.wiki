# Permissions

enchantmentsolution.command.edit: Gives access to the /esconfig command. (default op)

enchantmentsolution.command.enchant: Gives access to the /enchant command. (default op)

enchantmentsolution.command.reload: Gives access to the /esreload command. (default op)

enchantmentsolution.command.enchantremove: Gives access to the /removeenchant command. (default op)

enchantmentsolution.command.reset: Gives access to the /esreset command. (default op)

enchantmentsolution.command.enchantunsafe: Gives access to the /enchantunsafe command. (default op)

enchantmentsolution.enable-flight: Enables use of external /fly commands without interference from FrequentFlyer (default false)

enchantmentsolution.permissions.ignore: Gives access to all enchantment permissions. (default false)


enchantmentsolution.[enchant_name].[type].level[level]: Gives access to the [enchant_name] enchant for [type] type (either table or anvil) at level [level]. Follows the same pattern as permissions in the enchantment_advanced config.

For example: Having the enchantmentsolution.punch.table.level2 permission will give the player access to the Punch enchantment in the enchantment table at level 2 if requiring permissions for that enchantment is set to true.