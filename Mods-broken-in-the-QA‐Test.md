# UNRELEASED CONTENT AHEAD
This is a list of mods broken in the QA-Test build provided to modders by Kiseff, which has updated to the latest Unity version (6000.3.5f2 LTS) and new Mirror netcode. It is subject to change with varying levels of severity but is a precaution measure to pinpoint issues in advance. For mod creators, contact Kiseff by Email at `kiseffc@gmail.com` to request access.
#
### [**Homebrewery**](https://thunderstore.io/c/atlyss/p/Catman232/Homebrewery/)
- More things being renamed, patches were already prepared. Note for authors: the JSON properties for elemental resistance have been renamed, you will need to fix them yourself if you want the stats to work.
```
[Warning:  HarmonyX] AccessTools.DeclaredMethod: Could not find method for type CombatCollider and name Server_ApplyDamage and parameters 
[Error  : Unity Log] ArgumentException: Undefined target method for patch method static void Homebrewery.Code.ForceMiss::Server_ApplyDamagePatch(CombatCollider __instance, Int32& _damageValue)
Stack trace:
HarmonyLib.PatchClassProcessor.PatchWithAttributes (System.Reflection.MethodBase& lastOriginal) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
Rethrow as HarmonyException: Patching exception in method null
HarmonyLib.PatchClassProcessor.ReportException (System.Exception exception, System.Reflection.MethodBase original) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.<PatchAll>b__11_0 (System.Type type) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.CollectionExtensions.Do[T] (System.Collections.Generic.IEnumerable`1[T] sequence, System.Action`1[T] action) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.PatchAll (System.Reflection.Assembly assembly) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
Homebrewery.HB.Awake () (at ./HB.cs:602)
UnityEngine.GameObject:AddComponent(Type)
BepInEx.Bootstrap.Chainloader:Start()
UnityEngine.Application:.cctor()
Mirror.ThreadLog:Initialize()

[Error  :Homebrewery] HB.Awake() did not complete, skipping Cache_HBScriptableAssets()!
```
### [**ModAudio**](https://thunderstore.io/c/atlyss/p/Marioalexsan/ModAudio/) - ([Github](https://github.com/Marioalexsan/AtlyssModAudio))
- Patch failures for certain audio might break some things.
```
[Warning:  ModAudio] Failed to patch MapInstance::Handle_AudioSettings - couldn't find 'this._nullMusic.Play()'!
[Warning:  ModAudio] This likely means that boss music replacements and/or audio QoL for map instances will fail to be applied correctly.
[Warning:  ModAudio] Please notify the mod creator about this!
[Warning:  ModAudio] Failed to patch PatternInstanceManager::HandleDungeonMusic - couldn't find 'if (this._muBossSrc.clip != this._clearMusic)'!
[Warning:  ModAudio] This likely means that boss music replacements will fail to be applied correctly.
[Warning:  ModAudio] Please notify the mod creator about this!
```
### [**MapLoader**](https://thunderstore.io/c/atlyss/p/FireNoobsta/MapLoader/)
- Seems to have died from the network changes, doesn't load maps at all.
```
[Error  : Unity Log] MissingMethodException: Method not found: void Mirror.NetworkServer.Spawn(UnityEngine.GameObject,Mirror.NetworkConnection)
Stack trace:
(wrapper dynamic-method) MapInstance.DMD<MapInstance::Start>(MapInstance)
```
### [**Atlyss_Emote_Wheel**](https://thunderstore.io/c/atlyss/p/SnivyXXY/Atlyss_Emote_Wheel/)
- Cluster of errors when its UI is brought up, author hasn't been made aware yet.
```
[Error  : Unity Log] NullReferenceException: Object reference not set to an instance of an object
Stack trace:
TMPro.MaterialReference..ctor (System.Int32 index, TMPro.TMP_FontAsset fontAsset, TMPro.TMP_SpriteAsset spriteAsset, UnityEngine.Material material, System.Single padding) (at <04ec72f28c264a2fb3711733bc63029f>:0)
TMPro.TextMeshProUGUI.SetArraySizes (TMPro.TMP_Text+TextProcessingElement[] textProcessingArray) (at <04ec72f28c264a2fb3711733bc63029f>:0)
TMPro.TMP_Text.ParseInputText () (at <04ec72f28c264a2fb3711733bc63029f>:0)
TMPro.TextMeshProUGUI.OnPreRenderCanvas () (at <04ec72f28c264a2fb3711733bc63029f>:0)
TMPro.TextMeshProUGUI.Rebuild (UnityEngine.UI.CanvasUpdate update) (at <04ec72f28c264a2fb3711733bc63029f>:0)
UnityEngine.UI.CanvasUpdateRegistry.PerformUpdate () (at <fe101723db514da7b086b072e793e855>:0)
UnityEngine.Canvas:SendWillRenderCanvases()
```
### [**ChatX**](https://thunderstore.io/c/atlyss/p/BobFromIT/ChatX/) - ([Github](https://github.com/BobFromIHT/ChatX))
- Seems to quietly die? Author was made aware.
```
[Warning:  HarmonyX] AccessTools.DeclaredMethod: Could not find method for type InGameUI and name RefreshParams_LocatePlayer and parameters 
[Error  : Unity Log] ArgumentException: Undefined target method for patch method static void ChatX.ChatX+ApplyLimit_AfterPlayerLocated::Postfix()
Stack trace:
HarmonyLib.PatchClassProcessor.PatchWithAttributes (System.Reflection.MethodBase& lastOriginal) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
Rethrow as HarmonyException: Patching exception in method null
HarmonyLib.PatchClassProcessor.ReportException (System.Exception exception, System.Reflection.MethodBase original) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.<PatchAll>b__11_0 (System.Type type) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.CollectionExtensions.Do[T] (System.Collections.Generic.IEnumerable`1[T] sequence, System.Action`1[T] action) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.PatchAll (System.Reflection.Assembly assembly) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.PatchAll () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
ChatX.ChatX.Awake () (at <90ec021369924c2b9a5cd91175e9adef>:0)
UnityEngine.GameObject:AddComponent(Type)
BepInEx.Bootstrap.Chainloader:Start()
UnityEngine.Application:.cctor()
Mirror.ThreadLog:Initialize()
```
### [**Clearwater_ToolbarTweaks**](https://thunderstore.io/c/atlyss/p/Clearwater/Clearwater_ToolbarTweaks/) - ([Github](https://github.com/ClearwaterUK/atlyss-uitweaks))
- Error spam, mod might need to be deprecated due to author inactivity.
```
[Error  : Unity Log] MissingFieldException: Field not found: bool .ScriptableCreep._isElite Due to: Could not find field in class
Stack trace:
(wrapper dynamic-method) StatusEntityGUI.DMD<StatusEntityGUI::Update>(StatusEntityGUI)
```
### [**AllowAnyNames**](https://thunderstore.io/c/atlyss/p/Marioalexsan/AllowAnyNames/) - ([Github](https://github.com/Marioalexsan/AtlyssMods/tree/main/AllowAnyNames))
- Error spam from conflict with the new vanilla rename button, author was made aware.
```
[Error  : Unity Log] MissingFieldException: Field not found: bool .CharacterSelectManager._deleteCharacterPrompt Due to: Could not find field in class
Stack trace:
(wrapper dynamic-method) CharacterSelectManager.DMD<CharacterSelectManager::<Handle_CharacterSelectControl>g__Handle_ButtonControl|56_0>(CharacterSelectManager)
CharacterSelectManager.Handle_CharacterSelectControl () (at <80981963b5174cdcacde983b4ab5506e>:0)
CharacterSelectManager.Update () (at <80981963b5174cdcacde983b4ab5506e>:0)
```
### [**Atlyss_DPSUI**](https://thunderstore.io/c/atlyss/p/Soggy_Pancake/Atlyss_DPSUI/) - ([Github](https://github.com/Soggy-Pancake/Atlyss-DPSUI))
- Patch was prepared in advance.
```
[Warning:  HarmonyX] AccessTools.DeclaredMethod: Could not find method for type StatusEntityGUI and name UserCode_Target_Display_FloatingNumber__StatusEntity__FloatTextColor__Int32__Int32__Int32 and parameters 
[Error  : Unity Log] ArgumentException: Undefined target method for patch method static void Atlyss_DPSUI.ClientPatches::TrackOwnDamage(StatusEntity _followObj, FloatTextColor _floatTextColor, int _value, int _combatElementID, int _conditionGroupID)
Stack trace:
HarmonyLib.PatchClassProcessor.PatchWithAttributes (System.Reflection.MethodBase& lastOriginal) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
Rethrow as HarmonyException: Patching exception in method null
HarmonyLib.PatchClassProcessor.ReportException (System.Exception exception, System.Reflection.MethodBase original) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.PatchAll (System.Type type) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
Atlyss_DPSUI.Plugin.Awake () (at ./src/Plugin.cs:119)
UnityEngine.GameObject:AddComponent(Type)
BepInEx.Bootstrap.Chainloader:Start()
UnityEngine.Application:.cctor()
Mirror.ThreadLog:Initialize()
```
### [**NPCAppearanceMod**](https://thunderstore.io/c/atlyss/p/rydoq/NPCAppearanceMod/) - ([**Github**](https://github.com/rydoq/angelaboobs))
- Unknown, author was made aware.
```
[Error  : Unity Log] UnityException: Internal_CreateGameObject is not allowed to be called from a MonoBehaviour constructor (or instance field initializer), call it in Awake or Start instead. Called from MonoBehaviour 'NPCPatcherBase' on game object 'BepInEx_Manager'.
See "Script Serialization" page in the Unity Manual for further details.
Stack trace:
UnityEngine.GameObject.Internal_CreateGameObject (UnityEngine.GameObject self, System.String name) (at <f54de29543b44ca89695b41bc5ecd6e0>:0)
UnityEngine.GameObject..ctor (System.String name) (at <f54de29543b44ca89695b41bc5ecd6e0>:0)
angelaboobs.NPCPatcherBase..cctor () (at ./src/angelaboobs/NPCPatcherBase.cs:80)
Rethrow as TypeInitializationException: The type initializer for 'angelaboobs.NPCPatcherBase' threw an exception.
UnityEngine.GameObject:AddComponent(Type)
BepInEx.Bootstrap.Chainloader:Start()
UnityEngine.Application:.cctor()
Mirror.ThreadLog:Initialize()
```
### [**PerfectGuard**](https://thunderstore.io/c/atlyss/p/Marioalexsan/PerfectGuard/) - ([**Github**](https://github.com/Marioalexsan/AtlyssPerfectGuard))
- Mirror changes have made the mod furiously throw out network spam detection warnings, author was made aware.
### [**BetterPrismUI**](https://thunderstore.io/c/atlyss/p/Marioalexsan/BetterPrismUI/) - ([**Github**](https://github.com/Marioalexsan/AtlyssMods/tree/main/BetterPrismUI))
- Unknown, author was made aware.
```
[Warning:BetterPrismUI] Couldn't find branch location to transpile for DisplayWorldHealbarDuringPrism!
[Warning:BetterPrismUI] World healthbar display may be impacted! Please notify the mod developer about this!
```
### [**AtlyssExecuteHPIndicator**](https://thunderstore.io/c/atlyss/p/BLKNeko/AtlyssExecuteHPIndicator/)
- Error spam, author was made aware.
```
[Error  : Unity Log] MissingFieldException: Field not found: bool .ScriptableCreep._isElite Due to: Could not find field in class
Stack trace:
AtlyssExecuteHPIndicatorMod.AtlyssExecuteHPIndicatorPlugin.FixedUpdate () (at <7c75e8558001473c882405fcfe4ea7f8>:0)
```
### [**ServerAnnouncements**](https://thunderstore.io/c/atlyss/p/Eleen/ServerAnnouncements/)
- Mirror changes made this start throwing out errors when entering or exiting servers (which singleplayer counts as).
```
[Error  :Server Announcements] DelayedInitialize init error: Method not found: Mirror.NetworkConnection Mirror.NetworkClient.get_connection()

[Error  : Unity Log] MissingFieldException: Field not found: int Mirror.NetworkConnection.connectionId Due to: Could not find field in class
Stack trace:
(wrapper dynamic-method) AtlyssNetworkManager.DMD<AtlyssNetworkManager::OnServerDisconnect>(AtlyssNetworkManager,Mirror.NetworkConnectionToClient)
Mirror.NetworkManager.StopClient () (at <d51247548c3d43f8afa122b20bfc57ab>:0)
Mirror.NetworkManager.StopHost () (at <d51247548c3d43f8afa122b20bfc57ab>:0)
OptionsMenuCell+<Init_SaveQuitGame>d__35.MoveNext () (at <80981963b5174cdcacde983b4ab5506e>:0)
UnityEngine.SetupCoroutine.InvokeMoveNext (System.Collections.IEnumerator enumerator, System.IntPtr returnValueAddress) (at <f54de29543b44ca89695b41bc5ecd6e0>:0)

[Error  : Unity Log] MissingFieldException: Field not found: int Mirror.NetworkConnection.connectionId Due to: Could not find field in class
Stack trace:
(wrapper dynamic-method) AtlyssNetworkManager.DMD<AtlyssNetworkManager::OnServerDisconnect>(AtlyssNetworkManager,Mirror.NetworkConnectionToClient)
Mirror.NetworkManager.StopClient () (at <d51247548c3d43f8afa122b20bfc57ab>:0)
Mirror.NetworkManager.OnApplicationQuit () (at <d51247548c3d43f8afa122b20bfc57ab>:0)
```
### [**AtlyssGLTF**](https://thunderstore.io/c/atlyss/p/Marioalexsan/AtlyssGLTF/) - ([Github](https://github.com/Marioalexsan/AtlyssGLTF))
- Unknown, author was made aware.
```
[Warning:  HarmonyX] AccessTools.DeclaredMethod: Could not find method for type Unity.Burst.BurstCompiler and name Compile and parameters (object, bool)
[Error  : Unity Log] ArgumentException: Undefined target method for patch method static bool Marioalexsan.AtlyssGLTF.HarmonyPatches.BurstRemove::Prefix(object delegateObj, Void*& __result)
Stack trace:
HarmonyLib.PatchClassProcessor.PatchWithAttributes (System.Reflection.MethodBase& lastOriginal) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
Rethrow as HarmonyException: Patching exception in method null
HarmonyLib.PatchClassProcessor.ReportException (System.Exception exception, System.Reflection.MethodBase original) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.PatchClassProcessor.Patch () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.<PatchAll>b__11_0 (System.Type type) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.CollectionExtensions.Do[T] (System.Collections.Generic.IEnumerable`1[T] sequence, System.Action`1[T] action) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.PatchAll (System.Reflection.Assembly assembly) (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
HarmonyLib.Harmony.PatchAll () (at <474744d65d8e460fa08cd5fd82b5d65f>:0)
Marioalexsan.AtlyssGLTF.AtlyssGLTF.Awake () (at D:/repos-atlyss/AtlyssGLTF/AtlyssGLTF/AtlyssGLTF.cs:110)
UnityEngine.GameObject:AddComponent(Type)
BepInEx.Bootstrap.Chainloader:Start()
UnityEngine.Application:.cctor()
Mirror.ThreadLog:Initialize()
```