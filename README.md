# Roll and pitch estimation in hover

This project has two parts:

- **Part 1:** we calculate the roll and pitch angles of a hovering aircraft from raw IMU data, look at which sensor errors make the angles wrong, and correct them.
- **Part 2:** we design a sensor fusion algorithm for height and vertical speed (z-axis).

The data is a 10 second hover recording with 2000 samples (200 per second).

## Results

| Method | Roll [deg] | Pitch [deg] |
|---|---|---|
| Accelerometer only | -2.48 ± 16.70 | 3.94 ± 15.92 |
| Gyroscope only | drifts +1.65 in 10 s | drifts -1.52 in 10 s |
| 1. Gyro bias subtracted | drifts +0.01 in 10 s | drifts -0.20 in 10 s |
| 2. Low-pass filter on the accelerometer | 1.82 ± 0.26 | 0.27 ± 0.26 |
| 3. Complementary filter | 1.81 ± 0.06 | 0.23 ± 0.07 |
| 4. Kalman filter | 1.85 ± 0.08 | 0.27 ± 0.09 |

± is the standard deviation. For the filters (2 to 4) the first second is left out, because they are still settling.

The aircraft hovers with about 1.8° of roll and 0.3° of pitch.

## Part 1: roll and pitch

### The two methods

The accelerometer feels gravity, so we can calculate the tilt from it. It doesn't drift, but the aircraft vibrates at 60 Hz and this makes the angles jump. The gyroscope measures rotation, so we add up the rates to get the angles. The result is smooth, but it slowly moves away from the real angle.

![Accelerometer and gyroscope angles together](figures/06_comparison.png)

### What makes the angles wrong

| Error | Measured | Effect on roll | Effect on pitch |
|---|---|---|---|
| Gyro bias | p +0.0030, q -0.0020 rad/s | drift 1.71° in 10 s | drift -1.15° in 10 s |
| Vibration | 0.40 g at 60 Hz | ±16.7°, average wrong by -4.3° | ±15.9°, average wrong by +3.7° |
| Accelerometer noise | ay 0.0200 g, ax 0.0205 g | ±1.11° | ±1.14° |
| Gyro noise | p 0.00102, q 0.00101 rad/s | 0.013° after 10 s | 0.013° after 10 s |

The bias and the vibration are the two big ones, so we correct them first. Then we combine both sensors.

### After the correction

The complementary filter (dark line) is smooth like the gyroscope and stays level like the accelerometer.

![Complementary filter](figures/09_complementary_filter.png)

All steps and plots are in [findings.md](findings.md).

## Part 2: height and vertical speed

An IMU doesn't measure height. We would have to add up the acceleration twice, so even a small error grows with t². This is why we add a barometer, GPS and a radio altimeter. The Kalman filter predicts with the IMU and corrects with the other sensors.

![Flowchart of the algorithm](figures/part2_flowchart.png)

Our data only has an IMU, so we couldn't test this part. It is a design.

## Files

| File | What is in it |
|---|---|
| [part1.ipynb](part1.ipynb) | All calculations and plots for Part 1 |
| [findings.md](findings.md) | What we did and what we found, step by step |
| [slides/presentation.pdf](slides/presentation.pdf) | The presentation, Part 1 and Part 2 |
| [references.md](references.md) | Sources |
| `data/veriseti.csv` | The IMU recording |
| `results/` | Calculated angles for every sample |
| `figures/` | Plots from the notebook and the flowchart |

Columns in the data: `time` [s], `ax, ay, az` [g], `gx, gy, gz` [rad/s], which are the body rates p, q, r. The axes are x forward, y right, z down.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook part1.ipynb
```

If you run all cells, the files in `figures/` and `results/` are created again. The flowchart is not made by the notebook.
