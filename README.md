# Defying the Hero Cycle

**Genre:** LitRPG / Progression Fantasy / Settlement Building
**Status:** Part 1 Complete (~68,000 words)

## Logline
In a world designed as a tutorial for human heroes, a reincarnated corporate administrator is reborn as a fragile kobold and discovers the ultimate system-breaking exploit: civilization. 

## The Premise
The System doesn't hate monsters; it relies on them. Monsters are supposed to spawn, fight chaotically, hoard minor loot, and die predictably to feed the "Hero Cycle"—the progression engine for human adventurers. 

Krixa, a former human CEO/Accountant reincarnated as a Level 1 Kobold Runt, refuses to play the victim. Using her corporate logistics and administrative ruthlessness, she begins organizing her feral tribe. She centralizes the food supply, establishes a rule of law, and implements structural defenses. 

But her actions trigger a hidden mechanic: **Civic XP**. The System recognizes organized civilization not as a valid monster tactic, but as a cataclysmic virus that threatens the entire Hero Cycle. When monsters build cities, they stop being loot piñatas and become geopolitical powers. 

To survive the escalating "Correction Events" sent by the System to purge her anomaly, Krixa must transform the weakest creatures in the dungeon into an unstoppable, industrialized empire, defying the system's intended narrative.

## Key Mechanics
- **The Anomaly Score:** A measure of how drastically Krixa is breaking the intended gameplay loop. As the score nears 100, the System triggers deadly, targeted Correction Events to purge the settlement.
- **Civic XP:** Experience gained not through combat, but through establishing laws, farming, and infrastructure. It is the core progression engine of the settlement, allowing advancement through stages (Den -> Village -> Town).
- **The Law Tree:** A branching system of edicts (e.g., *The Meat Tithe*, *Hazard Pay*, *Militia Doctrine*) that provide powerful structural buffs but often trade away raw feral combat effectiveness (Predation Bonus) or provoke internal political friction.
- **Founder Authority:** Krixa's administrative power to enforce the laws, balanced delicately against the physical might of the military caste (the Warlord) and the population/social requirements of the nurseries (the Broodmother).

## Directory Structure
- `Manuscript/Novel/Drafts/`: Contains the raw Markdown chapters broken down by Part.
- `Manuscript/Novel/Compiled/`: Output directory for the compiled manuscript.
- `story_profile.md` / `guidelines_the_founders_curse.md`: Core world-building, mechanics, and chapter outlines.
- `CompileNovelMd.ps1`: PowerShell script to compile individual chapter Markdown files into a single manuscript.
- `WordCountNovelMd.ps1`: PowerShell script to calculate and verify word counts across all drafts.

## Current Progress
- **Part 1 (Chapters 1-35):** Completed. Concludes with Krixa surviving a Gold Rank audit, establishing the "Dragon Defender" myth by accidentally waking a true Apex entity, and upgrading the settlement to the "Town" stage, forcing the local human powers to recognize them as an actual faction rather than a feral spawn point.

## Compiling the Novel
To compile the current draft into a single cohesive Markdown file, run the included PowerShell script from the root directory:

```powershell
.\CompileNovelMd.ps1
```
The compiled output will be generated as `Manuscript\Novel\Compiled\Defying the Hero Cycle - Compiled Draft.md`.
