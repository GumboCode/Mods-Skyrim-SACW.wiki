# About

Here is a list of the contents within the Elders Scrolls plugin file, along with an explanation as to what they are for.

## Object Classes
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Category:Object_Classes)</sup>

* [Globals](#globals)
     * [GM_SACW_AddCarryWeight_G](#gm_sacw_addcarryweight_g)
* [Magic Effects](#magic-effects)
     * [GM_SACW_AddCarryWeight_ME](#gm_sacw_addcarryweight_me)
* [Quests](#quests)
     * [GM_SACW_AddCarryWeight_Q](#gm_sacw_addcarryweight_q)
* [Spells](#spells)
     * [GM_SACW_AddCarryWeight_S](#gm_sacw_addcarryweight_s)

## Globals
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Global)</sup>

### *GM_SACW_AddCarryWeight_G*
<sup>Form IDs: (ESP = 00AA80) | (ESL = 001)</sup>

This global variable stores the value of the magnitude used by the [GM_SACW_SKSE_MCM_Settings](https://github.com/GumboCode/Mods-Skyrim-SACW/blob/main/Source/Scripts/GM_SACW_SKSE_MCM_Settings.psc) script attached to the [GM_SACW_AddCarryWeight_Q](#gm_sacw_addcarryweight_q) quest, it helps to ensure the MCM can track how much extra carry weight is applied.

## Magic Effects
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Magic_Effect)</sup>

### *GM_SACW_AddCarryWeight_ME*
<sup>Form IDs: (ESP = 00AA7F) | (ESL = 002)</sup>

This magic effect is used to apply the modified carry weight, it is responsible for targeting the carry weight actor value by having it assigned to one of the associated items. It will not show up in the player’s active effects menu in game, as it's already shown inside the MCM.

## Quests
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Category:Quests)</sup>

### *GM_SACW_AddCarryWeight_Q*
<sup>Form IDs: (ESP = 00FBFC) | (ESL = 004) Scripts: ([GM_SACW_SKSE_MCM_Settings](https://github.com/GumboCode/Mods-Skyrim-SACW/blob/main/Source/Scripts/GM_SACW_SKSE_MCM_Settings.psc))</sup>

This quest is responsible for registering the MCM, it’s where everything happens. It gives the player the settings to choose from, and depending on the value the player inputs, it will set the [GM_SACW_AddCarryWeight_G](#gm_sacw_addcarryweight_g) global to that value. It will then cast the spell using the global for its magnitude; this can only be achieved with SKSE functions. If the player decides he doesn’t want to utilize the bonus weight, setting the value to 0 will instead remove the effect entirely. This helps to ensure the mod will clean up after itself, instead of leaving unused effects on the player.

The reason for the 10M carry weight limit is because testing has shown that numbers as high as ~100M start to cause issues with other carry weight modifiers. The [Extra Pockets](https://elderscrolls.fandom.com/wiki/Perks_(Skyrim)#Pickpocket) perk carry weight bonus will start to deteriorate, the only known fix for this is to remove and reapply the perk.

According to the [wiki](https://ck.uesp.net/wiki/Global#Global_Dialog):
>The technical implementation of floating-point numbers means that they are inaccurate at very large or very small values.

Testing has also shown that negative values will reduce other carry weight bonuses, but it will not reduce the player’s base carry weight.

## Spells
<sup>[Creation Kit Wiki](https://ck.uesp.net/wiki/Spell)</sup>

### *GM_SACW_AddCarryWeight_S*
<sup>Form IDs: (ESP = 00AA7D) | (ESL = 003)</sup>

This spell is what actually gets added to the player, it has the [GM_SACW_AddCarryWeight_ME](#gm_sacw_addcarryweight_me) magic effect assigned to its effects index with a starting magnitude of 0. The magnitude is controlled by [GM_SACW_SKSE_MCM_Settings](https://github.com/GumboCode/Mods-Skyrim-SACW/blob/main/Source/Scripts/GM_SACW_SKSE_MCM_Settings.psc) script, and it is modified temporarily during the game’s run time. Once the effect is applied to the player, whatever its magnitude was at the time will remain, but the magnitude set on the spell itself will reset. Read the [SetNthEffectMagnitude](https://ck.uesp.net/wiki/SetNthEffectMagnitude_-_Spell) wiki page for more information.