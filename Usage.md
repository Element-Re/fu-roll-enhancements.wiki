Most of FU Roll Enhancements' features come into play when rolling a character sheet item, based on the item's configuration.

# Workflow
When an item is rolled, FU Roll Enhancements hooks into the roll process. The following diagram is a simplified representation of the entire workflow:
 
```mermaid
flowchart LR;
subgraph fu_re [FU Roll Enhancements module]
    direction TB
    AT["`Auto Target identifies possible targets`"]
    AS["`Auto Spend attempts to spend resources`"]
    Finalize_Targets["`Targets selected by **Auto Target** are finalized`"]
    AT-->AS
    AS-->Finalize_Targets
end
subgraph item_macro_1 [Item Macro module]
    Item_Macro_Pre["`Execute macro, passing the #quot;pre#quot; event`"]
end
subgraph project_fu [Project FU system]
    direction TB
    Roll["`Roll is passed off and handled by the system`"]
end
subgraph item_macro_2 [Item Macro module]
    direction TB
    Item_Macro_Post["`Execute macro, passing the #quot;post#quot; event`"]
end
fu_re --> item_macro_1 --> project_fu --> item_macro_2
```
Some steps may be skipped if they are disabled in the world or client settings, and some steps may cancel the workflow, such as when **Auto Spend** detects that the actor is unable to afford an item's resource cost.

# Auto Target
Auto Targeting must be enabled in the settings menu and configured on a per-item basis. For most items, this can be done by editing the item itself and adjusting the Auto Target settings under the "Attributes" Tab. In most cases, targets are selected from tokens on the scene based on their disposition, and tokens representing actors with the default 'KO' active effect are treated as untargetable and ignored.

## Settings
* **Enable?**: This must be checked to trigger Auto Targeting for this item.
* **Repeat Targets?** For items configured with Max Targets of 2 or more, this enables Auto Targeting to possibly select the same valid target more than once. Normally, once a target is selected for a single roll, it is removed from the pool of valid targets. Most items will not need this, but it is useful in very specific cases. Repeated targets will be reported in the Auto Target results with an indicator like (x2) or (x3), but it is up to you to decide how to act on this information.
* **Target Type:** This controls what Auto Targeting considers a valid target. It can be set to one of the following options:
  * **Enemies:** Selects targets from tokens of the opposite disposition. In other words, **Hostile** tokens will target **Friendly** tokens and vice versa. Will also prioritize valid targets that have inflicted the rolling actor with a valid "**Provoked**" active effect ([see below](https://github.com/Element-Re/fu-roll-enhancements/wiki/Usage#provoke-and-force-targeting)).
  * **Enemies (Melee):** As **Enemies**, but tokens representing actors with the default **Cover** and **Flying** active effects are treated as untargetable, *unless* the rolling actor also has the **Flying** active effect, in which case only tokens with the default **Cover** effect are treated as untargetable.
  * **Enemies (Melee + Flying):** As **Enemies**, but tokens representing actors with the default 'Cover' active effect is treated as untargetable.
  * **Allies:** Selects targets from other tokens of the same disposition. In other words, **Hostile** tokens will target other **Hostile** tokens, and **Friendly** tokens will target other **Friendly** tokens.
  * **Self:** Targets only the token of the rolling actor itself, if present. This ignores the "Max Targets" setting and most other restrictions.
  * **Allies and Self:** As allies, but also considers the token of the rolling actor itself as a valid target, if present.
  * **All:** Selects targets from all **Hostile** and **Friendly** tokens.
* **Max Targets:** Limits the number of targets selected. Leaving this blank or setting to zero means no limit, and all valid tokens for the chosen Target Type will be selected for targeting. Otherwise, as many valid tokens as possible will be randomly selected for targeting based on the other Auto Target settings.

![image](https://github.com/user-attachments/assets/2249d2be-f8e9-412b-8d75-aae8ce6c04df)

*In this example, the item is configured to randomly choose at most one valid target from all enemies present in the scene.*

**NOTE:** At the time of this writing, there is a known issue where some item types don't have an Attributes tab and thus do not show the Auto Target settings when editing the item. This will be addressed in a later update, but it is still possible to configure Auto Targeting for such items at the time of rolling by pressing the "Show Auto Target Dialog" hotkey ([see below](https://github.com/Element-Re/fu-roll-enhancements/wiki/Usage/_edit#dialogs)).

## Provoke and Force Targeting

Auto Target is able to use the Active Effects system to support skills like **Provoke** that force an NPC attacker to include the provoker as a target. If you are on Project FU `v2.4.0` or later, you can use this feature by adding the inline effect tag `@EFFECT[provoked]` to the description of an item (or add it through the Project FU Text Commands menu under `Active Effect > Effect Type: Boon and Bane > Effect: Provoked`.

![image](https://github.com/user-attachments/assets/be513f57-9920-43c8-8dd8-26cc95fc52bf)

If you are on Foundry v12 or greater, you can also create a custom effect and directly add the Provoked status condition, which should cause your effect to behave the same way as the stock Provoked effect that comes with Project FU.

![image](https://github.com/user-attachments/assets/7b5ff5cf-4d19-4408-bee9-89a3616eb0c5)

Once the inline effect is added to the item's description, you can then apply the effect to the provoked actor from the item with the provoked effect, so long as it is on an actor's sheet. If done correctly, the provoked target should have an Active Effect with a source/origin indicating the item on the provoking actor.

![image](https://github.com/user-attachments/assets/3542b661-b582-4a21-9d89-92fab6da98c4)

![image](https://github.com/user-attachments/assets/58cbeec3-b49a-4e44-87b3-38e00c1f76f0)

Now when attacking, Auto Target should prioritize the provoker if possible when selecting targets, indicating this by marking the target as (Provoked).

![image](https://github.com/user-attachments/assets/e88ea218-100b-45f8-8547-27f5725c3205)

## Neutral and Secret Tokens

Because Fabula Ultima conflicts are always between two clearly delineated sides, only **Friendly** and **Hostile** disposition tokens are ever considered valid targets. **Neutral** and **Secret** disposition tokens are never chosen as valid targets, though they can Auto Target other tokens. They are useful to represent NPCs that are present in the scene on the sidelines but are not full participants in the conflict, or things like environmental hazards that cannot be targeted directly.

* **Neutral** tokens treat **Friendly** tokens as allies and **Hostile** tokens as enemies.
* **Secret** tokens treat **Hostile** tokens as allies and **Friendly** tokens as enemies.

# Auto Spend
When Auto Spend is enabled, by default it attempts to parse the MP cost of spell items, even detecting if the spell cost is variable based on the number of targets, though this behavior can be overridden on an individual basis. 

## Settings
* **Enabled?/Override Spell MP Cost?:** Varies based on item type.
  * For non-spell items, this enables triggering Auto Spend when the item is rolled.
  * For spell items, this instead overrides the default Auto Spend behavior, using the input values instead of trying to parse the spell MP cost.
* **Cost:** The amount of the resource type to spend.
  * Setting to zero also disables Auto Spend behavior. Useful for disabling Auto Spend for spells.
* **Resource Type:**
  * Mind Points
  * Inventory Points
  * Hit Points
  * Zenit
  * Fabula Points/Ultima Points
* **Per Target?:**
  * If enabled, the final cost will instead be a multiple of the input Cost based on the number of targets. If no targets are set, no MP will be spent.

![image](https://github.com/user-attachments/assets/72465287-627e-4ed8-827d-bf6cb0788a5f)

*In this example, the item is configured to automatically spend **3 Inventory Points** whenever the item is rolled.*

When **Auto Spend** detects that an actor does not have enough resources to pay for a cost, it cancels the roll and notifies the player or GM that initiated it. A cost can be ignored on a one-time basis with the **Auto Spend** dialog ([see below](https://github.com/Element-Re/fu-roll-enhancements/wiki/Usage#dialogs)).

# Dialogs
Both **Auto Target** and **Auto Spend** settings can be tweaked on the fly with dialogs by pressing a hotkey while initiating a roll. The default hotkeys are:

* **Auto Target** dialog: **[T]** key
* **Auto Spend** dialog: **[R]** key

These can be configured in the **Configure Controls** menu accessible from the **Game Settings** tab in the right sidebar.
Pressing multiple keys shows each dialog one after the other. The keys do not need to be held after initiating the roll.

## Dialog Options
The following options apply both **Auto Spend** and **Auto Target** dialogs.
* **Target/Spend**: Adjust the settings for the current roll only.
* **Update and Target/Update and Spend:** Adjust the settings for the current roll *and* update the item to use the given settings for subsequent rolls.
* **Skip:** Ignore settings and skip **Auto Target** or **Auto Spend** behavior for the current roll.
* **Disable:** Ignore settings and disable **Auto Target** or **Auto Spend** for the current roll and all subsequent rolls.
* **Close:** Closing a dialog cancels the roll entirely.

![image](https://github.com/user-attachments/assets/b532ce3d-ec15-4149-adda-73c0bdfda425)
![image](https://github.com/user-attachments/assets/3dd2e015-5cd3-4f03-a658-d7ae45e6d14a)