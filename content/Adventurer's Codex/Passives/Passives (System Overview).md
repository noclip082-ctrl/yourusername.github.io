## I. Definition
**Passive Abilities** are persistent, automatically-applied effects that modify a character's performance, behavior, or interaction with game systems. They require no manual activation and remain in effect as long as their source conditions are met.

## II. Architectural Principles
The Passive Ability system is structured by **design function**, not power level or acquisition timing. Each category serves a discrete systemic role with clearly defined interaction boundaries. This separation ensures:
- Gameplay identity remains distinct from numerical scaling
- Long-term balance through structural isolation
- Predictable stacking and interaction behavior
- Clear progression signaling to players

**Core Tenet:** Passives are not equal in purpose—only in importance.

## III. Category Specifications
### 3.1 General Passives
[[General Passives]] are the primary vehicle for build diversity and mechanical expression. They should feel impactful without creating hard dependencies.

**Systemic Role:** Define character gameplay identity through conditional mechanics and behavioral rewards.

**Functional Characteristics:**
- Trigger-based or condition-based activation
- High impact on playstyle and tactical decision-making
- May interact with any game system (Stats, Equipment, Status effects)
- Limited equip slots to enforce build specialization

**Internal Classification:**
- **Behavioral Passives** — Reward specific player actions or playstyles
- **Systemic Passives** — Modify how core mechanics resolve or interact

**Design Examples:**
- _"After dodging, gain +10% Critical Chance for 10 seconds"_
- _"Critical hits cause Burn to trigger twice. At 10 Burn stacks, consume all stacks to resolve effects immediately"_

**Acquisition:** Core progression path. Unlock steadily through experience or minor quest completion. Designed to provide continuous sense of advancement.

### 3.2 Stat Passives
[[Stats|Stats Passives]] support vertical progression and build scaling without introducing mechanical complexity. These should feel like incremental power gains, not defining choices.

**Systemic Role:** Provide direct numerical scaling without altering gameplay logic or decision space.

**Functional Characteristics:**

- Always active (no conditional triggers)
- Pure numerical bonuses to character attributes
- Stack additively unless explicitly stated otherwise
- Intentionally neutral in presentation to avoid competing with General Passives for attention

**Display Format:**  `[Stat Name] +Value`

**Design Examples:**
- _[Critical Chance] +5%_
- _[Maximum Health] +120_
- _[Cooldown Reduction] +3%_

### 3.3 Equipment Passives
 [[Equipment Passives]] reinforce build direction without defining it. They should make items feel distinct and reward targeted farming.
 
**Systemic Role:** Provide situational benefits and light behavioral nudges that complement existing builds.

**Functional Characteristics:**
- Bound to specific equipment pieces (weapon, armor, accessory)
- Removed or replaced when equipment is changed
- Moderate impact—stronger than Stat Passives, weaker than General Passives
- May introduce conditional triggers but **cannot rewrite core system rules**

**Design Examples:**
- _"Deal 5% increased damage to enemies above 80% Health"_
- _"Gain a small shield when entering combat"_

**Acquisition:** Late-game incentive for exploration and rare loot hunting. Strongest effects appear on Epic → Legendary tier equipment.

### 3.4 Race Passives
[[Race Passives]] provide minor advantages that support thematic consistency without mandating specific builds. Racial identity should be felt but not restrictive.

**Systemic Role:** Establish baseline racial identity through subtle, consistent advantages.

**Functional Characteristics:**
- Always active (no conditional logic)
- Low impact—flavor differentiation, not power spikes
- Primarily stat-based
- Locked at character creation (cannot be changed or removed)

**Design Examples:**
- _[Movement Speed] +2%_
- _[Status Resistance] +5%_

**Acquisition:** Selected during character creation. Provides very early differentiation without creating dominant strategies.

## VI. System Coherence Notes
- **General Passives** unlock steadily to maintain continuous progression feel
- **Equipment Passives** encourage mid-to-late game exploration without invalidating earlier choices
- **Race Passives** provide early differentiation without creating balance traps
- **Stat Passives** exist as quiet support—players should feel them accumulate, not obsess over individual gains
---