Related tag: #canon 

---
 A typical creature in the game world has an alignment, which broadly describes its moral and personal attitudes. Alignment is a combination of two factors: one identifies morality (good, evil, or neutral), and the other describes attitudes toward society and order (lawful, chaotic, or neutral). Thus, nine distinct alignments define the possible combinations.

Noted: While this section may seem unnecessary, unimportant and skippable for most players, it can be quite rewarding if you are paying attention. This game, which is built on [Imaginary engine], where your actions and choices during the gameplay can affect you with both consequences and different approaches and even your Reputation, which your Alignment can also contribute.

**Reputation** serves as a dynamic measure of a character's standing within the game world, reflecting the consequences of their actions and decisions. This system influences how NPCs and Factions perceive and interact with the player, often unlocking or restricting quests, altering dialogue, and affecting prices or services. For instance, with specific actions like heroic deeds or evil acts, the character's score is adjusted accordingly. A high reputation might grant discounts in shops or access to exclusive quests, while a low reputation could lead to suspicion or hostility from NPCs. However, it can work even the opposite way; finding yourself encountering one of the gang leaders while having a high reputation usually ends up leading to an assault with them regardless of your decision in most cases, and having a low reputation while doing shady activities may be an ideal thing to gain trust from the villain and open a lot of options and opportunities for you to achieve your goal in your way. This aims to be a system where moral choices directly impact the player's reputation, influencing the game's narrative and character relationships. These mechanics encourage players to consider the ethical implications of their choices, adding depth and realism to the gaming experience.

### 2. Numerical Reputation System

Use a score system, often ranging from -100 (hostile) to +100 (ally), or even 0–5 tiers.  
Each action adds/subtracts points.

Reputation Score Reaction: -100 to -51 Kill on sight / raiders attack

-50 to -1 Hostile, refuse trade/talk

0 to 24 Neutral

25 to 74 Friendly, open trade/quests

75 to 100 Ally, special buffs/discounts

You could also name levels: Hostile > Wary > Neutral > Trusted > Champion

### 3. Triggers & Effects

Reputation should change based on player actions like:

Completing quests for faction +10–30

Killing faction members -20 per kill

Donating rare items +15

Stealing, betraying, lying -10 to -40

Defeating rival factions +10

Saving town from monster raid +50

Since you're inspired by roguelikes and RNG-heavy design, here's how you can layer that in:

---
### 1. Procedural Reputation Effects

- Reputation effects vary per run or world seed.
    
- A faction may be noble in one run and corrupt in another.
    
- Builds replay value: “I joined the Crimson Blades this run, but they were purging towns in my last run.”
    

### 2. Time-Based Decay

- Reputation fades over time unless maintained.
    
- Especially cool in roguelikes: actions must be reinforced.
    

### 3. Random Encounters React to Reputation

- Bandits ignore you if you're feared.
    
- Wandering healers offer help if you're known to spare enemies.
    
- Mercenaries hunt you down if your rep drops too low.
    

### 4. Permadeath Memory

- Reputation doesn’t reset on death (if you use a persistent world).
    
- Or: Reputation is stored in faction memory, not the player character.  
    "Your name is forgotten... but your symbol is feared."
    

Add mechanical rewards to reputation to reinforce its importance:

Reputation Level Unlocks Friendly Access to faction hub, basic quests, minor buffs Ally Special equipment, trusted NPCs, discounts Champion Legendary quests, rare loot, faction mounts/pets

Also:

- Unique dialogue and lore access
    
- World changes (faction helps in battles, builds structures, sends NPCs)
    

Let’s say the player meets an NPC who belongs to the Forest Kin.

🌿 Elder Maru: "I smell ash on your cloak. You've burned more than branches, haven't you?" ➤ If Reputation > 50: "But I also smell kindness. You’ve healed the glade. You’re welcome among us." ➤ If Reputation < 0: "Begone, fire-starter. The forest will not forgive you."

  

- A ReputationManager system (with methods to add/remove rep, check thresholds)
    
- A Factions database (name, alignment, reactions)
    
- NPC and quest logic that checks faction reputation
    
- UI to display reputation and feedback
    

Would you like help designing the code or scripting part of this? Or maybe we could build a sample faction reputation tree?

**