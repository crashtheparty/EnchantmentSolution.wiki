# Permissions

enchantmentsolution.command.edit: Gives access to the /esconfig command.
enchantmentsolution.command.enchant: Gives access to the /enchant command.
enchantmentsolution.command.reload: Gives access to the /esreload command.
enchantmentsolution.command.enchantremove: Gives access to the /removeenchant command.
enchantmentsolution.command.reset: Gives access to the /esreset command.
enchantmentsolution.command.enchantunsafe: Gives access to the /enchantunsafe command.

enchantmentsolution.permissions.ignore: Gives access to all enchantment permissions.

enchantmentsolution.[enchant_name].[type].level[level]: Gives access to the [enchant_name] enchant for [type] type (either table or anvil) at level [level]. Follows the same pattern as permissions in the enchantment_advanced config.

For example: Having the enchantmentsolution.punch.table.level2 permission will give the player access to the Punch enchantment in the enchantment table at level 2 if requiring permissions for that enchantment is set to true.