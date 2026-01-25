- **1 Form passive** (defining your combat identity).
- **3 General passives** (Feats).
- **1–2 Equipment passives** (synergy spicing).
- **1 Race passive** (flavor + baseline).➡️ That means a typical player runs with **6–7 total passives active**. Manageable, but _can_ get cluttered if each has big effects.

**1. Passive Slot UI**

- Split into categories → so players instantly see _where_ each passive comes from.

- Form Slot (icon with stance/weapon)
- Feats Slots (3, small icons grouped together)
- Equipment Slots (hover tooltip shows which gear grants it)
- Race Slot (small, tucked at character portrait)

- This makes it **digestible at a glance** instead of one giant passive soup.

---

**3. Synergy Highlights**

- In the passive menu, automatically show **highlighted combos**.

- Example: _“Your Form passive interacts with Equipment passive X for bonus effect.”_

- Helps new players notice depth without having to theorycraft spreadsheets.

---

**4. Rotation-Friendly Design**

- To prevent clutter, **each passive should trigger on different conditions**:

- Race passive = always active / baseline.
- Form passive = combat-defining playstyle.
- Feats = situational (crit, dodge, kill).
- Equipment = spice (elemental, support twist).

- Result: They rarely overlap/confuse.

---

**⚙️** **Developer-Side Management**

**1. Power Budgeting**

- Think of every build as having a “passive power pie.”
- Each passive adds a slice, but you decide how much weight each category gets:

- Race = 10% (flavor)
- Form = 40% (core identity)
- Feats = 30% (player choice/flex)
- Equipment = 20% (situational twist)

- Prevents runaway stacking because you never give _all categories max-tier impact_.

---

**2. Scaling Controls**

- Equipment passives: avoid permanent %, lean on **conditional triggers** (crit, dodge, on-kill).
- Feats: give strong effects, but **small numbers** (so synergy matters more than raw stats).
- Form: allow the “biggest” impact, since players only have 1.
- Race: stay thematic, evergreen, not overpower.

---

**3. Rotation Through Seasons/Events**

- Instead of flooding the system with 200 passives, rotate **event passives** each year.
- Retired passives → return as rare finds, achievements, or special vendors.
- Keeps number of “active” passives players juggle at once limited.

---

**4. Design Rule of Thumb**

- Every passive should do **one clear thing** (not 3 effects at once).
- Example:

- ❌ Bad: “Critical hits give you +10% damage, restore stamina, and heal allies.”
- ✅ Good: “Critical hits restore stamina.” (then another passive elsewhere can expand crit → damage)

- Simplicity per passive prevents cognitive overload when 6 are stacked.

---

**🎯** **End Result**

With this structure:

- Players run ~6 passives, but each has a clear role.
- UI grouping + keywords + synergy hints keep things **digestible**.
- As a dev, you avoid **effect bloat** by budgeting power & sticking to “one passive = one idea.”

---

**Swordsman (Human Race)**

**🧬** **Race Passive (1 slot)**

**Human – Adaptability**

- _When below 50% HP, gain +5% damage resistance._  
    _(Baseline, always on. Doesn’t overwhelm other passives.)_

---

**🥋** **Form Passive (1 slot)**

**Sword Form – Flowing Strikes**

- _Every 3rd consecutive sword hit grants Empower (+10% attack speed for 5s)._  
    _(Defines combat identity → encourages aggressive combos.)_

---

**📜** **Feats (3 slots)**

1. **Precision Training**

- _Critical hits restore 5 stamina._  
    _(Sustain feat, feeds into keeping combos going.)_

3. **Opportunist**

- _Dodging an attack grants +15% crit chance on your next strike._  
    _(Defensive → offensive flow, rewards skillful timing.)_

5. **Executioner’s Focus**

- _When an enemy drops below 20% HP, your damage to them increases by 10%._  
    _(Closer role, fits swordsman fantasy.)_

---

**🛡****️ Equipment Passives (2 slots)**

1. **Blade of Ember (Weapon)**

- _Sword crits inflict Burn for 3s._  
    _(Adds spice → pairs with crit feats.)_

3. **Champion’s Amulet (Accessory)**

- _Killing an enemy grants +5% move speed for 10s._  
    _(Small mobility buff to keep fights flowing.)_

--- **Swordsman – Defensive/Tank Loadout**

**🧬** **Race Passive**

**Human – Adaptability**

- _When below 50% HP, gain +5% damage resistance._

---

**🥋** **Form Passive (Sword Form – Guardian Stance)**

- _Blocking an attack grants +10% damage reduction for 5s._  
    _(Rewards players who time guard correctly, making defense active not passive.)_

---

**📜** **Feats (3 slots)**

1. **Iron Will**

- _When you take more than 20% of your HP in a single hit, heal 8% of max HP over 6s._

3. **Bulwark**

- _Allies within 10m take 5% less damage while you are blocking._

5. **Steadfast**

- _CC (stuns, knockdowns) duration reduced by 25%._

---

**🛡****️ Equipment Passives**

1. **Towerbreaker Shield (Weapon-slot item)**

- _Blocking an attack emits a shockwave, dealing minor AoE damage._

3. **Stoneheart Pendant (Accessory)**

- _Each time you are healed, gain +2% damage reduction for 6s (stacks 3x)._

---

**Playstyle:**

- Core loop → Block well → trigger DR, trigger shockwaves.
- Feats keep you alive under burst & protect allies.
- Equipment ties into “anchoring” role: shockwaves + stacking DR.
- Still 6 passives, but feels entirely different from DPS build.

---

**⚔️** **Swordsman – Counter-Form Loadout**

**🧬** **Race Passive**

**Human – Adaptability**

- _When below 50% HP, gain +5% damage resistance._

---

**🥋** **Form Passive (Counter Form – Riposte Stance)**

- _Perfect parrying an attack grants +50% damage on your next strike._  
    _(Defines the whole form — high-risk, high-reward.)_

---

**📜** **Feats (3 slots)**

1. **Keen Reflexes**

- _Dodging or parrying at the last second restores 10 stamina._

3. **Retaliator**

- _Every time you parry, deal 5% of attacker’s HP as true damage (cap vs bosses)._

5. **Blood Debt**

- _When struck within 3s of missing a parry, your next attack heals you for 5% of damage dealt._

---

**🛡****️ Equipment Passives**

1. **Fangblade (Weapon)**

- _Critical hits apply a stacking bleed (0.5% max HP per sec, 3 stacks)._

3. **Echo Charm (Accessory)**

- _After a successful parry, your next ability costs 50% less stamina/mana._

---

**Playstyle:**

- Core loop → Read enemies → time parries → punish with Riposte buff.
- Feats make parries **resource-generating** (stamina), **extra damaging** (Retaliator), and give fallback sustain (Blood Debt).
- Equipment makes successful counters bleed and chain abilities for free.
- Feels **explosive & technical** compared to DPS or Tank — but not overwhelming in text.

---

⚖️ **Takeaway:**

- You still only juggle 6 passives total, but every loadout feels like a “subclass” on its own.
- Form defines the _skeleton_, feats flesh it out, equipment adds flavor, race ties it together.

---

**⚔️****Use Adjective + Noun Formula** (classic RPG/DnD style):

- _Mighty Grip, Iron Will, Keen Reflexes, Arcane Mind, Silver Tongue._
- Works universally and feels “right” to players.

2. **Borrow From Real-World/History**:

- _Spartan Resolve (CON), Da Vinci Insight (INT), Apollo’s Charm (CHA)._
- Especially cool if your world has myth/lore hooks.

4. **Look at Existing Reference Pools**:

- **DnD Feats** (tons of inspiration: Toughness, Alert, Lucky, Resilient).
- **Path of Exile keystones** (brilliant naming for unique effects: Iron Reflexes, Eldritch Battery).
- **MMOs** like WoW, GW2, or ESO (great for finding adjectives and verbs tied to fantasy combat).

6. **Use Tiered Naming** for upgrades:

- STR +1 = “Firm Grip” → STR +5 = “Mighty Grip” → STR +10 = “Titan’s Grip.”
- Keeps consistency while showing growth.

**✅** **Suggested Workflow For You**

- **Stat-only passives = numbers.** (super clean, saves time)
- **Unique/synergy passives = names.** (flavor + memorability)
- Keep a **naming template list** (Adjective + Noun combos) and just fill them in when you need.

---

**🎨** **Passive Naming Cheat Sheet**

**1. Adjectives (Power/Quality Descriptors)**

Use these for strength, resilience, agility, intellect, etc.

- Mighty
- Iron
- Savage
- Unyielding
- Swift
- Nimble
- Steadfast
- Relentless
- Arcane
- Cunning
- Feral
- Blessed
- Unbreakable
- Vicious
- Ancient
- Shadowed
- Sacred
- Burning
- Frozen
- Radiant
- Stalwart
- Keen
- Silent
- Ruthless
- Titan’s
- Serpent’s
- Guardian’s
- Infernal
- Celestial
- Primeval

---

**2. Nouns (Concepts/Body/Skill)**

Pair these with the adjectives to create the “meat” of the passive name.

- Grip
- Will
- Reflexes
- Mind
- Heart
- Instinct
- Endurance
- Fury
- Focus
- Stance
- Resolve
- Spirit
- Insight
- Edge
- Sight
- Tongue
- Step
- Guard
- Breath
- Hunger
- Blade
- Strike
- Touch
- Shell
- Oath
- Discipline
- Spark
- Wrath
- Clarity
- Presence

---

**3. Formula Examples**

- **Adjective + Noun**

- _Mighty Grip, Iron Will, Swift Reflexes, Arcane Insight._

- **Adjective + Body/Concept**

- _Frozen Heart, Burning Spirit, Shadowed Mind._

- **Mythic/Creature Adjective + Noun**

- _Serpent’s Fang, Titan’s Resolve, Celestial Spark._

---

**4. Stat Mapping (Quick Guide)**

Here’s how you can loosely align them to your **DnD stats (STR, DEX, CON, INT, WIS, CHA)** for consistency:

- **STR (Strength)** → _Mighty Grip, Savage Strike, Titan’s Fury_
- **DEX (Dexterity)** → _Swift Step, Keen Reflexes, Silent Edge_
- **CON (Constitution/Vitality)** → _Iron Will, Unyielding Guard, Stalwart Shell_
- **INT (Intelligence)** → _Arcane Insight, Cunning Mind, Primeval Spark_
- **WIS (Wisdom)** → _Sacred Clarity, Guardian’s Oath, Burning Presence_
- **CHA (Charisma)** → _Silver Tongue, Radiant Presence, Infernal Hunger_

---

**5. Upgrade System (Optional)**

If you want scaling names for tiers:

- Tier 1 → **Firm Grip** (+1–2)
- Tier 2 → **Mighty Grip** (+3–5)
- Tier 3 → **Titan’s Grip** (+6–10)

Keeps naming consistent while showing growth.

---

**💡** **How You Can Borrow From It Without Overcomplicating**

1. **Micro-Feats (Subclassing Lite)**
- Instead of a whole grid/tree, let each class have **3–4 signature Feats**, and the player picks _1_ at milestones.
- Example (Swordsman):

- _Iron Guard_ (tank, +block effectiveness)
- _Blade Dancer_ (mobility, +attack speed after dodge)
- _Executioner_ (crit-focused, bonus dmg on low HP enemies)👉 This gives variety without overwhelming passives.

3. **Visual Cool Without Complexity**

- You can still show a Feat “grid” or “slot” system in the UI, but cap it at 3–5 meaningful options.
- Keeps that “RPG weighty choice” feel without needing 100+ feats per class.

5. **Synergy With Forms/Feats**

- Instead of “Class Feats” being their own thing, they can be **unlockable upgrades** for your existing Feats.
- Ex: A Swordsman with _Second Wind_ Feat can upgrade it to “restore more HP if blocking.”

7. **Seasonal / Rotational Feats**

- To avoid bloat, not all class feats need to exist at once.
- You can rotate or tie special feats to world events, festivals, or raids.