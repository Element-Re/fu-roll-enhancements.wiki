New to version 3 is the **Target Guide**, an optional new step in the Auto Target workflow that allows the user the chance to review and potentially modify Auto Target results before they are finalized. In order to use the Target Guide, you must set the Auto Target Mode to "Guided" in the module settings. Then, every time an item is rolled that supports Auto Targeting, you will be presented with the Target Guide window.

<img width="616" height="384" alt="image" src="https://github.com/user-attachments/assets/6cd0a412-899b-44a1-9d93-7477fcfd05d1" />

## Pending Targets and the Target Pool
**Pending Targets**

<img width="200" height="197" alt="image" src="https://github.com/user-attachments/assets/585f7f7d-3c46-489a-9248-40cf0c2a3d7a" />

**Target Pool**

<img width="388" height="192" alt="image" src="https://github.com/user-attachments/assets/97c30b74-3357-4162-80b2-f30bc7cbbe06" />

***
The main part of the Target Guide window is taken up by the list of **Pending Targets** and the **Target Pool**. When the Target Guide is first presented, the Pending Targets list is pre-populated with the targets that the Auto Target engine would originally have picked.

Clicking on a target in the Target Pool will add it to the Pending Targets list if it's not already there, and clicking on a target in the Pending Targets list will remove it from the list. Additionally, target entries can be dragged and dropped onto each other, with the result being based on where the target was dragged from and dropped to:
- **Pending Targets :arrow_right: Pending Targets:** Swaps the dragged target's position with the dropped targets position within the Pending Targets list.
- **Target Pool :arrow_right: Pending Targets:** Inserts the dragged target into the Pending Targets list at the dropped position.
- **Pending Targets :arrow_right: Target Pool:** Replaces the dragged target in the Pending Targets list with the dropped target.

### Target Tiers
<img width="361" height="32" alt="image" src="https://github.com/user-attachments/assets/e163cbd8-bd4b-494c-889c-09af8b4e2f59" />

Each target in the Target Pool is assigned one of four color-coded tier classifications that indicate how valid or prioritized that target is by the engine.

1. **Priority:** The target is recognized as one of the highest priority targets, for example due to the Provoke effect. The engine selects from Priority targets first when populating the initial Pending Targets list.
2. **Recommended:** The target was selected by the Auto Target engine (i.e. randomly) from among all the other valid targets and appeared in the initial list of Pending Targets.
3. **Valid:** The target was not originally selected by the Auto Target engine, but is otherwise considered a valid target.
4. **Invalid:** The target is considered invalid by the Auto Target engine, for example because the roll is for a **melee attack** and the target has **flying**, or because the target is not the right faction.

Note that once the Auto Target engine is done populating the initial Pending Targets list, these classifications are for informational purposes only, and the user becomes the ultimate authority on which targets will be selected.

### Target Selection Process
The way the Auto Target engine selects initial Pending Targets for the Target Guide is actually very simple.

* First, it identifies targets that are valid according to the type of roll and the status of the target.
* Then, among these valid targets, it looks for targets to mark as priority (for example, due to the Provoke effect).
* Next, it randomly sorts the entire target pool.
* Next, it looks for Priority targets, preferring ones that are towards the start of the sorted target pool, and adds them to the Pending Targets list.
* Finally it looks for Valid targets, preferring ones that are towards the start of the sorted target pool, and adds them to the Pending Targets. These targets are also classified as Recommended in the Target Pool.

The process above continues until enough targets have been selected to satisfy to the initial maximum targets limit set by the Auto Target engine, which is based on the item; *or* until the Target Pool is exhausted of Valid targets.

### Excluded Targets
At present, scene tokens that are hidden, have the **KO** or **Untargetable** effects, or do not have the **Friendly** or **Hostile** dispositions are completely excluded from the Auto Target workflow and will not be presented in the Target Guide.

## Actions
* **Reset:** Resets the Pending Targets list to its state when the Target Guide was first opened (i.e. containing the Target Engine's original recommended targets).
* **Recommended:** Proceed with the Target Engine's original recommended targets, regardless of modifications.
* **Finalize:** Finalize and proceed with the current list of Pending Targets.
* **Skip:** Skip the Auto Target workflow entirely and keep the user's targets already selected on the canvas.

## Options
* **Sort by Tier?:** Sort targets in the target pool such that higher priority tiers are at the top of the list, and so on.
* **Repeat Targets?:** Allow selecting the same target more than once (requires more than 1 Max Targets).
* **Max Targets:** The maximum number of targets the Target Guide expects. This field is purely informational unless Repeat Targets is enabled.

### About Repeat Targeting
The Repeat Targets setting matches the same option in the Target Configuration for a given item, and is an experimental feature for edge case targeting scenarios. Most users won't need this, but if you want to try it out, here's a brief explanation of how it works.

When Repeat Targets is enabled, the Target Guide will generate additional target entries for each target in the target pool, such that each target has a number of entries equal to the current number of Max Targets.

If these additional targets are added after the Target Guide is first presented, then these additional targets are inserted at random points, and may appear before already-selected targets in the Pending Targets List. In such a case, the Pending Targets list will not be updated automatically and the user is expected to modify it as they see fit.

***

<img width="610" height="670" alt="image" src="https://github.com/user-attachments/assets/9a82816d-3685-412d-ba9a-a6cd761b1635" />

***

**Please note that repeat targeting is for display purposes only and has no mechanical effect as far as the system is concerned. If a target is selected multiple times, it's up to the user to determine what that means for a given roll and what action to take as a result.**

