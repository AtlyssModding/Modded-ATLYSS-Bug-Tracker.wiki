"Because it's faster to put everything 1 place" -Me in my head\
Simple Homebrewery tracker for keeping track of bugs & issues alongside quirks. Some of these will be eventually moved to the user manual instead or get patched.

Also acts as a diagnosis for Homebrewery packs, keeping track of what mods have issues and listing the solution, before being forwarded to the authors.\
[**JSONLint**](https://jsonlint.com/) is the primary method used for troubleshooting Homebrewery packs, suggested for creators to use as well!

# [Homebrewery](https://thunderstore.io/c/atlyss/p/Catman232/Homebrewery/)
Contacts
- [**Discord thread**](https://discord.com/channels/1395549829962137690/1398423309342736414)
- [**Github User Manual**](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual)
- [**Github Scriptables dump**](https://github.com/Catman-232/Homebrewery/tree/main/Scriptable)
- [**Github Issues page**](https://github.com/Catman-232/Homebrewery/issues)
- [**Trello page**](https://trello.com/b/ScxR7Blt/homebrewery)

Tracker (tracking from V4.7.13)
- Major (V4.6.70): Weapon conditions are currently unavailable in vanilla and Homebrewery has them commented out
- Major (V4.6.40): Currently suffering a major incompatibility with [Localyssation](https://thunderstore.io/c/atlyss/p/Sallys_Workshop/Localyssation/) that's being looked into, has to be patched on Localyssation's side unfortunately
- Mid (V4.6.40): Unfortunately there isn't controller compatibility, messing up some aspects like the the extended UI for Dyes or the HB phone
- Minor (V4.6.32): HB Phone isn't auto-selecting Sanctum, but A-D hotkeys still choose the correct waypoints as if it was

## Homebrewery packs
### Missing Plugins Override Folder
[**Funtime Foxy Skin for Poons**](https://thunderstore.io/c/atlyss/p/Dr_Mango/Funtime_Foxy_Skin_for_Poons/)\
[**OrcaFinCape**](https://thunderstore.io/c/atlyss/p/themossgarden/OrcaFinCape/)\
[**Overalls**](https://thunderstore.io/c/atlyss/p/Cozzy/Overalls/)\
[**ShadowImp Siloh1 Edit NSFW**](https://thunderstore.io/c/atlyss/p/Siloh1/ShadowImp_Siloh1_Edit_NSFW/)
- Missing a plugins override folder. The HomebreweryFiles folder must be put in a plugins folder like this: `plugins\HomebreweryFiles`
#
### Invalid JSON
[**Items and Other Stuff**](https://thunderstore.io/c/atlyss/p/Clea/Items_and_Other_Stuff/)
```
[Error  :Homebrewery] Clea-Items_and_Other_Stuff : GreathelmOfTheWild => JSON parse error: Missing a name for object member.
```
- TBA.

#
### Invalid Assignments
[**Apparel Pack**](https://thunderstore.io/c/atlyss/p/Fahrenheit/Apparel_pack/)
```
[Warning:Homebrewery] Knightly visor-Fahrenheit-Apparel_pack-Helm-KnightVisor _helmOverrideMesh name invalid: halo01
[Warning:Homebrewery] Knightly visor-Fahrenheit-Apparel_pack-Helm-KnightVisorDown _helmOverrideMesh name invalid: halo01
```
- TBA.

[**True Legendary Hero Bat**](https://thunderstore.io/c/atlyss/p/BigCBlu/True_Legendary_Hero_Bat/)
```
[Warning:Homebrewery] True Legendary Hero's Bat-BigCBlu-True_Legendary_Hero_Bat-Weapon-Legendary_Hero_Bat _hitSound name invalid: BigCBlu-True_Legendary_Hero_Bat-SFX-Legendary_Hero_Bat-ElectricHit
[Warning:Homebrewery] True Legendary Hero's Bat 2H-BigCBlu-True_Legendary_Hero_Bat-Weapon-Legendary_Hero_Bat2H _hitSound name invalid: BigCBlu-True_Legendary_Hero_Bat-SFX-Legendary_Hero_Bat-ElectricHit
```
- TBA.

[**ConsuMadness**](https://thunderstore.io/c/atlyss/p/Pr0t0genos_El_T0stas/ConsuMadness/)
```
[Warning:Homebrewery] Vibros-Pr0t0genos_El_T0stas-ConsuMadness-Consumable-Belle_Cool_Vibrations usesound name invalid: Pr0t0genos_El_T0stas-ConsuMadness-SFX-singles-Belle_D_2
[Warning:Homebrewery] 8-5-Pr0t0genos_El_T0stas-ConsuMadness-Consumable-Belle_Eight-Five usesound name invalid: Pr0t0genos_El_T0stas-ConsuMadness-SFX-singles-Belle_D_1
[Warning:Homebrewery] SPITFIRE-Pr0t0genos_El_T0stas-ConsuMadness-Consumable-Belle_Spitfire usesound name invalid: Pr0t0genos_El_T0stas-ConsuMadness-SFX-singles-spitfire
```

[**Scugs and Lizors**](https://thunderstore.io/c/atlyss/p/BlossomLizard/Scugs_and_Lizors/)
```
[Warning:Homebrewery] Bandit Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Bandit _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Fighter Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Fighter _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Mystic Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Mystic _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Novice Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Novice _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
```
- The HitSound SFX is a text file, idk why the author didn't just not fill the `_hitSound` field if they knew its not working and instead just made up 4 error logs.


#
### Unnecesesary GLB Data
[**AbyssalRam Abyssal Imp Skin**](https://thunderstore.io/c/atlyss/p/AbyssalRam/AbyssalRam_Abyssal_Imp_Skin/)\
[**Archons Bits And Pieces**](https://thunderstore.io/c/atlyss/p/Archons/Archons_Bits_And_Pieces/)\
[**Pipeargill Assets**](https://thunderstore.io/c/atlyss/p/pipeargill/Pipeargill_Assets/)\
[**The Blossoms Armoury**](https://thunderstore.io/c/atlyss/p/The_Blossoms/The_Blossoms_Armoury/)\
[**Clandestine ContentPack**](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack/)
```
[Warning:Homebrewery] AbyssalRam-AbyssalRam_Abyssal_Imp_Skin-Mesh-BladeOfFlesh - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] Archons_Bits_And_Pieces-Mesh-Moth - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] pipeargill-Pipeargill_Assets-Mesh-Taurus_Horns_1 - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] The_Blossoms-The_Blossoms_Armoury-Mesh-Remnant_Bow - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] TZH-Clandestine_ContentPack-Mesh-Descen_Ankh - Glb file returned more than one mesh, we only want one!
```
- The Mesh folder only accepts 1 Mesh, check if there's more than that by accident?

[**AbyssalRam Abyssal Imp Skin**](https://thunderstore.io/c/atlyss/p/AbyssalRam/AbyssalRam_Abyssal_Imp_Skin/)
```
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
```
- Likely something to do with the exports of the Meshes. Re-export with some options off?
#
[**Bits and Pieces**](https://thunderstore.io/c/atlyss/p/Stoingularity/Bits_and_Pieces/)\
[**Chewys TrashBag**](https://thunderstore.io/c/atlyss/p/Cluster_Of_Rodents/Chewys_TrashBag/)\
[**Clandestine ContentPack Extras**](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack_Extras/)\
[**Clandestine ContentPack**](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack/)\
[**DMC3 Dante clothes**](https://thunderstore.io/c/atlyss/p/Cinna/DMC3_Dante_clothes/)\
[**Durendal Eyes And Equipment**](https://thunderstore.io/c/atlyss/p/katzenjugen/Durendal_Eyes_And_Equipment/)\
[**Fluffeons Pokemon Content Pack**](https://thunderstore.io/c/atlyss/p/Fluff/Fluffeons_Pokemon_Content_Pack/)\
[**Horny Variety Grab Bag**](https://thunderstore.io/c/atlyss/p/fuzzbird/Horny_Variety_Grab_Bag/)\
[**JJBA Clothes Pack**](https://thunderstore.io/c/atlyss/p/Cinna/JJBA_Clothes_Pack/)\
[**Mens Fashion**](https://thunderstore.io/c/atlyss/p/Stoingularity/Mens_Fashion/)\
[**Renamon Mod**](https://thunderstore.io/c/atlyss/p/fuzzbird/Renamon_Mod/)\
[**RuneMellows Thrifts From the Rift**](https://thunderstore.io/c/atlyss/p/RuneMellow/RuneMellows_Thrifts_From_the_Rift/)\
[**Stoneslabs Outfits**](https://thunderstore.io/c/atlyss/p/Stoneslab/Stoneslabs_Outfits/)
- Invalid vanilla meshes, nothing to do but wait for Homebrewery to re-add the meshes.