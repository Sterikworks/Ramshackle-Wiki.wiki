# Crew

Crew in *Ramshackle* are robotic in appearance but serve as your vehicle’s operators — the minds and hands (or actuators) behind every moving part.  
They are essential for running complex systems, manning guns, operating transmissions, and maintaining the vehicle’s overall functionality.  
Even though they look like machines, they perform the same roles as human crew in traditional vehicle simulations.

<img width="621" height="823" alt="image" src="https://github.com/user-attachments/assets/55f8b7cc-6def-42b9-b7c6-93fa6b614138" />

---

## Purpose of Crew

Crew provide **Crew Focus**, a key resource required for several vital systems to operate efficiently.

**Modules that require Crew Focus:**

- Transmissions  
- Guns  
- Machineguns  
- Targeting Modules  

If a system doesn’t receive enough focus, it will underperform or fail entirely:

- **Low Focus** — the component functions poorly, with slow reloads or sluggish response.  
- **High Focus** — the component works at maximum speed and reliability.  

Balancing crew count, placement, and LP cost ensures optimal system efficiency.

---

## Crew Properties

### 1. Physical Dimensions and Posture
- Crew are about 2 meters tall when standing.  
- Two postures available:  
  - **Standing** — full height, offering flexibility but requires more space.  
  - **Sitting** — compact, ideal for cockpits, turrets, or tight interiors.  
- Leg angle can be adjusted for finer control over fit and posture.

<img width="297" height="160" alt="image" src="https://github.com/user-attachments/assets/61556970-b7f5-4212-a096-434aede32736" />

### 2. LP Cost
- Each crew member consumes **100 LP**, representing their operational and control load.  
- LP is limited, so every crew member reduces the energy available for armor, mobility, or weapons.

### 3. Crew Focus
- Numerical representation of how effectively a crew member operates connected modules.  
- Each module has a **maximum required Crew Focus**, which can vary:  
  - Example: some modules may require **100 Focus**, others **150 Focus** for optimal performance.  
- **High Focus (at or above module max)** → fast reloads, responsive transmissions, precise targeting.  
- **Low Focus (well below module max)** → inefficient, delayed, or unreliable operation.  
- Focus output depends on **ergonomics** and **workload**, so proper placement and distribution are crucial.

### 4. Ergonomics Modifier
- Describes how effectively a crew member can interact with assigned systems.  
- Obstructed or awkward placement reduces output.  
- Proper ergonomic design improves reload speed, response, and focus retention.

<img width="418" height="176" alt="image" src="https://github.com/user-attachments/assets/7cb45693-98ef-4bf3-a6c0-557a45788ea8" />

### 5. Workload Modifier
- Each crew member has limited multitasking capacity.  
- Assigning too many systems to one operator reduces efficiency across all.  
- Distribute work between multiple crew members; specialization improves performance.

### 6. Crew Visual Indicators
- When a crew member is assigned to a module, a colored line appears connecting them:  
  - **Red** — worst efficiency; too far or poorly positioned, reducing focus output.  
  - **Blue** — best efficiency; close and well-positioned, providing maximum focus.  
  - Colors between red and blue indicate intermediate efficiency.  
- Use this visual guide to optimize placement and ergonomics.

<img width="1568" height="929" alt="image" src="https://github.com/user-attachments/assets/a231d6f4-a2c1-4577-b13f-948af54a86da" />

---

## Crew Management

**Placement**
- Place crew close to the systems they control.  
- Avoid clipping into geometry or sealing them behind solid parts.  
- Adjust posture and leg angle to maximize ergonomics and space efficiency.

**Protection**
- The driver or main control unit is critical — destruction instantly destroys the vehicle.  
- Other crew benefit from internal armor, spacing, and bulkheads.  
- Crew are vulnerable to damage and should be treated as vital systems.

**Optimization Tips**
- Don’t overspend LP on unnecessary crew.  
- Prioritize ergonomic efficiency and proper focus distribution.  
- Keep center of mass in mind for stability.

---

## Crew and LP Management
- Each crew member uses **100 LP**.  
- Crew are essential for focus-dependent modules, but reduce energy available for other systems.  
- Over-crewing wastes LP; under-crewing reduces operational efficiency.  
- Best results come from balancing LP investment between crew, systems, and protection.

---

## Common Mistakes
- Assigning too many systems to one crew member.  
- Ignoring ergonomics — cramped layouts reduce efficiency.  
- Leaving the driver unprotected — one hit can destroy the vehicle.  
- Spending all LP on crew without enough for structure or weapons.

---

## Example Configurations
- **Light Vehicle** — 1–2 crew; minimal LP, optimized for speed and scouting.  
- **Medium Vehicle** — 3–5 crew; balanced layout with proper ergonomics.  
- **Heavy Vehicle** — 6+ crew; distributed workload, compartmentalized interiors, and redundant systems.

---

## See Also
- Armor Layouts  
- Chassis  
- Weapon Systems  
- LP Management

---

**Last updated for v0.72.3 by Elon**### 