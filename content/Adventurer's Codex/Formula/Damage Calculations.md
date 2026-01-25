## I. System Overview
>Damage is resolved through a **layered, rule-based system** designed for clarity, consistency, and long-term balance. Damage **represents** the outcome of rules interacting, not a contest of hidden numbers.

Core priorities:
- Predictable outcomes
- Persistent relevance of **Defense** and **Resistance**
- Clear separation between core damage physics and situational modifiers

All damage follows shared principles, with context-specific modifiers applied where appropriate. It is **predictable, extensible, and balance-safe**, supporting expressive gameplay without mathematical bloat.

---

## II. Core Combat Parameters

### Attack (ATK)
Represents offensive power. Attack **directly target the defense**

Derived from:
- Equipment
- Base stats
- Permanent stat passives

ATK does **not** include:
- Temporary buffs
- Critical effects
- Situational modifiers

(See [[Attack Power (AP)]] for full rules, explanations.)

---

### Defense (DEF)
Represents damage negation capability. Defense **directly cancels damage**; it does not reduce damage by percentage.

Derived from:
- Armor Class (AC)
- Equipment Defense
- Defensive stat passives

(See [[Armor Class (AC)]] for full rules, explanations.)

---

### Ability Modifier (Ability Mod)
Defines how strongly an ability amplifies or suppresses damage relative to a basic attack. Ability Mod modifies **damage resolution**, not underlying stats.
- Typical range: **0.5 – 2.0**
- Expresses ability intent and commitment
- Fixed per ability

---

### Resistance
Resistance modifies how damage is **received**, not dealt.
- Scales Defense for direct damage
- Scales final output for status damage
- Uses discrete tiers

(See [[Resistance]] for full rules, explanations.)

---

## III. Normal Damage (Basic Attacks)

**Formula:**
>Normal Damage = ATK − DEF

**Rules:**
- No conditional modifiers at this stage
- Damage is clamped to a minimum value
- Establishes baseline combat expectations

**Design Intent:**
- Clear cause-and-effect
- Defense remains consistently relevant
- Encourages interaction through debuffs and timing

---

## IV. Ability Damage
Ability damage extends normal damage with controlled expression.

**Formula:**
> Ability Damage = (ATK × Ability Mod) − (DEF × Resistance)


**Resolution Order:**
1. ATK is modified by Ability Mod
2. DEF is scaled by target Resistance
3. Final damage is calculated and clamped

**Rules:**
- Ability Mod expresses skill intent, not stat growth
- Resistance preserves defensive identity
- Ability damage does not bypass Defense unless explicitly stated

---

## V. Conditional Modifiers (Post-Resolution)

The following are applied **after base damage is resolved**:
- Critical hits
- Temporary buffs or debuffs
- Penetration or armor reinterpretation
- Passive-triggered damage changes

These modifiers explain **why** damage differs, not **how strong** the attacker is.

---

## VI. System Constraints
- Core equations are stable and minimal
- Complexity emerges from interaction, not math density
- Modifiers are removable without rewriting core formulas
- Status effects operate independently unless explicitly linked

---
Reference Tag: #gameplay 