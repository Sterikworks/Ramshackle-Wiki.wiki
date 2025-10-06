# Ballistic Computers

Ballistic Computers in *Ramshackle* calculate firing solutions for weapons, adjusting for range, target motion, projectile ballistics, and mounting stability. They significantly improve hit probability, especially at long ranges, but are LP-expensive and require crew support to operate at full capacity.

---

## Purpose of Ballistic Computers

- Compute projectile trajectories and firing solutions (range, drop, lead).  
- Compensate for target movement and turret recoil.  
- Integrate with optics, elevation/rotation systems, and stabilization motors.  
- Reduce manual aiming error and plotting time for high-precision shots.

---

## Optics (Overview)

Optics are the sensors and sighting systems that feed target information into the Ballistic Computer.

- **Optics do not require Crew Focus.**  
- Optics are inexpensive relative to their benefit — it is recommended to use the best optic you can afford.  
- Optics types range from simple periscope sights to remote optics, thermal scopes, and advanced sensor suites (including laser rangefinders).  
- To assign a Ballistic Computer you must select both an **Optic** and the **main gun** (primary weapon) the computer will control.

<img width="755" height="282" alt="image" src="https://github.com/user-attachments/assets/83bbe976-da64-492c-bb85-3ec78f4e4995" />

---

## Key Properties

### 1. Crew Focus Requirement
- **Ballistic Computers require Crew Focus** to operate. A crewmember must provide focus to the computer for it to function at full capability.  
- Crew placement and ergonomics affect plotting speed and reliability.

### 2. Plotting Time & Tier
- Higher-tier ballistic computers **reduce plotting time** (time needed to calculate a firing solution).  
- Faster plotting improves first-shot effectiveness and responsiveness against moving targets.

### 3. LP Cost & Tier Recommendation
- Ballistic Computers are **very LP-expensive**.  
- They are generally **worth the investment for Tier 4 (4000 LP bracket) vehicles and above**.  
- Balance LP investment between the computer, optics, stabilization, and protection.

<img width="1652" height="281" alt="image" src="https://github.com/user-attachments/assets/aa6e761e-016c-49b7-bdcc-89743e238b06" />

### 4. Weapon Support & Grouping
- A single Ballistic Computer supports **one main weapon** as its primary target weapon.  
- You **can group additional weapons** to fire using the same computed solution, but the computer’s native support is limited to one main gun.  
- Overloading a single computer with too many grouped weapons will reduce effectiveness.

<img width="807" height="516" alt="image" src="https://github.com/user-attachments/assets/35a0418d-be05-44ac-ba47-e53bbcf63cca" />

### 5. Integration
- Ballistic Computers integrate with:  
  - **Optics** (target data, including laser rangefinders)  
  - **Elevation / Rotation** (turret control)  
  - **Stabilization motors** (maintain aim under recoil)  
  - **Targeting modules / sensors**

---

## Laser Rangefinder & Super-Elevation

- If a laser rangefinder (part of an optic or sensor suite) is used and the Ballistic Computer is **good enough (higher tier and with sufficient Crew Focus)**, the system can automatically **super-elevate** the main gun.  
- **Super-elevation** here means the computer applies an automated improved holdover/elevation beyond simple drop compensation to counter factors like long-range flight time, ballistic arc, and target movement — improving first-shot hit probability at long ranges.  
- Requirements & notes:  
  - A working laser rangefinder must be assigned to the Ballistic Computer (via the optic).  
  - The Ballistic Computer must be receiving adequate Crew Focus to perform the advanced computation.  
  - Higher-tier computers perform super-elevation faster and more reliably (reduced plotting time and improved solution quality).  
  - Super-elevation does **not** negate the need for stabilization on high-recoil weapons — combine both for best results.  
- Recommended usage: long-range, high-velocity guns or when engaging moving targets at distance. Excellent synergy with thermal/remote optics for poor-visibility conditions.

---

## Enhancements & Options

- **Advanced Optics** — improve target acquisition and effective sensor range (cheap relative to their benefit).  
- **Faster Computers (higher tier)** — less plotting delay, better compensation for high-velocity/smart projectiles.  
- **Stabilization Integration** — pairs with electric motors to preserve computed aim during movement or recoil.  
- **Automation Levels** — some computers allow semi-autonomous operation (crew oversight still recommended).

---

## Management and Placement

- Ensure a crew member with sufficient focus is ergonomically placed to operate the Ballistic Computer.  
- Select and assign an optic first, then the main gun in the assignment UI to bind them to the computer.  
- Use stabilization motors when possible for large or high-recoil weapons.

---

## Common Mistakes

- Assuming optics replace the need for a Ballistic Computer — optics provide data but computation and crew focus are required for advanced corrections.  
- Over-grouping multiple heavy weapons to a single computer beyond its intended capacity.  
- Neglecting crew assignment — without adequate Crew Focus the computer will plot slowly or underperform.  
- Skimping on stabilization on high-recoil guns even with a ballistic computer — computed aim will still be spoiled by uncontrolled recoil.  
- Investing in a ballistic computer in low-tier (low LP) builds where the LP cost prevents adequate protection or stabilization.

---

## Example Configurations

- **Light Vehicle** — Basic optic, no ballistic computer (manual aiming).  
- **Medium Vehicle** — Mid-tier computer with lead targeting and range compensation, supports 1 main gun + grouped secondary, good optic, basic stabilization.  
- **Heavy / Tier 4+ Vehicle** — High-tier ballistic computer, laser rangefinder-equipped optic, best optic available, full stabilization, dedicated crew focus and ergonomic placement.

---

## See Also

- Crew  
- Elevation Drives  
- Weapon Systems  
- LP Management  

---

**Last updated for v0.72.1 by Elon**