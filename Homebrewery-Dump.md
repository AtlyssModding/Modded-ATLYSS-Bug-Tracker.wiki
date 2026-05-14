Simple Homebrewery tracker for keeping track of bugs and issues. Some of these will be eventually get patched.

Also acts as a diagnosis for Homebrewery packs, keeping track of what mods have issues and listing the solution, before being forwarded to the authors.\
For param files [**JSONLint**](https://jsonlint.com/) is the primary troubleshooting tool, suggested for creators to use as well!
# [Homebrewery](https://thunderstore.io/c/atlyss/p/Catman232/Homebrewery/)
Contacts and resources.
- [**Discord thread**](https://discord.com/channels/1395549829962137690/1398423309342736414)
- [**Homebrewery User Manual**](https://github.com/Catman-232/Homebrewery/wiki/Homebrewery-User-Manual)
- [**Github Scriptables dump**](https://github.com/Catman-232/Homebrewery/tree/main/Scriptable)
- [**Github Issues page**](https://github.com/Catman-232/Homebrewery/issues)
- [**Trello page**](https://trello.com/b/ScxR7Blt/homebrewery)

Tracker (tracking from V4.7.30)
- Major (V4.6.70): Weapon conditions are currently unavailable in vanilla and Homebrewery has them commented out.
- Major (V4.6.40): Currently suffering a major incompatibility with [Localyssation](https://thunderstore.io/c/atlyss/p/Sallys_Workshop/Localyssation/) that's being looked into, has to be patched on Localyssation's side unfortunately.
- Mid (V4.6.40): Unfortunately there isn't controller compatibility, messing up some aspects like the the extended UI for Dyes or the HB phone.
- Minor (V4.6.32): HB Phone isn't auto-selecting Sanctum, but A-D hotkeys still choose the correct waypoints as if it was.
# Homebrewery Packs
## Missing Plugins Override Folder
<details><summary><b>List of Packages</b></summary>

- Missing a plugins override folder. The HomebreweryFiles folder must be put in a plugins folder like this: `plugins\HomebreweryFiles`\
[**Funtime Foxy Skin for Poons**](https://thunderstore.io/c/atlyss/p/Dr_Mango/Funtime_Foxy_Skin_for_Poons/)\
[**OrcaFinCape**](https://thunderstore.io/c/atlyss/p/themossgarden/OrcaFinCape/)\
[**Overalls**](https://thunderstore.io/c/atlyss/p/Cozzy/Overalls/)\
[**ShadowImp Siloh1 Edit NSFW**](https://thunderstore.io/c/atlyss/p/Siloh1/ShadowImp_Siloh1_Edit_NSFW/)
</details>

## Invalid JSON
- [**Items and Other Stuff**](https://thunderstore.io/c/atlyss/p/Clea/Items_and_Other_Stuff/)\
Last line ends with a comma.
```
[Error  :Homebrewery] Clea-Items_and_Other_Stuff : GreathelmOfTheWild => JSON parse error: Missing a name for object member.
```
## Invalid Assignments
<details><summary><b>List of Packages</b></summary>

- [**Apparel Pack**](https://thunderstore.io/c/atlyss/p/Fahrenheit/Apparel_pack/)\
You can remove the field, it's already using an ArmorRender.
```
[Warning:Homebrewery] Knightly visor-Fahrenheit-Apparel_pack-Helm-KnightVisor _helmOverrideMesh name invalid: halo01
[Warning:Homebrewery] Knightly visor-Fahrenheit-Apparel_pack-Helm-KnightVisorDown _helmOverrideMesh name invalid: halo01
```
- [**Kita Bits**](https://thunderstore.io/c/atlyss/p/Kita/Kits_Bits/)\
It's cap-sensitive, "Rock".
```
[Warning:Homebrewery] Burning Conviction-Kita-Kits_Bits-Weapon-KB_koiclaws _enchantCostItem found multiple matches: rock. Consider making it more specific. Using the first match.
```
- [**Scugs and Lizors**](https://thunderstore.io/c/atlyss/p/BlossomLizard/Scugs_and_Lizors/)\
The HitSound SFX is a text file.
```
[Warning:Homebrewery] Bandit Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Bandit _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Fighter Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Fighter _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Mystic Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Mystic _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
[Warning:Homebrewery] Novice Rifle-BlossomLizard-Scugs_and_Lizors-Weapon-RW-Rifle_Novice _hitSound name invalid: BlossomLizard-Scugs_and_Lizors-SFX-RW-Rifle_Base-HitSound
```
- [**The Blossoms Armoury**](https://thunderstore.io/c/atlyss/p/The_Blossoms/The_Blossoms_Armoury/)\
Both files are missing.
```
[Warning:Homebrewery] Mad Hound’s Blade (Weapon)-The_Blossoms-The_Blossoms_Armoury-Weapon-Jawlock_Hidden weaponMesh not found: The_Blossoms-The_Blossoms_Armoury-Mesh-Remnant_Tiny_Cube
[Warning:Homebrewery] Dark Sword-The_Blossoms-The_Blossoms_Armoury-Weapon-Shadow_Sword _drawSound name invalid: The_Blossoms-The_Blossoms_Armoury-SFX-WeaponSounds-WeaponSound30
```
- [**True Legendary Hero Bat**](https://thunderstore.io/c/atlyss/p/BigCBlu/True_Legendary_Hero_Bat/)\
The file is missing and instead in the ModAudio implementation folder.
```
[Warning:Homebrewery] True Legendary Hero's Bat-BigCBlu-True_Legendary_Hero_Bat-Weapon-Legendary_Hero_Bat _hitSound name invalid: BigCBlu-True_Legendary_Hero_Bat-SFX-Legendary_Hero_Bat-ElectricHit
[Warning:Homebrewery] True Legendary Hero's Bat 2H-BigCBlu-True_Legendary_Hero_Bat-Weapon-Legendary_Hero_Bat2H _hitSound name invalid: BigCBlu-True_Legendary_Hero_Bat-SFX-Legendary_Hero_Bat-ElectricHit
```
- [**Friends OC Pack**](https://thunderstore.io/c/atlyss/p/Emmet/Friends_OC_Pack/)\
There's a `param.txt` and `param.txthb` file, the latter has the correct string?\
Homebrewery doesn't have these files neither does the mod have a SFX folder?
```
[Warning:Homebrewery] Body Poonow-Emmet-OCPack-Weapon-Chris_off-center-andy weaponMesh not found: Emmet-OCPack-Mesh-pillow
[Warning:Homebrewery] Body Poonow-Emmet-OCPack-Weapon-Chris_off-center-andy _drawSound name invalid: Catman-Homebrewery-SFX-pillow-draw
[Warning:Homebrewery] Body Poonow-Emmet-OCPack-Weapon-Chris_off-center-andy _swingSound name invalid: Catman-Homebrewery-sfx-pillow-swing
[Warning:Homebrewery] Body Poonow-Emmet-OCPack-Weapon-Chris_off-center-andy _hitSound name invalid: Catman-Homebrewery-SFX-pillow-hit
```
</details>

## Unnecesesary GLB Data
<details><summary><b>List of Packages</b></summary>

- The Mesh folder only accepts 1 Mesh, check if there's more than that by accident?\
[**AbyssalRam Abyssal Imp Skin**](https://thunderstore.io/c/atlyss/p/AbyssalRam/AbyssalRam_Abyssal_Imp_Skin/)\
[**Archons Bits And Pieces**](https://thunderstore.io/c/atlyss/p/Archons/Archons_Bits_And_Pieces/)\
[**Pipeargill Assets**](https://thunderstore.io/c/atlyss/p/pipeargill/Pipeargill_Assets/)\
[**The Blossoms Armoury**](https://thunderstore.io/c/atlyss/p/The_Blossoms/The_Blossoms_Armoury/)\
[**Clandestine ContentPack**](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack/)
```
[Warning:Homebrewery] AbyssalRam-AbyssalRam_Abyssal_Imp_Skin-Mesh-BladeOfFlesh - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] Archons_Bits_And_Pieces-Mesh-Moth - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] Stoingularity-Mens_Fashion-Mesh-HoodUrban - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] The_Blossoms-The_Blossoms_Armoury-Mesh-Remnant_Bow - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] The_Blossoms-The_Blossoms_Armoury-Mesh-Sallet_Close - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] The_Blossoms-The_Blossoms_Armoury-Mesh-Sallet_Open - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] pipeargill-Pipeargill_Assets-Mesh-Taurus_Horns_1 - Glb file returned more than one mesh, we only want one!
[Warning:Homebrewery] TZH-Clandestine_ContentPack-Mesh-Descen_Ankh - Glb file returned more than one mesh, we only want one!
```
- [**AbyssalRam Abyssal Imp Skin**](https://thunderstore.io/c/atlyss/p/AbyssalRam/AbyssalRam_Abyssal_Imp_Skin/)\
Likely something to do with the exports of the Meshes. Re-export with some options off?
```
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
[Error  : Unity Log] Can't use AnimationClip::SetCurve at Runtime on non Legacy AnimationClips
```
</details>

## False PNGs

<details><summary><b>List of Packages</b></summary>

- Lacking the proper data to be PNGs, try using an image exporter to ensure they're PNGs.\
[**Symbiote Suit**](https://thunderstore.io/c/atlyss/p/Dn12/Symbiote_Suit/)\
[**One Piece Pack**](https://thunderstore.io/c/atlyss/p/KP_Gaming/One_Piece_Pack/)\
[**ConsuMadness**](https://thunderstore.io/c/atlyss/p/Pr0t0genos_El_T0stas/ConsuMadness/)\
[**RandomnessPack**](https://thunderstore.io/c/atlyss/p/Pr0t0genos_El_T0stas/RandomnessPack/)\
[**Shy Armory**](https://thunderstore.io/c/atlyss/p/Shy_RP/Shy_Armory/)\
[**Zeinas Misc Packs**](https://thunderstore.io/c/atlyss/p/ZeinaKC/Zeinas_Misc_Packs/)
```
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Dn12-Symbiote_Suit\HomebreweryFiles\Weapon\Dn12_SymbioteScythe\weapon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\KP_Gaming-One_Piece_Pack\HomebreweryFiles\Weapon\AmeNoHabakiri\weapon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-ConsuMadness\HomebreweryFiles\Consumable\Yuri_Ducks\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Cape\(PS)__Cait_Sith_Cape_Part1\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Chestpiece\(PS)__Cait_Sith_Cape_Part2\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Chestpiece\(PS)__Cu_Sith_Chest\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Chestpiece\(PS)__Ratatoskr_Chest\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Chestpiece\(PS)__redcap_dress\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Helm\(PS)__Cait_Sith_Crown\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Helm\(PS)__redcap_hat\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Leggings\(PS)__Cait_Sith_Legwear\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Leggings\(PS)__Cu_Sith_Legwear\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Leggings\(PS)__Ratatoskr_Pantsu\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Leggings\(PS)__redcap_legscars\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Weapon\(PS)__Cait_Sith_Scepter\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Pr0t0genos_El_T0stas-RandomnessPack\HomebreweryFiles\Weapon\(PS)__Cu_Sith_Magic_Sword\icon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\Shy_RP-Shy_Armory\HomebreweryFiles\Weapon\ShyArmory_TurnDart\weapon.png
[Warning:Homebrewery] [NotTruePNG] Image is not actually a PNG, this might cause unexpected issues! File: \plugins\ZeinaKC-Zeinas_Misc_Packs\HomebreweryFiles\Helm\ZeinaKC_Wizard_Spectacles\armor.png
```
</details>

## Missing Vanilla Meshes
<details><summary><b>List of Packages</b></summary>

- Invalid vanilla meshes, nothing to do but wait for Homebrewery to re-add the meshes.\
[**Bits and Pieces**](https://thunderstore.io/c/atlyss/p/Stoingularity/Bits_and_Pieces/)\
[**Chewys TrashBag**](https://thunderstore.io/c/atlyss/p/Cluster_Of_Rodents/Chewys_TrashBag/)\
[**Clandestine ContentPack**](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack/)\
[**Clandestine ContentPack Extras**](https://thunderstore.io/c/atlyss/p/TZH/Clandestine_ContentPack_Extras/)\
[**DMC3 Dante clothes**](https://thunderstore.io/c/atlyss/p/Cinna/DMC3_Dante_clothes/)\
[**Durendal Eyes And Equipment**](https://thunderstore.io/c/atlyss/p/katzenjugen/Durendal_Eyes_And_Equipment/)\
[**Fluffeons Pokemon Content Pack**](https://thunderstore.io/c/atlyss/p/Fluff/Fluffeons_Pokemon_Content_Pack/)\
[**Horny Variety Grab Bag**](https://thunderstore.io/c/atlyss/p/fuzzbird/Horny_Variety_Grab_Bag/)\
[**JJBA Clothes Pack**](https://thunderstore.io/c/atlyss/p/Cinna/JJBA_Clothes_Pack/)\
[**Mens Fashion**](https://thunderstore.io/c/atlyss/p/Stoingularity/Mens_Fashion/)\
[**Renamon Mod**](https://thunderstore.io/c/atlyss/p/fuzzbird/Renamon_Mod/)\
[**RuneMellows Thrifts From the Rift**](https://thunderstore.io/c/atlyss/p/RuneMellow/RuneMellows_Thrifts_From_the_Rift/)\
[**Stoneslabs Outfits**](https://thunderstore.io/c/atlyss/p/Stoneslab/Stoneslabs_Outfits/)
</details>