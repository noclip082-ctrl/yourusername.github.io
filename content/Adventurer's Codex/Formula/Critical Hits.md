## I. Definition
> **Critical Hit**
> A post-damage outcome that amplifies the final damage of an attack.

Critical Hits do **not** modify ATK, DEF, Ability Modifiers, or Resistance.  
They operate strictly **after base damage resolution**.

---
## II. Global Baseline
All units share the following default values, this baselines are intentionally modest to prevent critical hits from defining overall balance, unless explicitly modified:

| Property            | Value |
| ------------------- | ----- |
| Critical Chance     | 5%    |
| Critical Multiplier | 2.0×  |

---
## III. Resolution Order
**Critical Hits** are resolved **after base [[Damage Calculations]]** and **before secondary effects**.

**Order:**
1. Base damage is calculated (Normal or Ability Damage)
2. Critical Hit roll is performed
3. On success, damage is multiplied by Critical Multiplier
4. Final damage is clamped
5. Status effects and secondary mechanics resolve

---
## IV. Critical Hit Formula
If a **Critical Hit** occurs:
> Final Damage = Damage × Critical Multiplier

If not, then:
> Final Damage = Damage

---

## V. Modification Rules

### Critical Chance
Affects **frequency only**, not magnitude.

May be modified by:
- Equipment
- Passives
- Temporary buffs

### Critical Multiplier
Affects **impact only**, not frequency.

May be modified by:
- Specific passives
- Ability-specific effects
- Rare or high-commitment mechanics

---

## VI. Design Constraints
Critical Hits amplify outcomes; they do not redefine damage rules.
- Critical Hits never modify **ATK** or **DEF**
- Critical effects apply once per damage instance
- Critical modifiers do not stack multiplicatively unless explicitly stated
- Status damage does **not** critically hit unless explicitly defined

---

## VII. System Interaction
- Critical Hits apply to both normal and ability damage
- Defense and Resistance are always resolved before critical amplification
- Status effects triggered by a critical hit follow their own rules and are not automatically amplified

---
Reference Tag: #gameplay 