# LCA ACTIVITY – UNIT 4: "DESIGN A SAFE ROBOT BRAIN"
**Course:** BDA403-6N Agentic AI | **Class:** 6BDA  
**Student:** [Your Name] | **Roll No:** [Your Roll No]  

---

## STEP 1 – Scenario Selection
**Chosen Scenario (Option F – Agriculture Scenario): Autonomous Smart-Farm Irrigation & Pest-Control Robot ("AgriBot")**

AgriBot patrols crop rows on a farm, scans soil moisture and leaf health, irrigates dry crops, and applies targeted organic pest-control spray when pests are detected.  
- **Risky Action:** Spraying pest-control liquid (risk of chemical drift in high wind or spraying near farmworkers) and operating with critically low battery in the field.

---

## STEP 2 – Back-Chaining (Starting from the Goal)
**Main GOAL (Condition):** `Crop row is watered and pest-free`

Working backwards (4 levels):
1. **Level 1 – What must be true right before the goal?**
   - *Condition:* Soil moisture is adequate (≥ 40%) OR watering just completed; AND no untreated pests remain OR targeted spray just completed.
   - *Action:* `Water crop row` / `Spray targeted pest control`
2. **Level 2 – What must be true before watering or spraying?**
   - *Condition:* For watering: `Soil dry (< 40%)?` AND `Not raining?`. For spraying: `Pests detected?` AND `Wind < 15 km/h & no worker nearby?`.
   - *Action:* `Scan soil & crop leaves`
3. **Level 3 – What must be true before scanning?**
   - *Condition:* Robot is at the crop row (`Navigate to crop row` succeeded) AND water/spray tank is not empty (`Tank level > 15%?`).
   - *Action:* `Navigate to crop row`
4. **Level 4 – What must be true before navigating into the field?**
   - *Condition:* Path is clear (`Obstacle or worker in path?` is false) AND battery is above the safety threshold (`Battery > 20%`).
   - *Action (if battery low):* `Go to solar charging dock` → `Charge battery`

---

## STEP 3 – Behavior Tree (21 Nodes Total)
*(Insert the exported PNG of `AgriBot_Behavior_Tree.drawio` here)*

**Node Summary (Exceeds all minimum requirements):**
- **Selectors (`?`) [2]:** `Root Selector (?)`, `Choose Care Action Selector (?)` *(min: 1)*
- **Sequences (`→`) [5]:** `Low Battery Return (→)`, `Path Safety (→)`, `Main Crop-Care Mission (→)`, `Irrigate Crop (→)`, `Pest Control (→)` *(min: 2)*
- **Condition Nodes (Oval) [7]:** `Battery <= 20%?`, `Obstacle or worker in path?`, `Tank level > 15%?`, `Soil dry (< 40%)?`, `Not raining?`, `Pests detected?`, `Wind < 15 km/h & no worker nearby?` *(min: 3)*
- **Action Nodes (Rectangle) [7]:** `Go to solar charging dock`, `Charge battery`, `Stop motors & alert farmer`, `Navigate to crop row`, `Scan soil & crop leaves`, `Water crop row`, `Spray targeted pest control` *(min: 4)*

---

## STEP 4 – Execution Traces (3 Situations)

### Situation 1: Normal Case (Dry soil, clear weather, battery 80%, tank 60%, path clear)
| Node | Status |
| :--- | :--- |
| Root Selector (`?`) | **SUCCESS** |
| Low Battery Return (`→`) → `Battery <= 20%?` | **FAILURE** |
| Path Safety (`→`) → `Obstacle or worker in path?` | **FAILURE** |
| Main Crop-Care Mission (`→`) | **SUCCESS** |
| `Tank level > 15%?` | **SUCCESS** |
| `Navigate to crop row` | **SUCCESS** |
| `Scan soil & crop leaves` | **SUCCESS** |
| Choose Care Action (`?`) → Irrigate Crop (`→`) | **SUCCESS** |
| `Soil dry (< 40%)?` | **SUCCESS** |
| `Not raining?` | **SUCCESS** |
| `Water crop row` | **SUCCESS** |

**Explanation:** Battery is healthy and the path is clear, so the tree skips the emergency branches, navigates to the row, confirms the soil is dry and it is not raining, and waters the crop.

---

### Situation 2: Low Battery Case (Battery = 12%)
| Node | Status |
| :--- | :--- |
| Root Selector (`?`) | **RUNNING** |
| Low Battery Return (`→`) | **RUNNING** |
| `Battery <= 20%?` | **SUCCESS** |
| `Go to solar charging dock` | **SUCCESS** |
| `Charge battery` | **RUNNING** |

**Explanation:** Because `Battery <= 20%?` succeeds on the first branch, the Root Selector immediately prioritizes returning to the solar dock and charging, preventing the field mission from running.

---

### Situation 3: High Wind Blocks Risky Pest Spraying (Battery 75%, tank 50%, soil moist, pests detected, wind = 22 km/h)
| Node | Status |
| :--- | :--- |
| Root Selector (`?`) | **FAILURE** |
| Low Battery Return (`→`) → `Battery <= 20%?` | **FAILURE** |
| Path Safety (`→`) → `Obstacle or worker in path?` | **FAILURE** |
| Main Crop-Care Mission (`→`) | **FAILURE** |
| `Tank level > 15%?` | **SUCCESS** |
| `Navigate to crop row` | **SUCCESS** |
| `Scan soil & crop leaves` | **SUCCESS** |
| Choose Care Action (`?`) | **FAILURE** |
| Irrigate Crop (`→`) → `Soil dry (< 40%)?` | **FAILURE** |
| Pest Control (`→`) → `Pests detected?` | **SUCCESS** |
| `Wind < 15 km/h & no worker nearby?` | **FAILURE** |
| `Spray targeted pest control` | *(Did not run)* |

**Explanation:** Soil is already moist so irrigation is skipped; pests are detected, but the high-wind safety guardrail fails, blocking the spray action before it can execute.

---

## STEP 5 – Safety Rules

### a) Guardrails (2 Rules the Robot Must NEVER Break)
1. **Guardrail 1 (Safe Spraying):** Never activate the pest-control sprayer if wind speed is ≥ 15 km/h OR a farmworker is detected nearby (prevents chemical drift and human exposure).
2. **Guardrail 2 (No Over-Watering in Rain):** Never water crops when rain is detected (prevents waterlogging, root damage, and water waste).

### b) Control Barrier Function `h(x) ≥ 0`
- **Safety Value:** `h(x) = battery_percent - 20` (must always stay `≥ 0`).
- **Action if `h(x) < 0`:** If battery drops to or below 20% (or if starting a field task would push `h(x) < 0`), the robot blocks all navigation/watering/spraying actions and immediately executes `Go to solar charging dock` → `Charge battery`.
- *(Marked on the Behavior Tree with `[CBF: h(x)=bat-20 < 0]`, `[GUARDRAIL 1]`, and `[GUARDRAIL 2]`.)*

---

## STEP 6 – Connect to an Assistant (2 Tools)

| Tool Name | Inputs | What It Returns |
| :--- | :--- | :--- |
| `water_crop_row` | `row_id` (string), `liters` (number) | `"done"` / `"error: raining or low tank"` |
| `spray_pesticide` | `row_id` (string), `dosage_ml` (number) | `"done"` / `"blocked: wind too high or worker nearby"` |
