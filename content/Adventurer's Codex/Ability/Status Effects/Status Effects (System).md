## I. Definition
> **Status Effect**  
> A persistent state applied to an entity that acts over time, alters rule interpretation, or unlocks conditional interactions.

A Status is **not**:
- A direct damage event
- A default stat buff
- A one-off proc unless explicitly defined

## II. Mandatory Parameters
Every Status **must define**:
1. **Base Effect** — Behavior at 1 stack
2. **Tick Behavior** — Interval (default: 1s) and per-tick effect
3. **Stack Behavior** — What stacks amplify (value, duration, or frequency)
4. **Stack Cap** — Maximum stacks under normal rules
5. **Type Interaction** — How entity Types reinterpret or resist it

## III. Functional Categories
Each Status belongs to **one category only**.

### Damage-over-Time (DoT)
- Fixed damage per tick
- Damage does not crit
- Modified only by status-specific rules

### Control / Constraint
- No damage
- Stacks affect intensity or duration
- Strongly resisted by Elite/Boss entities

### State-Altering
- Triggered at thresholds
- Do not stack; they replace
- Often global in effect

### Resource / Pressure
- Affect stamina, mana, cooldowns, or action economy
- May interact with DoT but remain distinct

## IV. Stack Law
1. **Additive Only**  
    No multiplicative or exponential stacking.
2. **Single Scaling Axis**  
    A Status may scale **only one** of:
    - Damage per tick
    - Tick frequency
    - Duration  
3. **Cap Is Absolute**
    - Cap defined per Status
    - Type may modify cap
    - No system may ignore cap unless explicitly stated

## V. Tick Law
- Default tick interval: **1 second** (Minimum tick interval: **0.25s**)
- Extra ticks require explicit triggers
- Extra ticks:
    Do not alter global tick rate
	Do not refresh duration unless stated
    Cannot trigger additional ticks

## VI. Type Interaction Rules
Types may affect Statuses **only** through:
1. Immunity
2. Resistance (rule-based, not % reduction)
3. Vulnerability (lower thresholds or higher caps)
4. Reinterpretation (conversion to related Status)
5. Conditional Activation

## VII. Resistance Is Rule-Based
Numerical damage reduction is forbidden.

Allowed methods:
- Reduced stack cap
- Slower ticks
- Behavior conversion
- Conditional nullification

## VIII. Status Modification Sources
Only the following may alter Status behavior:
- Passives
- Equipment
- Skills
- Enemy Types / Tags

They may:
- Modify caps
- Add explicit extra tick triggers
- Add threshold effects
- Convert Status at thresholds

They may **not**:
- Create Status variants
- Ignore Type rules
- Add hidden multipliers

## IX. Threshold Events
> At defined stack values, a rule change occurs.

Rules:
- Threshold effects are global
- Stacks persist unless explicitly consumed
- Prefer state changes over burst damage

## X. Visibility Rules
Every Status must:
- Display stack count
- Display maximum cap
- Visibly indicate state transitions

## XI. Design North Star
> **Statuses alter rule interpretation, not raw damage magnitude.**

A Status that only adds damage without interaction value is invalid design.

## XII. Canon Outcome
This framework ensures:
- Horizontal scalability
- Multiplayer stability
- Predictable balance surfaces
- Clear separation between Status, Type, and Property

## XIII. Status Effects & Resource Targeting
Status effects prioritize **resource pressure before raw HP loss**.

Examples:
- **Poison:** HP over time
- **Burn:** HP + SP pressure
- **Bleed:** HP recovery denial
- **Fatigue:** SP ceiling reduction
- **Silence:** MP lockout
- **Madness:** MP volatility
---
