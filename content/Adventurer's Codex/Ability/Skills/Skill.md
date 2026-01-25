
---
A **Skill** consists of exactly **three main layers**:

```
Skill
├─ Description
├─ Values
└─ Effects
   ├─ Status
   └─ Property
```


---

## I. Description — Narrative Contract
Defines **fantasy and intent only**.
- Communicates theme, origin, and expectation
- Sets player intuition (e.g. aggressive, sacrificial, precise)

**Does not contain mechanics, conditions, or exceptions.**

---

## II. Values — Isolated Numeric Layer
Purely quantitative parameters:
- Damage, scaling
- Cooldown, cost
- Range, radius
- Base Status values (damage, duration)

**Rules (This layer exists solely for balance and tuning.):**
- No references to **Status** logic
- No references to **Property**
- No conditionals

---

## III. Effects — Gameplay Resolution Layer

### I. Status (Universal)
Status is **singular and invariant** across the game.
- Applies global Status effects (e.g. Burn, Shred)
- Uses shared, system-wide rules
- Represents what exists and persists on the battlefield

### II. Property (Contextual Interpretation)
Properties define **how** a Status is expressed.
**[[Property]] are not bound to Themes.** They are derived from **origin context**.


## IV. Design Outcome
- Identical Status effects behave differently via **Property**
- No Status variants are created
- Depth is added through interpretation, not duplication

**Example:**
- Burn + Consume (militaristic)
- Burn + Persist (ritualistic)
- Burn + Convert (corruptive)

Same Status. Different logic.

---

## Design Safety Rules

1. A Skill may have multiple Properties, but only **one Major Property**
2. Properties must be explainable without lore
3. Context gates availability, not power
4. Properties may not override core Status rules

---

## Final Definition (Wiki-Ready)

> **Skill**  
> An ability defined by descriptive intent, numeric values, and effect rules. Effects are expressed through universal Status effects and contextual Property keywords derived from origin such as faction, region, or mentor.

---