## I. Definition
> **Attack Power (AP)**
> An entity’s **innate offensive competence at spawn**. It represents baseline lethality and contributes directly to the entity’s **Damage Output** as a **fixed base value**.

AP represents **baseline threat exclusively**, occupies the **BaseAtk slot at spawn**, and does **not** scale with equipment, buffs, or level.

---

## II. What AP Is Not
AP is not a progression stat and does **not**:
- Affect hit chance, critical rate, or accuracy
- Introduce randomness or variance
- Scale with level
- Multiply damage types or proc effects
- Represent weapons, skills, or buffs

AP is **not expression**. It is **intent**.

---
## III. Design Purpose
AP exists to anchor **threat identity**, not builds.

It defines:
- Class baseline lethality
- Enemy archetype danger
- Tier differentiation (mob / elite / boss)

AP answers _“how dangerous is this entity if nothing fancy is happening?”_

---

## IV. Responsibility Split
Offensive contribution is cleanly separated:
>ATK = Base ATK + Equipment Power + Stat Scaling

### AP (Base Atk)
- Fixed at spawn
- Derived from class or enemy archetype
- Defines minimum damage pressure

### Equipment Power
- Primary scaling vector
- Main progression and balance lever

### Stat Scaling
- Fine-tuning and build expression
- Secondary influence (speed, crits, modifiers)

---

## V. Player-Side Implications
AP answers one question only:
> “If this entity is unprepared, how hard does it hit?”

Weapons, skills, buffs, positioning, and player mastery all act **on top** of AP.

A naked warrior still hits harder than a naked scholar—  
not because of gear, but because **AP already decided that story**.

---

## VI. Enemy-Side Implications
AP enables enemy variety **without touching survivability**.  
This preserves encounter clarity and tuning stability.

Enemy threat profiles are created by:
- AP + attack pattern pairing
- Not HP inflation or speed abuse

Two enemies can deal the same _type_ of damage, but wildly different _levels of pressure_—purely via AP.

---

## VII. Interaction with Status Effects
Because AP contributes to Damage Output:
- Damage-over-time scales from AP by default
- Multi-hit attacks respect AP per instance
- Status application remains rule-based, not numeric

Damage amplification, vulnerability, or burst windows must be implemented as **explicit modifiers**, not AP inflation.

---
Reference Tag: #gameplay 