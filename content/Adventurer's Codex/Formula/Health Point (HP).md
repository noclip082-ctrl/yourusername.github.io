## I. Definition
>**Health Points (HP)**
>Represent an entity’s **capacity to remain operational under loss**. HP defines the **failure threshold** of an entity, not its defensive quality or preparedness.

### Core Properties
- **Runtime Resource:** HP exists only during play and is continuously contested.
- **Post-Mitigation Sink:** HP is reduced only after all mitigation and defense systems resolve.
- **Universal Resolution Layer:** All damage types ultimately translate into HP loss.
- **Terminal Resource:** Reaching zero HP ends normal operation.

### Design Intent

- **Endurance Modeling:** HP measures how much outcome an entity can absorb before collapse.
- **Error Margin:** HP defines tolerance for mistakes, risk-taking, and attrition.
- **Pacing Anchor:** Controls time-to-defeat and encounter duration.

HP is intentionally **agnostic to damage source or method**.  
It does not care _how_ you were harmed — only _how much_ remains.

### Explicit Non-Functions
HP does **not**:
- Mitigate or prevent damage
- Encode toughness, armor, or resilience
- Define class, role, or identity
- Scale damage multiplicatively
- Influence hit chance, accuracy, or avoidance

All survivability _quality_ lives elsewhere (AC, resistances, positioning).

### Interaction Rules
**HP is the final accounting layer.** If HP is being touched by [[Damage Calculations]], something earlier has already failed.
- HP loss occurs **after Defense calculation**
- HP recovery is always meaningful but context-limited
- HP cannot be ignored, bypassed, or replaced except by explicit mechanics

---
## II. Contribution Structure
> **Resource Total = Base Value + Accessories Bonus + Stats Bonus**

### Base Value
**Spawn Capacity** - Answers: _“How much capacity do you have by default?”_
- Fixed at spawn (class / archetype)
- Defines baseline endurance
- Not player-adjustable post-creation

### Accessories Bonus
**External Scaling** - Answers: _“How much extra capacity are you carrying?”_
- Granted by equipment, relics, consumables
- Primary progression lever
- Easily gained or lost

### Stats Bonus
**Efficiency & Tuning** - Answers: _“How efficiently do you convert growth into capacity?”_
- Derived from character stats
- Secondary scaling vector
- Enables build specialization

---
Reference Tag: #gameplay 