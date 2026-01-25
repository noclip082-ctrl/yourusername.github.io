## I. Definition
> **Resistance**
> A defensive modifier that determines how damage and status effects are mitigated based on an entity’s inherent traits or situational state.

Resistance operates **alongside Defense**, not as a replacement. It modifies how damage is _received_, not how it is _dealt_.

## II. Resistance Tiers
Resistance uses **discrete tiers** for clarity and balance. The values are fixed and do not scale continuously. Modifications are **tier-based** (e.g. Resistant → Normal), not numeric.

| Tier       | Value | Effect                 |
| ---------- | ----- | ---------------------- |
| Vulnerable | 0.5   | Increased damage taken |
| Normal     | 1.0   | Standard damage taken  |
| Resistant  | 2.0   | Reduced damage taken   |

## III. Resistance and Direct Damage
For direct damage (basic attacks and abilities):

> Damage = (ATK × Ability Modifier) − (DEF × Resistance)

Rules:
- Resistance scales the effectiveness of Defense
- ATK and Ability Modifiers are never altered by Resistance
- Final damage is clamped to a minimum value

Resistance increases durability without granting immunity.

## IV. Resistance and Status Effects
Status effects use a separate damage model.

Each Status defines:
- **Base Value (Y)** — damage per tick
- **Duration / Tick Count (Z)**

Status damage resolution:
> Status Damage = Base Value × (1 / Resistance)

Rules:
- **Vulnerable** targets take increased status damage
- **Resistant** targets take reduced status damage
- Status damage is not affected by **ATK** or **DEF** unless explicitly stated

## V. Resistance Modification
Resistance is generally stable, but may be altered temporarily by:
- Status effects
- Skills or passives
- Encounter or boss mechanics

## VI. Design Constraints
**Resistance:**
- Is not immunity
- Does not prevent status application unless specified
- Does not scale with level
- Does not create extreme damage swings

## VII. Design Intent
Resistance exists to:
- Reinforce enemy and entity identity
- Support encounter design
- Encourage interaction through timing and ability choice

It is not a stat progression lever.

## VIII. Canon Summary
> **Resistance modifies how damage is received, not how it is dealt.**  
> It affects direct damage and status damage through distinct rules, uses discrete tiers for stability, and supports status-driven, cooperative gameplay without numeric inflation.

---
Reference Tag: #gameplay 