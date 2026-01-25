## Dungeon & Raid Rewards — Guaranteed Progression System

### Overview

Dungeon and raid rewards are governed by a **dual-layer acquisition model** that combines random drops with guaranteed progression through thematic currency.

This system is designed to convert effort into progress, ensuring that all completed content meaningfully advances a player toward their desired rewards without eliminating variance or excitement.

This is not a luck-compensation mechanic.  
It is an **effort-conversion system**.

---

### Core Reward Structure

Each dungeon or raid clear provides:

- A chance to obtain target items or materials through drops
    
- A fixed amount of **thematic currency** tied to that content
    

Thematic currency is exclusive to its source and may be exchanged for dungeon-specific rewards.

Currency accumulation is permanent and unaffected by drop outcomes.

---

### Expected Completion Window (Soft Pity)

For each target reward, the system defines an **Expected Completion Value (X)**.

- **X** represents the expected number of runs required to obtain the reward through drops alone
    
- X is communicated as _expected runs_, not probability
    

At X runs:

- No forced drop occurs
    
- Currency continues accumulating
    
- Variance is preserved
    

Soft pity defines **expectation**, not guarantee.

---

### Shop Guarantee Threshold

Each target reward is available in the associated shop at a fixed price.

**Shop Price Rule**

> Shop cost = **120% of X**

This establishes a visible acquisition ceiling while ensuring that:

- Natural drops remain the fastest path
    
- Lucky players are rewarded
    
- Unlucky players are protected
    

The shop never undercuts random acquisition.

---

### Hard Pity (No-Fail Safeguard)

Beyond the expected completion window, the system enforces a hard cap to prevent infinite bad luck.

**Hard Pity Rules**

- After X runs, additional clears advance a Hard Pity counter
    
- At a defined threshold, acquisition is guaranteed
    

**Recommended Thresholds**

- **150% of X** — player-friendly
    
- **200% of X** — long-term progression
    

Hard pity may trigger via:

- Forced item grant
    
- Mandatory or free shop purchase
    
- Automatic cost reduction
    

The outcome is guaranteed, the method is implementation-dependent.

---

### System Guarantees

- Every run contributes progress
    
- No encounter is ever wasted
    
- Infinite failure states are impossible
    
- Random drops remain meaningful
    

Effort is always banked.

---

### UI Representation

The system communicates progress numerically, not probabilistically.

Displayed values may include:

- Runs completed: `34 / 50`
    
- Currency owned: `68 / 120`
    
- Guaranteed acquisition at: `120`
    

This frames progression as a **countdown**, not a gamble.

---

### Design Constraints

- Shop prices must always exceed expected RNG completion
    
- Currency accumulation cannot be bypassed or reset
    
- Hard pity thresholds must be explicit and finite
    

Breaking these rules undermines drop relevance and player trust.

---

### Design Intent

This system exists to:

- Preserve excitement without volatility
    
- Support long-term RPG progression
    
- Encourage repeat play without frustration
    
- Maintain trust through transparency
    

Randomness creates variation.  
The system ensures resolution.

---

### Summary

- Random drops provide variance
    
- Thematic currency provides certainty
    
- Expected completion defines pacing
    
- Hard pity guarantees closure
    

> _Dungeon and raid rewards convert effort into progress, ensuring that every clear advances the player toward eventual acquisition._