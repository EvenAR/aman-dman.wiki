### 1. Data collection (EuroScope plugin)

A EuroScope plugin continuously collects information about **all inbound aircraft**, including:
- Current position and altitude  
- Assigned STAR and runway  
- Route coordinates (including STAR points) 
- Aircraft type

This data is sent to the AMAN application in real time.

---

### 2. Trajectory prediction

For each inbound aircraft, AMAN estimates the remaining flight time from **current position to runway threshold**:

- The route is split into smaller segments for increased accuracy
- For each segment, AMAN calculates:
  - Expected passing time
  - Altitude
  - Airspeed
- Using **wind and temperature data above the airport**, airspeed is converted to **ground speed**

From this, AMAN computes an **Estimated Landing Time (ELDT)** for every aircraft.

---

### 3. Arrival sequencing & horizons

Once all inbound aircraft have an estimated landing time, AMAN builds and manages the arrival sequence using **three planning horizons**.

ℹ️ The planning horizons are customizable.

#### 3.1 Eligibility Horizon  
**Purpose:** Traffic awareness and early planning  

- Aircraft are sequenced using **first-come, first-served**
- No active spacing advice yet
- Gives controllers an early picture of:
  - Expected landing order
  - Sector and runway load  

---

#### 3.2 Sequencing horizon

For instance 1 hour before landing (configurable)

**Purpose:** Active arrival management  

- AMAN schedules **target landing times**
- Aircraft may be **re-sequenced** if predictions change
- Controllers receive advisories such as:
  - *“Aircraft needs to lose 2 minutes”* (eg. reduce speed or fly more trackmiles)
  - *“Aircraft needs to gain 1 minute”* (eg. incerase speed or get a shortcut)

This is where controllers:
- Adjust speeds
- Apply minor path stretching
- Prepare holding **before it becomes necessary**

---

#### 3.3 Locked horizon

For instance 10 minutes before landing (configurable)

**Purpose:** Stability close to touchdown  

- The arrival sequence is **frozen**
- No further re-sequencing occurs
- Focus shifts to tactical control and final spacing  

---

### 4. Timeline & controller advisories

Each aircraft is placed on a **runway timeline** based on its **scheduled** landing time.

If two aircraft are predicted to land too close together:
- AMAN calculates the required spacing
- The **latter aircraft** receives a delay advisory:
  - Example: `+1` meaning this flight must be delayed by 1 minute to hit the scheduled arrival time.

How this delay is achieved is **entirely up to the controller**, using:
- Speed control
- Minor vectoring
- STAR path stretching
- Holding (if required)

AMAN never issues control instructions - it only advises.
