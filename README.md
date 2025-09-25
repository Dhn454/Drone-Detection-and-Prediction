
# Drone Tracking Simulator — Scope and Requirements

## Project summary

A self-directed project to design and evaluate a modular system that detects aerial targets and predicts their motion in real time. The system will start with a single drone and scale to multiple drones and sensors. The goal is to demonstrate practical skills in simulation, estimation, and data association using resources available at home and online.

## Objectives

* Build a reproducible Python simulation that generates aerial target trajectories and noisy sensor detections.
* Implement estimators that predict and update target states while handling clutter, missed detections, latency, and maneuvers.
* Scale from 1 target to 10 targets and from 1 sensor to 2 sensors without changing core architecture.
* Produce clear visualizations and automated performance reports for a portfolio.

## Out of scope (initially)

* Real hardware integration or field data collection.
* Full 3D terrain, atmospheric refraction, or high-fidelity radar phenomenology.
* Deep learning based detection. We will simulate detections with configurable noise and clutter first.

## Constraints

* Solo project using home and online resources only.
* Open source tools and public references.
* Laptop-class computing. No GPUs required.
* Codebase must remain lightweight and easy to run.

## Target platform and stack

* Language: Python 3.11
* Core: numpy, scipy, pandas, numba (optional), matplotlib or plotly
* Estimation: small custom Kalman modules or filterpy (optional)
* Testing and CI: pytest, coverage, mypy, pre-commit, GitHub Actions

## Operating assumptions

* Local flat-earth ENU frame, SI units.
* Propagation step at 60 Hz.
* Sensor scans at 10 to 20 Hz, asynchronous allowed.
* Targets follow CV, CA, and CT models with bounded turn rate and occasional acceleration bursts. Wind modeled as colored noise.
* Sensors provide noisy detections with configurable probability of detection, missed detections, clutter rate, and field of view.

## System capabilities by phase

### Phase 0 — Single target baseline

* 1 target, 1 sensor, CV model, no clutter.
* Linear KF or EKF with constant-velocity state.
* Basic plots: truth vs estimate, residuals, RMS error.

### Phase 1 — Maneuvers and realism

* 1 target with CA and CT episodes, process noise tuning.
* Missed detections and latency.
* IMM (CV+CA+CT) and gating.

### Phase 2 — Multi-target and association

* Up to 10 targets, 1 to 2 sensors.
* Clutter and partial field of view.
* Nearest Neighbor for association, then JPDA as an option.
* Track management: initiation, maintenance, termination.

### Phase 3 — Robustness and reporting

* Stress tests across seeds and scenarios.
* Automated performance reports and animations.
* Reproducible runs via config files and seeds.

## Acceptance criteria and metrics

Metrics are computed over evaluation windows after a short warm-up. Thresholds are chosen to be meaningful on a laptop and will be tightened as the project matures.

| Metric                | Definition                                                              | Phase 0 target                      | Phase 2 target              |
| --------------------- | ----------------------------------------------------------------------- | ----------------------------------- | --------------------------- |
| Real-time step budget | Mean and p99 wall-time per 60 Hz step                                   | mean ≤ 4 ms, p99 ≤ 12 ms            | mean ≤ 10 ms, p99 ≤ 16 ms   |
| Track continuity      | Fraction of sensor scans where a valid track exists for the true target | ≥ 99%                               | ≥ 95% (over 10 targets)     |
| ID consistency        | Fraction of time the correct ID is maintained                           | 100% (single target)                | ≥ 98%                       |
| False tracks          | Average number of maintained tracks not matched to truth                | 0                                   | ≤ 0.1 per minute per sensor |
| RMS position error    | sqrt(E\[‖x̂−x‖²]) in meters                                             | ≤ 1.5× measurement std (normalized) | ≤ 2.0× measurement std      |
| NIS/NEES consistency  | Percent of samples within 95% chi-square bounds                         | 90% to 98%                          | 85% to 98%                  |

Notes:

* The normalized RMS targets make criteria independent of specific noise settings.
* NEES/NIS checks guard against over- or under-confident filters.
* Real-time budgets are measured on a typical laptop CPU with 2 sensors and up to 10 targets for Phase 2.

## Deliverables

* `README.md` with scope, requirements, and getting started.
* `configs/` with scenario and sensor YAML files.
* `sim/` for dynamics, sensors, and scenario generator.
* `track/` for filters, association, and track management.
* `viz/` for plots and animations.
* `reports/` with automated metrics and run summaries (Markdown or HTML).
* CI that runs unit tests, lint, type checks, and a short headless simulation to verify acceptance thresholds.

## 📅 Project Timeline (Gantt Chart)

```mermaid gantt
    title Python Drone Tracking System - Project Timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %b %d

    section Setup
    Project Setup (M1)       :a1, 2025-09-22, 7d

    section Core Models
    Dynamics Models (M2)     :a2, after a1, 7d
    Sensor Models (M3)       :a3, after a2, 7d

    section Tracking
    Tracker Prototype (M4)   :a4, after a3, 7d
    Multi-Target Extension (M5) :a5, after a4, 14d
    Prediction Module (M6)   :a6, after a5, 7d

    section Tools
    Visualization Tools (M7) :a7, after a6, 7d
    Performance Evaluation (M8) :a8, after a7, 7d

    section Finalization
    CI & Documentation (M9)  :a9, after a8, 7d
    Final Demo & Release (M10):a10, after a9, 14d


## Evaluation scenarios (initial set)

1. **P0\_cv\_clean**: 1 target, CV, single sensor, no clutter, 10 Hz, 120 s.
2. **P1\_ct\_missed**: 1 target with two CT bursts, missed detections at 10 percent, 20 Hz, 180 s.
3. **P2\_multi\_clutter**: 10 targets, 2 sensors with independent FOV and latency, Poisson clutter, 300 s.

## Portfolio angle

* Each phase ends with an artifact: a short report with figures and a one-minute animation.
* Include acceptance tables and pass or fail badges generated by CI.
* Keep configs and seeds so reviewers can reproduce figures locally.

## Next step

Create `configs/p0_cv_clean.yaml` and a minimal simulator loop that advances one target with CV dynamics and produces noisy detections. Then implement a CV Kalman Filter and compute the Phase 0 metrics.
