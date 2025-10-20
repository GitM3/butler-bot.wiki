# Phases
* Phase 1: Setup & Design (Oct 20 – Nov 1)
* Phase 2: Module Implementation (Nov 1 – Nov 30)
* Phase 3: Integration & Testing (Dec 1 – Dec xx)
# Modules
## 1. Recognition & Tracking (Zander)
Goal: Detect bottle/cup in hand and maintain 3D position estimate (RGBD or fused with LiDAR).
### Tasks:
* Oct 20–31: 
* * Finalize dataset and model choice (DETR vs YOLO). 
* * Prototype detection pipeline with test videos or camera input.
* Nov 1–15: 
* * Add tracking (SAM Track or custom Kalman-based for ellipse?).
* * Integrate depth information for 3D position output.
* Nov 15–25:
* * Integration Assessment

### Integration Milestone #1 (Nov 25):
1. Detection → Tracking module.
2. Tracking → Trajectory module integration.
3. Validate coordinate transforms and stable target pose estimation with camera pose control (robot's rotation).
## 1. Recognition & Tracking (Zander)
Goal: Detect bottle/cup in hand and maintain 3D position estimate (RGBD or fused with LiDAR).

### Tasks:
* Oct 20–31: 
* * Finalize dataset and model choice (DETR vs YOLO). 
* * Prototype detection pipeline with test videos or camera input.
* Nov 1–15: 
* * Add tracking (SAM Track or custom Kalman-based for ellipse?).
* * Integrate depth information for 3D position output.
* Nov 15–25:
* * Integration Assessment

### Integration Milestone #1 (Nov 25):
1. Detection → Tracking module.
2. Tracking → Trajectory module integration.
3. Validate coordinate transforms and stable target pose estimation with camera pose control (robot's rotation).

## 2. LiDAR-Based Obstacle Avoidance (Shige)
Goal: Real-time mapping and dynamic obstacle avoidance using LiDAR.

### Tasks:
* Oct 20–31:
* * Calibrate LiDAR and verify sensor data quality.
* Nov 1–20:
* * Implement obstacle detection and mapping layer.
* Nov 20–30:
* * Integrate with trajectory planning module.

### Integration Milestone #2 (Nov 30):
1. LiDAR mapping integrated with trajectory planner.
2. Verify avoidance behavior in simple obstacle course.
3. Validate LiDAR–robot frame alignment.

## 3. Trajectory Planning & Motor Interface (Yuuki)
Goal: Plan and execute smooth paths to target while avoiding obstacles.

### Tasks:
* Oct 25–Nov 10:
* * Define coordinate frames and module interfaces.
* * Build motion simulation (differential drive or holonomic).
* Nov 10–25:
* * Implement path planning algorithm (RRT, DWA, A*, or hybrid).
* * Integrate obstacle avoidance feedback.
* Nov 25–Dec 5:
* * Connect to Sasaki’s motor interface.
* * Conduct closed-loop control tests.

### Integration Milestone #3 (Dec 5):
1. Trajectory planner integrated with motor hardware.
2. End-to-end navigation to static target validated.
3. Velocity commands tuned for stable control.

## 4. Hardware & Motor Controls (Sasaki)
Goal: Provide reliable hardware platform, motor control, and tray mechanism.

### Tasks:
* Oct 20–Nov 5:
* * Assemble base hardware, motors, sensors, and tray mechanism.
* * Verify low-level motor control and PID tuning.
* Nov 5–20:
* * Establish control interface.
* * Implement safety and emergency stop features?
* Nov 20–Dec 5:
* * Integrate with Yuuki’s trajectory planning module.
* * Perform system stability tests and mechanical debugging.

### Integration Milestone #4 (Dec 5):
1. Hardware responds to trajectory commands.
2. Tray actuation tested for stability.

## 5. Voice Recognition (Aiko)
Goal: Implement voice activation for initiating robot approach sequence.

### Tasks:
* Oct 20–Nov 10:
* * Choose framework (Vosk, Whisper, or PocketSphinx).
* * Implement hotword and command recognition (“Come here”, “Stop”).
* Nov 10–20:
* * Integrate with recognition system to confirm target presence.
* * Provide simple event trigger.
* Nov 20–25:
* * Conduct joint tests with detection and trajectory modules.

### Integration Milestone #5 (Nov 25):
1. Voice command initiates detection-to-motion pipeline.
2. Validate latency and reliability under background noise.
3. Full demo: voice → detection → approach initiation.

# Integration

Date | Milestone | Modules Involved | Goal
-- | -- | -- | --
Nov 20 | Voice trigger functional | Aiko + Zander | Voice → Target detection
Nov 25 | Detection-to-trajectory link | Zander + Yuuki | Target tracking feeds motion planning
Nov 30 | Obstacle avoidance integrated | Shige + Yuuki | Navigation respects dynamic obstacles
Dec 5 | Full robot motion test | Yuuki + Sasaki | Moves to static target reliably
Dec 10 | All-module integration | Everyone | Voice → detect → plan → avoid → move
Dec 15–20 | Field testing in mock Izakaya setup | Everyone | Performance under real conditions
Dec 23 | Final demo / submission | — | 🎉
