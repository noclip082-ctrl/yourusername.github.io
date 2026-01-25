## I. Definition
> **Armor Class (AC)**
> An entity’s **innate defensive competence at spawn**. It represents baseline survivability and contributes directly to the entity’s **Defense** as a **fixed base value**.

AC represents **baseline survivability exclusively, occupies the BaseDef slot at spawn**,  not scale with equipment, buffs, or level.

---

## II. What AC Is Not
AC, is not a progression stat, does **not**:
- Affect hit chance or evasion
- Introduce randomness
- Scale with level
- Multiply or branch damage
- Represent equipment or buffs

---

## III. Design Purpose
AC exists to anchor **identity**, not builds.

It defines:
- Class baseline toughness
- Enemy archetype durability
- Tier differentiation (mob / elite / boss)

---

## IV. Responsibility Split
Defensive contribution is cleanly separated:
>DEF = Base DEF + Equipment Defense + Stat Defense

### AC (Base Def)
- Fixed at spawn
- Derived from class or enemy archetype
- Defines minimum survivability

### Equipment Defense
- Primary scaling vector
- Main progression and balance lever

### Stat Defense
- Fine-tuning and build expression
- Secondary influence

---

## V. Player-Side Implications
AC answers one question only:
> “If this entity is unprepared, how hard is it to kill?”

Preparation, gear, buffs, and skill all act **on top** of AC.

---

## VI. Enemy-Side Implications
AC enables enemy variety **without touching attack values**. This preserves encounter readability and tuning stability.

Enemy durability profiles are created by:
- HP + AC pairing
- Not damage inflation

---

## VII. Interaction with Status Effects
Because AC contributes to Defense:
- Damage-over-time respects AC by default
- Extra ticks do not bypass AC
- Status resistance remains rule-based, not numeric

Armor reduction or melting must be implemented as **explicit debuffs**, not AC removal.

---
Reference Tag: #gameplay 