# 🛰️ Space Odyssey: Autonomous Constellation Manager (ACM)

**Live demo → [space-odyssey-ashen.vercel.app](https://space-odyssey-ashen.vercel.app)**

Space Odyssey simulates a fleet of **50 satellites** flying through a cloud of **1,500 pieces of space debris**. An onboard "autopilot" spots likely collisions ahead of time, plans the avoidance burns, flies them, and then steers each satellite back to its assigned orbital slot. All of it shows up live in a mission-control dashboard called **Orbital Insight**.

> Open the live demo and watch for a minute. The simulation clock moves forward by itself. Three satellites (`SAT-Alpha-03`, `-11`, `-27`) start on a collision course with debris. You'll see each one detect its threat, burn its engine to get out of the way, and then recover.

---

## Table of contents

1. [What you see on the dashboard](#what-you-see-on-the-dashboard)
2. [How it works](#how-it-works)
3. [The physics, briefly](#the-physics-briefly)
4. [Flight rules the autopilot must obey](#flight-rules-the-autopilot-must-obey)
5. [Project structure](#project-structure)
6. [Running it locally](#running-it-locally)
7. [API reference](#api-reference)
8. [Deployment (Vercel)](#deployment-vercel)
9. [Limitations](#limitations)

---

## What you see on the dashboard

| Panel | What it shows |
|---|---|
| **Simulation Clock / Controls** | Current simulated time. *Auto-step* moves the clock forward automatically. `+120s / +600s / +1800s` jump ahead by hand, and `x1 / x2.5 / x7.5` set how far each auto-step goes. |
| **Risk Index / Avoidance Actions** | How many active high-risk (RED) conjunctions there are, and how many burns have been scheduled or executed. |
| **Threat Map** | A world map with every satellite (colored dot plus trail) and every debris object (faint specks). Red rings and lines mark predicted close approaches and the direction they come from. Arcs show recent maneuvers. The faint curve is the day/night terminator. **Click a satellite** for its details. |
| **Maneuver Timeline** | A Gantt chart of upcoming burns: amber is evasion, blue is recovery, red is the 600 s thruster cooldown after each burn. |
| **Conjunction Bullseye** | For the selected satellite: each threat is plotted by direction of approach (angle) and time to closest approach (distance from center). |
| **Fleet Fuel Heatmap** | One card per satellite with remaining fuel and status, plus a chart of total Δv spent against collisions avoided. |
| **Incident Feed / Ticker** | A running log of threats, burns and collisions. Click an entry to jump to that satellite. |

Satellite colors: 🟢 `NOMINAL` · 🟠 `EVADING` · 🔵 `RECOVERING` · 🔴 `EOL` / `COLLIDED`

---

## How it works

```mermaid
flowchart LR
    subgraph Browser["Browser: Orbital Insight dashboard"]
        UI["index.html + main.js<br/>PixiJS map · Chart.js · Canvas"]
    end

    subgraph Server["FastAPI backend (Python)"]
        API["REST API<br/>/api/*"]
        STATE[("In-memory SimState<br/>satellites · debris · CDMs · logs")]
        PROP["Propagator<br/>RK4 + J2"]
        CA["Conjunction assessment<br/>KD-tree → TCA search"]
        SCHED["Scheduler<br/>COLA · cooldown · LOS · fuel"]
        SK["Station-keeping<br/>& End-of-life"]
    end

    UI -- "POST /api/simulate/step" --> API
    UI -- "GET /api/visualization/snapshot (every 2 s)" --> API
    API --> PROP --> STATE
    API --> CA --> STATE
    API --> SCHED --> STATE
    API --> SK --> STATE
```

### 1. Startup: building the world (`backend/main.py`)

When the server starts it:

1. Loads **6 ground stations** from `data/ground_stations.csv` (Bengaluru, Svalbard, Goldstone, Punta Arenas, Delhi, McMurdo).
2. Creates **50 satellites** (`SAT-Alpha-01` to `SAT-Alpha-50`) in circular orbits at 500–590 km altitude, spread across planes inclined 45°–98°. Each one carries 500 kg dry mass and 50 kg fuel.
3. Scatters **1,500 debris objects** at random altitudes (about 550 ± 80 km) and inclinations, using a fixed random seed so every run is identical.
4. Sets up **3 demo encounters**. For each of three satellites, a debris object is placed 40–70 m away from where that satellite *will be* 15–27 minutes from now, on a crossing path. The debris is then propagated *backwards* to the present, so the encounter is physically real. An evasion burn and a recovery burn are pre-scheduled for each.
5. Builds a **KD-tree** (spatial index) over all object positions for fast neighbor lookups.

### 2. The simulation loop (`POST /api/simulate/step`)

Every step (default 120 s, sent automatically by the dashboard) is split into **60-second chunks**. Each chunk runs this pipeline:

```
┌──────────────────────────────────────────────────────────────────────────┐
│ 1. Execute due burns      apply Δv, burn fuel (Tsiolkovsky), start 600 s │
│                           cooldown                                       │
│ 2. Propagate              move all 1,553 objects forward 60 s (RK4 + J2, │
│                           in a thread pool)                              │
│ 3. Rebuild KD-tree        new positions → new spatial index              │
│ 4. Conjunction assessment find satellite–debris pairs < 50 km apart, then│
│                           predict closest approach over the next 2 h     │
│ 5. Autonomous COLA        for each new threat, plan an evasion burn plus │
│                           a recovery burn                                │
│ 6. Station-keeping / EOL  drifted > 10 km from slot? queue a correction. │
│                           Fuel < 5%? retire to a graveyard orbit         │
│ 7. Collision check        encounter inside the next 60 s with no burn    │
│                           that can still fire in time → COLLIDED         │
└──────────────────────────────────────────────────────────────────────────┘
```

### 3. Conjunction assessment (`backend/physics/conjunction.py`)

Checking every satellite against every debris object at every moment would be far too slow, so it works like a funnel:

1. **Coarse filter.** A KD-tree query returns only debris within **50 km** of each satellite right now.
2. **Sampling.** Each candidate pair is propagated forward together in 60 s steps over a 2-hour window, recording the separation at each step.
3. **Refinement.** A ternary search around the closest sample pins down the exact **time of closest approach (TCA)** and **miss distance**.
4. **CDM.** If the miss distance is under **100 m**, a *Conjunction Data Message* is created. It records the collision probability (a simplified Chan model) and a risk level (RED / YELLOW / GREEN).

### 4. Collision avoidance (`backend/services/scheduler.py`, `backend/physics/maneuver_calc.py`)

For every new CDM the autopilot:

1. Computes an **evasion burn** along the direction of travel (the *T* axis of the RTN frame). Speeding up or slowing down slightly shifts *when* the satellite reaches the danger point, so it is somewhere else when the debris passes.
2. Times the burn before TCA, at a moment when a **ground station can see the satellite** (needed to uplink the command).
3. Schedules a matching **recovery burn** after the encounter to return toward the nominal slot.
4. Checks the whole sequence against the [flight rules](#flight-rules-the-autopilot-must-obey) before queueing it.

### 5. Station-keeping & end-of-life (`backend/services/`)

- **Station-keeping.** Each satellite has a "nominal slot": where it would be on an ideal unperturbed orbit. If the real satellite drifts more than **10 km** from it (Earth's oblateness, J2, causes steady drift), a small radial and tangential correction burn is queued. After 3 consecutive in-box checks the satellite returns to `NOMINAL`.
- **End-of-life.** When fuel drops below **5 %** of total mass, the satellite is marked `EOL` and fires a final burn that raises its orbit by about 200 km into a graveyard orbit.

---

## The physics, briefly

| Concept | Where | Notes |
|---|---|---|
| Two-body gravity + **J2** (Earth's equatorial bulge) | `physics/propagator.py` | μ = 398600.4418 km³/s², J2 = 1.08263×10⁻³ |
| **Adaptive RK4** integrator | `physics/propagator.py` | Step doubling with 1 m error tolerance, steps of 1–60 s |
| ECI → ECEF → lat/lon | `physics/propagator.py` | Greenwich sidereal angle, spherical Earth |
| **RTN frame** (Radial, Transverse, Normal) | `physics/maneuver_calc.py` | Burns are designed in RTN and converted to ECI |
| **Tsiolkovsky rocket equation** | `models/satellite.py` | Isp = 300 s; fuel used = m·(1 − e^(−Δv / Isp·g₀)) |
| Ground-station line of sight | `services/los_checker.py` | Elevation angle above each station's minimum (5°–15°) |
| Collision probability | `physics/conjunction.py` | Simplified Chan model, σ = 50 m, hard-body radius = 20 m |

All positions are in **km** and velocities in **km/s**, in the Earth-Centered Inertial (ECI) frame.

---

## Flight rules the autopilot must obey

Every burn, automatic or sent through the API, is checked against these rules:

| Rule | Value |
|---|---|
| Maximum single-burn Δv | **15 m/s** |
| Minimum gap between burns (thruster cooldown) | **600 s** |
| Minimum lead time (signal latency) | **10 s** in the future |
| Ground-station visibility | Satellite must be visible to at least one station at burn time |
| Fuel | The sequence must not use more fuel than is on board |

---

## Project structure

```
.
├── backend/
│   ├── main.py               # FastAPI app: startup seeding, routes, static frontend
│   ├── api/
│   │   ├── simulate.py       # POST /api/simulate/step: the main simulation loop
│   │   ├── visualization.py  # GET  /api/visualization/snapshot: dashboard data
│   │   ├── telemetry.py      # POST /api/telemetry: ingest external state vectors
│   │   └── maneuver.py       # POST /api/maneuver/schedule: manual burn commands
│   ├── physics/
│   │   ├── propagator.py     # RK4 + J2 orbit propagation, frame conversions
│   │   ├── conjunction.py    # KD-tree screening, TCA search, CDM creation
│   │   └── maneuver_calc.py  # Evasion / recovery / graveyard burn design
│   ├── services/
│   │   ├── scheduler.py      # Burn validation, execution, autonomous COLA
│   │   ├── station_keeping.py# Slot-drift monitoring
│   │   ├── eol_manager.py    # Low-fuel retirement
│   │   └── los_checker.py    # Ground-station visibility
│   ├── models/               # Satellite / debris / CDM dataclasses
│   ├── state/sim_state.py    # Single in-memory source of truth + KD-tree
│   └── data/ground_stations.csv
├── frontend/
│   ├── index.html            # Dashboard layout & styling
│   ├── main.js               # Polling, auto-step loop, panel rendering
│   ├── api/client.js         # fetch() wrappers for the backend
│   └── renderer/             # groundtrack (PixiJS), bullseye, gantt, heatmap
├── data/ground_stations.csv  # Ground-station catalogue (used in Docker)
├── tests/test_physics.py     # Physics + end-to-end avoidance tests
├── pyproject.toml            # Dependencies + Vercel entrypoint
├── requirements.txt          # Same dependencies, for pip / Docker
├── vercel.json               # Vercel function settings
├── Dockerfile / docker-compose.yml
```

---

## Running it locally

**Requirements:** Python 3.11+

```bash
git clone https://github.com/prayagxplorer/spaceOdyssey.git
cd spaceOdyssey

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt

uvicorn backend.main:app --reload --port 8000
```

Then open **http://localhost:8000**. The dashboard and API are served from the same port.

**With Docker:**

```bash
docker compose up --build
# → http://localhost:8000
```

**Run the tests:**

```bash
pytest -q
```

The suite covers the integrator, J2, the RTN frame, the rocket equation, LOS geometry and the KD-tree. It also includes an end-to-end check that a seeded demo encounter is **avoided** when its evasion burn is flown and **becomes a collision** when the burn is removed.

---

## API reference

Interactive Swagger docs: **`/docs`** (for example [space-odyssey-ashen.vercel.app/docs](https://space-odyssey-ashen.vercel.app/docs)).

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/simulate/step` | Advance the simulation by `step_seconds` |
| `GET` | `/api/visualization/snapshot` | Everything the dashboard draws: satellites, debris, conjunctions, metrics, logs |
| `POST` | `/api/telemetry` | Insert or update objects from external tracking data |
| `POST` | `/api/maneuver/schedule` | Queue manual burns (validated against the flight rules) |
| `GET` | `/api/status/fleet` | Fuel, mass, status and orbital period for every satellite |
| `GET` | `/api/logs/maneuvers` | The last 500 maneuver log entries |
| `GET` | `/api/health` | Liveness check |

<details>
<summary><b>Examples</b></summary>

**Advance 10 minutes**
```bash
curl -X POST https://space-odyssey-ashen.vercel.app/api/simulate/step \
  -H "Content-Type: application/json" \
  -d '{"step_seconds": 600}'
# {"status":"STEP_COMPLETE","new_timestamp":"...","collisions_detected":0,"maneuvers_executed":3}
```

**Send telemetry** (positions in km, velocities in km/s, ECI frame)
```bash
curl -X POST http://localhost:8000/api/telemetry \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-12-21T12:00:00Z",
    "objects": [
      {"id": "DEB-X1", "type": "DEBRIS",
       "r": {"x": 6878.0, "y": 0.0, "z": 0.0},
       "v": {"x": 0.0, "y": 7.6, "z": 0.0}}
    ]
  }'
# {"status":"ACK","processed_count":1,"active_cdm_warnings":0}
```

**Schedule a manual burn** (Δv in **m/s**, ECI frame)
```bash
curl -X POST http://localhost:8000/api/maneuver/schedule \
  -H "Content-Type: application/json" \
  -d '{
    "satelliteId": "SAT-Alpha-05",
    "maneuver_sequence": [
      {"burn_id": "MAN-1", "burnTime": "2026-12-21T12:30:00Z",
       "deltaV_vector": {"x": 0.0, "y": 1.5, "z": 0.0}}
    ]
  }'
# 202 {"status":"SCHEDULED","validation":{...}}
# 400 {"detail":"No ground-station LOS at burn time"}   ← if a flight rule fails
```
</details>

---

## Deployment (Vercel)

The app runs on Vercel as a single **FastAPI function** (Python, Fluid Compute). Vercel picks up the app through `pyproject.toml`:

```toml
[tool.vercel]
entrypoint = "backend.main:app"
```

The `frontend/` folder is mounted with FastAPI's `StaticFiles`, and Vercel serves those files from its CDN automatically. `vercel.json` raises the function timeout to 120 s so large manual steps (`+1800s`) can finish.

To deploy your own copy:

```bash
npm i -g vercel
vercel login
vercel deploy --prod
```

---

## Limitations

- **The live demo's state is in memory.** Vercel reuses a warm instance across requests, so the demo behaves like one continuous simulation. When the instance goes idle and is recycled, or traffic is spread over several instances, the simulation **restarts from the seed**. Visitors may also share or influence the same simulation. For persistent, shared state, `SimState` would need to move to an external store such as Redis or Postgres.
- **The data is synthetic.** Orbits are generated, not taken from real TLE catalogues.
- **The physics is simplified on purpose.** There is no atmospheric drag or solar radiation pressure, Earth is treated as spherical for geodetic conversion, burns are instantaneous, and collision probability uses a simplified Chan model with a fixed covariance.
- Conjunction screening during a step looks **2 hours ahead** and checks the 120 closest candidate pairs, trading completeness for speed.
