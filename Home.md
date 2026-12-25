# Cypher (Unofficial)

A short guide for a table that knows the Cypher rules. The system shows every sum, cost and rule, and every value it changes can be edited by hand on the sheet.

## Setup

**Game Settings → Configure Settings → Cypher (Unofficial)** (GM):

- **Rules:** the world's genre, the optional rules and the Magic and Horror add-ons. Choosing a new genre offers the rules it suggests.
- **Automation:** what the system applies on its own. **Assisted** (default): your clicks on your own sheet apply their costs; a die result that changes a sheet waits for a button on the card. **Automated**: those buttons apply themselves. Social choices (intrusions, rerolls, verdicts) are always buttons.
- **Content Sources:** which Item compendia feed creation and the pickers. **Cypher table:** the RollTable for random cyphers.

The system ships with no content. The free [Cypher Reference Content](https://github.com/alpisteM/cypher-crd) module adds the Cypher Reference Document's descriptors, types, foci, species, abilities, skills, equipment and cyphers (install URL `https://github.com/alpisteM/cypher-crd/releases/latest/download/module.json`). Or create descriptors, species, types, foci, abilities, skills, equipment, cyphers and artifacts as Items, or use a content module. A type, focus, descriptor or species lists what it grants in Edit mode: drop abilities and items on those lists. **Browse** (Compendiums tab, or Shift+B) opens the Compendium Browser.

## Characters

- **Creating:** a new character opens the creation wizard (Sentence, Pools, Skills, Equipment, Summary). Warnings never block. Dropping a descriptor, species, type or focus on the sheet applies its benefits; removing it reverses them.
- **Play / Edit:** the lock switch among the window buttons (or Shift+E). Play keeps Pools editable; Edit unlocks everything.
- **Wounds and recovery:** click a box to take or heal a wound. **Rally**, **Treat** and the recoveries are in the portrait column; the recovery card splits the points across the Pools.
- **Items:** click a name to expand it, the icon to use it, right click (or ⋮) for the menu.
- **Advancement:** four advancements per tier, then the next tier.
- **Superheroes:** a type with a rank asks for the Superheroics Pool and shows the Superhero panel; power shifts become rows in the task dialog.

## Rolling

Every roll opens the **task dialog**: stat, difficulty, skill, assets, Effort and extra steps, with a live preview. Rule rows (weapon, armor, wounds, power shifts, effects) can be ticked or unticked. Alt+click rolls without the dialog.

- A roll from the sheet starts with the difficulty not announced: the GM picks the verdict on the card.
- The card offers Apply damage, minor or major effects, **Reroll** and **GM intrusion**.
- The GM's **Roll Request** (token tools) asks named characters for a roll.

## Party

The **Party** actor shows the group's Pools, wounds, recoveries and XP, story awards, the Roll Request and the **Items** tab, where players claim revealed items. Tick a character's card, or **Select all**, to mark them: the GM's buttons act on the marked ones, or on everyone when nobody is marked.

## Effects

The **Effects** tab lists Active Effects with an on/off switch. An item's effect works only while the item is equipped and not depleted.

- **Numbers:** Pool maximums, Edge, Effort, wound boxes, the recovery bonus and the cypher limit (NPC: level, Armor, health).
- **Rolls:** Ease, Hinder, Asset and Damage add a row to the task dialog. The key picks the rolls: `all`, a stat, `defense`, `attack`, `initiative`, `item`, or a skill name.
- **Conditions** on the token HUD: Dazed, Stunned, Poison, Disease, Paralysis.

## NPCs and vehicles

- **NPC:** target PCs and click an attack; each gets a card with their defenses. Damage comes from the attack's card, or from the damage button on the NPC's row in the combat tracker; Armor is taken off either way.
- **Vehicle:** a level, Armor and parts. Each part has its own damage button and breaks at 0.

## By hand

Anything rare or decided by the GM has no feature of its own. Where a rule is unclear the system follows its own reading; the book always wins.
