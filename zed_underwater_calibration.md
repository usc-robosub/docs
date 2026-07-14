# ZED underwater calibration protocol

The ZED is calibrated in air but sees the pool through a flat port. Refraction
(water n≈1.33 → air) effectively changes the focal length and distortion, so
every depth reading is **systematically biased — roughly 25% short near the
image center, worse toward the edges**, varying with range and viewing angle.
This poisons every 3D consumer at once: landmark positions, GTSAM landmark
factors, ICP, nvblox/ESDF clearances (priorities doc §A, P1).

Until the calibration below is done, the codebase carries deliberate
**calibration debt** — knobs de-tuned to tolerate the bias. The revert ledger
is **issue #90**; close it only from the PR that lands the calibration.

## Facts that shape the protocol

- **Calibrate the camera IN its housing.** The port is part of the optical
  system; a bare-camera calibration is nearly as wrong as an air calibration.
- **Calibration is per mechanical configuration, not per swim.** Water
  temperature/salinity effects are <1% (ignorable at our tolerances). What
  voids a calibration: opening the housing, re-seating the camera relative to
  the port, or replacing/deeply scratching the port. Moving the sealed
  assembly on the frame only changes the TF extrinsics (bench fix, no pool).
- **The ZED SDK computes depth from its factory calibration internally** —
  "just recalibrate" is not a menu option. Integration paths, pick before the
  session: (a) post-hoc depth correction applied where depth is consumed
  (`detection_lifter`, nvblox input) — recommended first. Either a fitted
  scalar + angle term, or (better) a range/angle-dependent correction
  **derived from the Calibmar port model** (see Fitting) — physically valid
  at all ranges instead of one working distance; (b) custom camera_info +
  external rectification — heavier.
- **Absorbing refraction into pinhole distortion only works at one working
  distance** (flat-port error grows with scene range — Seegräber et al.,
  arXiv:2405.18018). Explicit housing calibration is the only fit that holds
  from 1 m to 5 m; the pinhole re-fit below is a fallback/sanity check.
- The session's product is **bags, not numbers**. Fit offline; refit forever.

## Before pool day

- [ ] Finish all planned mechanical work on the camera/housing FIRST.
- [ ] Checkerboard: rigid backing (acrylic/dibond — foam warps wet), matte
      laminate, squares ≥80 mm so corners resolve at 3–4 m.
- [ ] **Measure the printed square size with calipers after lamination.**
      A 2% print-scale error becomes a 2% depth error forever.
- [ ] Confirm the ZED wrapper publishes RAW left+right images + camera_info
      (config flag) — the fit needs raw stereo pairs, not rectified depth.
- [ ] **Record the port's physical specs**: material (acrylic n≈1.49 /
      BK7 glass n≈1.52 / fused silica n≈1.46 — match to the actual port
      material) and thickness with calipers. Calibmar holds `t_glass` and
      refractive indices as fixed constants during housing calibration —
      they must be measured, not fitted.
- [ ] Export the ZED factory intrinsics (left+right K, distortion) — housing
      calibration treats camera intrinsics as known; factory values are that
      known.
- [ ] Tape-measure the gate prop and write the dimensions down (sign-to-sign,
      post spacing). This is the validation ruler and the future
      session-start check.

## At the pool

- [ ] Bench rules apply: single stack on the graph, `ROS_LOCALHOST_ONLY=1`,
      log conditions (water temp, housing identity, date).
- [ ] Record `ros2 bag` of raw left + right + camera_info for the whole
      session. Also keep DVL topics recording (enables the dimension-free
      cross-check below).
- [ ] Checkerboard coverage — this decides success:
  - ranges 1–5 m, tilts ±30–40°
  - **every image region, especially corners/edges** (flat-port distortion
    is edge-heavy)
  - 40–60 distinct views, moved slowly (underwater light is dim; motion
    blur silently ruins frames)
  - a weighted stand or pole beats a diver's hands
- [ ] Validation scene: the tape-measured prop at several ranges/angles.
- [ ] Plan B if visibility kills the checkerboard: the prop scene + DVL
      closure still yield the scalar correction (see below).

## Fitting and cross-checks

- **Primary fit — Calibmar housing calibration** (Seegräber et al.,
  arXiv:2405.18018; https://cau-git.rz.uni-kiel.de/inf-ag-koeser/calibmar —
  open-source GUI, Ceres/COLMAP-based). Feed it the ZED factory intrinsics
  (known), the measured `t_glass` + refractive indices (fixed constants), and
  the underwater checkerboard frames. It estimates the **flat-port normal
  (nx, ny, nz) and camera-to-glass distance r_flat** — validated to ~0.1–0.2°
  normal error. Use the **checkerboard**, not its ArUco auto-cal target:
  absolute distances need a known-scale target (their §4.3). Left and right
  camera each get a housing fit; stereo mode is checkerboard-only.
- From the fitted port model, ray-trace to generate the depth correction —
  a polynomial or LUT in (range, image radius) — and apply it in
  `detection_lifter` / at the nvblox input. This replaces the interim scalar.
- Fallback: fit stereo intrinsics/distortion offline (OpenCV) from the raw
  pairs; compare against factory values (expect ~1.33× focal scale). Valid
  only near the ranges it was fitted at — sanity check, not the product.
- **Prop-ruler check:** measured prop dimension in the landmark map ÷ taped
  dimension = residual scale error. Target ≈ 1.00.
- **DVL-closure check (no dimensions needed):** over an approach run, the
  change in raw vision range to a landmark ÷ DVL-integrated distance
  traveled = depth scale factor. Use RAW `landmark_detections` ranges (the
  fused map already contains the bias — circular).
- Two independent estimates agreeing within a few percent = trust the fit.

## After it lands

- [ ] Revert/retune the #90 ledger in one PR (sigma scale back down,
      association gate cap likely tightens; structure of both stays).
- [ ] Re-run the bag-replay regression: per-class landmark counts should
      collapse toward physical object counts; map scale should hit the taped
      dimensions.
- [ ] **Tag bags** `pre-watercal`/`post-watercal` — recordings made before
      the calibration carry the old optics forever and are not comparable.
- [ ] Add the 30-second session-start ruler check to the bench-test
      checklist: known object in view → size ratio ≈ 1.0 → dive. Ratio
      drifted → someone opened the housing → recalibrate before trusting
      vision.
