# The HRI-15 dataset and source code will be released soon.
RG-HGR: Trust-Aware Hand Gesture Recognition Under Missing Landmarks for Safe Robot Manipulation

> [!IMPORTANT]
> Until then, this repository provides the benchmark results and sample clips of all 15 gestures.

RG-HGR is a reliability-guided graph–Mamba framework that recognizes dynamic hand gestures and turns them into robot commands. Hand trackers often lose landmarks because of self-occlusion, motion blur or changing light, yet a standard classifier still returns a confident command. RG-HGR estimates how far each landmark can be trusted, carries that trust through the whole network, and lets the robot move only when the evidence is sufficient.

*This repository accompanies a paper under double-blind review, so author information is withheld.*

<p align="center">
  <img src="assets/robot_setup.jpeg" width="420" alt="Kinova Gen3 arm on a mobile base with a vision sensor, objects and the operator's gesture">
  <br>
  <em>Experimental setup: Kinova Gen3 arm on a mobile base, vision sensor, manipulation objects and the operator's gesture.</em>
</p>

## Key results

- **Accurate:** 98.67 ± 0.38% accuracy on HRI-15 with 0.76 M parameters, the highest of the nine methods compared.
- **Robust to missing landmarks:** on HRI-15, Macro-F1 drops by only 0.99 points when 40% of the landmarks are removed at random.
- **Well calibrated:** expected calibration error (ECE) of 0.85% on HRI-15.
- **Able to hold back:** each recognition becomes `Execute`, `Wait` or `Reject`. On HRI-15, 92.3% of the test commands are executed, and 1.32% of those are wrong.
- **Tested on a real robot:** 58 of 75 end-to-end trials succeeded (77.3%) on a Kinova Gen3 mobile manipulator.

## How it works

1. **Reliability estimation.** Each landmark gets a reliability score from four cues: detector confidence, agreement with the motion predicted by a Kalman filter, detection of its neighboring landmarks, and tracking uncertainty.
2. **Landmark completion.** Landmarks that are missing for a short time are reconstructed and given their own trust value. Landmarks that do not belong to the gesture, such as those of an unused hand, are left out instead of being filled in.
3. **Feature extraction.** One feature stream describes the hand shape and the other describes the hand motion.
4. **Trust-aware encoder.** A hand graph models the joints within each frame, and multi-scale Mamba blocks model the gesture over time. Low-trust joints have less influence in both.
5. **Decision.** Calibrated class probabilities are combined with evidence checks to choose `Execute`, `Wait` or `Reject`.
6. **Robot execution.** An adaptive trajectory radial network (ATRN), trained from kinesthetic demonstrations, generates the arm motion toward the detected object.

## HRI-15 dataset

HRI-15 is a dynamic hand gesture dataset in which every gesture is tied to a robot command.

| Property | Value |
|---|---|
| Gesture classes | 15 (12 one-hand, 3 two-hand) |
| Sequences | 6,000 (400 per class) |
| Subjects | 20 |
| Environments | Laboratory and hostel |
| Landmarks | 21 per hand, 42 per frame, in 3D |
| Sequence length | 150 frames, recorded at 30 frames/s |
| Split (train / validation / test) | 4,200 / 900 / 900, subject-dependent |

### Gesture commands for Robot manipulation task execution

Click a clip to open it in full size.

<table>
  <tr>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Drop.gif"><img src="assets/gestures/Drop.gif" width="140" alt="Drop gesture"></a><br><b>Drop</b><br><small>Release the object at the target</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Emergency_Calling.gif"><img src="assets/gestures/Emergency_Calling.gif" width="140" alt="Emergency Calling gesture"></a><br><b>Emergency Calling</b><br><small>Raise an alert or stop the robot (two hands)</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Flip.gif"><img src="assets/gestures/Flip.gif" width="140" alt="Flip gesture"></a><br><b>Flip</b><br><small>Flip the object to the other face</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Pick.gif"><img src="assets/gestures/Pick.gif" width="140" alt="Pick gesture"></a><br><b>Pick</b><br><small>Grasp and pick up an object</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Pick_And_Pour.gif"><img src="assets/gestures/Pick_And_Pour.gif" width="140" alt="Pick and Pour gesture"></a><br><b>Pick and Pour</b><br><small>Pick up a container and pour</small></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Pick_and_Give.gif"><img src="assets/gestures/Pick_and_Give.gif" width="140" alt="Pick and Give gesture"></a><br><b>Pick and Give</b><br><small>Hand an object to the person</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Pick_and_Place.gif"><img src="assets/gestures/Pick_and_Place.gif" width="140" alt="Pick and Place gesture"></a><br><b>Pick and Place</b><br><small>Place an object at a given location</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Push.gif"><img src="assets/gestures/Push.gif" width="140" alt="Push gesture"></a><br><b>Push</b><br><small>Push the object along the surface</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Receive.gif"><img src="assets/gestures/Receive.gif" width="140" alt="Receive gesture"></a><br><b>Receive</b><br><small>Receive an object from the person</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Rotate.gif"><img src="assets/gestures/Rotate.gif" width="140" alt="Rotate gesture"></a><br><b>Rotate</b><br><small>Rotate the object or end-effector</small></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Swipe_Left.gif"><img src="assets/gestures/Swipe_Left.gif" width="140" alt="Swipe Left gesture"></a><br><b>Swipe Left</b><br><small>Move leftward in the task frame</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Swipe_Right.gif"><img src="assets/gestures/Swipe_Right.gif" width="140" alt="Swipe Right gesture"></a><br><b>Swipe Right</b><br><small>Move rightward in the task frame</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Task_Compeletion.gif"><img src="assets/gestures/Task_Compeletion.gif" width="140" alt="Task Completion gesture"></a><br><b>Task Completion</b><br><small>Acknowledge task completion (two hands)</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Wave.gif"><img src="assets/gestures/Wave.gif" width="140" alt="Wave gesture"></a><br><b>Wave</b><br><small>Start interaction with the robot</small></td>
    <td align="center" valign="top" width="20%"><a href="Gesture_Representation/Wipe.gif"><img src="assets/gestures/Wipe.gif" width="140" alt="Wiping gesture"></a><br><b>Wiping</b><br><small>Wipe the table surface (two hands)</small></td>
  </tr>
</table>

## Comparison on HRI-15

| Method | Params (M) | Accuracy (%) | Macro-F1 (%) | ECE (%) |
|---|:---:|:---:|:---:|:---:|
| [HG-GCN](HRI-15/HG-GCN%20H42%20adaptation) | 1.45 | 96.33 | 96.32 | 4.62 |
| [DG-STA](HRI-15/DG-STA%20H42%20adaptation) | 0.28 | 95.22 | 95.22 | 4.81 |
| [Shift-GCN (J)](HRI-15/Shift-GCN-Joint) | 0.78 | 96.44 | 96.49 | 2.55 |
| [EfficientGCN-B0](HRI-15/Efficient-GCN-B0) | 0.30 | 95.89 | 95.89 | 2.70 |
| [DSTSA-GCN (J)](HRI-15/DSTSA-GCN%20%28J%29) | 1.43 | 93.89 | 93.72 | 11.06 |
| [GESTRO](HRI-15/GESTRO%20H42%20BiLSTM-Attention%20adaptation) | 9.43 | 94.89 | 94.88 | 4.17 |
| [LPSF](HRI-15/Learnable%20Path%20Signature%20Features%20H42%20adaptation) | **0.07** | 95.22 | 95.22 | 3.59 |
| [ResGCNeXt](HRI-15/ResGCNeXt%20H42%20adaptation) † | 0.35 | 40.00 | 27.58 | 23.19 |
| [**RG-HGR (ours)**](HRI-15/RG-HGR) | 0.76 | **98.67** | **98.67** | **0.85** |

† Did not converge under this protocol; listed for completeness. Lower ECE is better. Select a method to open its plots.

The table shows one run per method on the same 900 test sequences. The baselines were trained on clean sequences, while RG-HGR was also trained with simulated landmark loss and its probabilities are temperature-scaled. All metrics, including latency, are in [`HRI-15/overall.csv`](HRI-15/overall.csv).

## Robustness to missing landmarks

<p align="center">
  <a href="assets/robustness_curves.pdf"><img src="assets/robustness_curves.png" width="100%" alt="Macro-F1 against the percentage of removed landmarks on HRI-15, SHREC'21 and Net4U"></a>
  <br>
  <em>Macro-F1 against the percentage of randomly removed landmarks on (a) HRI-15, (b) SHREC'21 and (c) Net4U. RG-HGR is drawn in black.</em>
</p>

With 40% of the landmarks removed, RG-HGR keeps 97.68% Macro-F1 on HRI-15, and the next best method, DG-STA, reaches 93.77%. With 50% removed, RG-HGR falls to 81.48% but still ranks first.

## Results on SHREC'21 and Net4U

Both public datasets were converted to the same 42-landmark format, so these numbers are not comparable with published leaderboards.

- **SHREC'21** (102 test sequences): RG-HGR reaches 100.00% Macro-F1, ahead of GESTRO (98.03%). All metrics: [`SHREC'21/overall.csv`](SHREC%2721/overall.csv)
- **Net4U** (256 test sequences): RG-HGR reaches 97.70% Macro-F1, behind EfficientGCN-B0 (99.21%) and GESTRO (98.41%) on clean data. With 30–50% of the landmarks removed, it is the most robust method. All metrics: [`Net4U/overall.csv`](Net4U/overall.csv)

## RG-HGR plots on HRI-15

<table>
  <tr>
    <td align="center" width="50%"><img src="HRI-15/RG-HGR/confusion_matrix_test.png" width="400" alt="Confusion matrix of RG-HGR on the HRI-15 test set"><br><small>Test confusion matrix</small></td>
    <td align="center" width="50%"><img src="HRI-15/RG-HGR/tsne_test_3d.png" width="400" alt="3D t-SNE of RG-HGR test embeddings on HRI-15"><br><small>3D t-SNE of the test embeddings</small></td>
  </tr>
</table>

## Real-robot experiments

<p align="center">
  <a href="assets/Wipe_blue_tshirt.pdf"><img src="assets/Wipe_blue_tshirt.png" width="90%" alt="Wiping gesture performed by the operator"></a>
  <br>
  <em>(a) Wiping gesture performed by the operator, from left to right.</em>
</p>

<p align="center">
  <a href="assets/Robot%20execution%20for%20wipe.pdf"><img src="assets/Robot execution for wipe.pdf" width="90%" alt="Kinova Gen3 arm wiping the table"></a>
  <br>
  <em>(b) Corresponding Kinova Gen3 execution through ATRN after an Execute decision, from left to right.</em>
</p>

Each of the 15 commands was tried five times on a Kinova Gen3 arm mounted on a mobile base. A trial counts as a success only if the gesture is recognized and the robot completes the task. Of the 75 trials, 58 succeeded (77.3%). Seven failures came from gesture recognition and ten from robot execution: missed object detections, depth errors at the grasp point, and arm singularities.

## Repository structure

```text
RG_HGR_Benchmarking/
├── Gesture_Representation/    Sample clip of each HRI-15 gesture
├── HRI-15/
│   ├── overall.csv            All metrics of the nine methods
│   ├── RG-HGR/                Plots of the proposed method
│   └── ...                    One folder per baseline
├── SHREC'21/                  Same layout as HRI-15
├── Net4U/                     Same layout as HRI-15
├── assets/                    Images used in this README
└── README.md
```

Every method folder holds the accuracy curve, the loss curve, and the confusion matrix and 3D t-SNE plot for the training and test sets.

### Columns in `overall.csv`

| Column | Meaning |
|---|---|
| Accuracy SD | Sampling standard deviation of the test accuracy |
| ECE | Expected calibration error; lower is better |
| Coverage | Share of test sequences executed at a common operating point |
| FTR | False-trigger rate: share of executed sequences that are wrong |
| E2E latency | End-to-end time per sequence |
| Macro-F1 M10–M50 | Macro-F1 with 10–50% of the landmarks removed at random |
| Macro-F1 O30–O50 | Macro-F1 with one finger hidden for 30–50% of the frames |

Accuracy SD, Coverage, FTR and the full set of M and O columns are given for HRI-15. The SHREC'21 and Net4U files contain M30 and M50.

## Citation

Citation details will be added after the peer review process is completed.
