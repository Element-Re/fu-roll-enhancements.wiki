Most of FU Roll Enhancements' features come into play when using a character sheet item, based on the item's configuration.

## Auto Target
Auto Targeting must be explicitly enabled and configured on a per-item basis. For most items, this can be done by editing the item itself and adjusting the Auto Target settings under the "Attributes" Tab.

### Options
* **Enable?**: This must be checked to trigger Auto Targeting for this item.
* **Repeat Targets?** For the case of items that can have more than one Max Targets (see below), this enables Auto Targeting to possibly select the same valid target more than once. Normally, once a target is selected for a single roll, it is removed from the pool of valid targets. Most items will not need this, but it is useful in very specific cases.
* **Target Type:** This controls what Auto Targeting considers a valid target. In all cases, targets are selected from tokens on the scene based on their disposition, and in most cases, tokens representing actors with the default 'KO' active effect are treated as untargetable.
  * **Enemies:** Selects targets from tokens of the opposite disposition. In other words, **Hostile** tokens will target **Friendly** tokens and vice versa. Will also prioritize valid targets that have inflicted the rolling actor with a valid "Provoked" active effect (see below).
  * **Enemies (Melee):** As **Enemies**, but tokens representing actors with the default 'Cover' and 'Flying' active effects are treated as untargetable.
  * **Enemies (Melee + Flying):** As **Enemies**, but tokens representing actors with the default 'Cover' active effect is treated as untargetable.
  * **Allies:** Selects targets from other tokens of the same disposition. In other words, **Hostile** tokens will target other **Hostile** tokens, and **Friendly** tokens will target other **Friendly** tokens.
  * **Self:** Targets only the token of the rolling actor itself, if present. This ignores the "Max Targets" setting (see below) and most other restrictions.
  * **Allies and Self:** As allies, but also considers the token of the rolling actor itself as a valid target, if present.
  * **All:** Selects targets from all **Hostile** and **Friendly** tokens.

![image](https://github.com/user-attachments/assets/2249d2be-f8e9-412b-8d75-aae8ce6c04df)

*In this example, the item is configured to automatically select at most one valid target from all enemies present in the scene.*

**NOTE:** At the time of this writing, there is a known issue where some item types don't have an Attributes tab and thus do not show the Auto Target settings when editing the item. This will be addressed in a later update, but it is still possible to configure Auto Targeting for such items at the time of rolling by pressing the "Show Auto Target Dialog" hotkey (see below).

### Neutral and Secret Tokens

Because Fabula Ultima conflicts are always between two clearly delineated sides, **Neutral** and **Secret** disposition tokens are never selected as valid targets, though they can Auto Target other tokens. They are useful to represent NPCs that are present in the scene on the sidelines but are not full participants in the conflict, or things like environmental hazards that cannot be targeted directly.

* **Neutral** tokens treat **Friendly** tokens as allies and **Hostile** tokens as enemies.
* **Secret** tokens treat **Hostile** tokens as allies and **Friendly** tokens as enemies.

## Auto Spend
By default, the Auto Spend feature is able to parse the regular MP cost of spell items, even detecting if the spell cost is variable based on the number of targets.