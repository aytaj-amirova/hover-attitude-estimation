# Findings

## Part 1: roll and pitch

### 1. Raw data

![Raw data](figures/01_raw_data.png)

- $a_z$ is about -1.03 g. This is gravity, so the aircraft is almost level.
- The accelerations jump by about ±0.4 g, which is too much for a calm hover.
- p and q are not centred on 0. The average is +0.0030 rad/s for p and -0.0020 rad/s for q.
- At 4 s the aircraft turns around its vertical axis by about 6°. This is real motion.

### 2. The jumps are a 60 Hz vibration

![Vibration](figures/02_vibration.png)

If it was random noise, the spectrum would be flat. We see one spike at 60 Hz instead, with 0.40 g on all three axes. It is more than 500 times higher than the background. The gyroscope doesn't show it, so the aircraft shakes but doesn't rotate with it.

If we take this wave out, only 0.020 g of noise is left.

### 3. Angles from the accelerometer

```math
\phi = \mathrm{atan2}(-a_y, -a_z), \qquad \theta = \mathrm{atan2}\left(a_x, \sqrt{a_y^2 + a_z^2}\right)
```

![Angles from the accelerometer](figures/03_accelerometer_angles.png)

| | Roll | Pitch |
|---|---|---|
| Average of all angles | -2.48° | 3.94° |
| Standard deviation | 16.7° | 15.9° |
| Angle of the average acceleration | 1.81° | 0.26° |

The average of the angles is wrong too. atan2 is not linear, so the pushes up and down don't cancel. If we average the acceleration first, the vibration cancels before we calculate the angle. We use this as the reference.

### 4. Vibration removed before atan2

![Vibration removed](figures/04_vibration_removed.png)

We subtracted the 60 Hz wave from the accelerations and calculated the angles again. Now the average is correct: roll 1.81° ± 1.11°, pitch 0.26° ± 1.14°.

### 5. Angles from the gyroscope

```math
\dot\phi = p + (q\sin\phi + r\cos\phi)\tan\theta, \qquad \dot\theta = q\cos\phi - r\sin\phi
```

![Angles from the gyroscope](figures/05_gyroscope_angles.png)

The gyroscope only measures changes, so we start from the accelerometer reference and add up the rates. In 10 s roll changes by +1.65° and pitch by -1.52°.

This is mostly not real motion, because the accelerometer stays almost at the same angle:

| Last second | Gyroscope | Accelerometer | Drift we see | Bias × 9.5 s |
|---|---|---|---|---|
| Roll | 3.38° | 1.81° | +1.57° | +1.63° |
| Pitch | -1.19° | 0.27° | -1.46° | -1.10° |

So the bias explains most of the drift. The rest in pitch comes mainly from the yaw turn at 4 s.

### 6. Both methods together

![Comparison](figures/06_comparison.png)

The accelerometer is noisy but doesn't drift. The gyroscope is smooth but drifts. They have opposite problems, so it makes sense to combine them.

### 7. Sensor errors and their effect

| Error | Measured | How it gets into the angle | Roll | Pitch |
|---|---|---|---|---|
| Gyro bias | p +0.0030, q -0.0020 rad/s | bias × t | 1.71° in 10 s | -1.15° in 10 s |
| Vibration | 0.40 g at 60 Hz | read as tilt | ±16.7°, average wrong by -4.3° | ±15.9°, average wrong by +3.7° |
| Accelerometer noise | ay 0.0200 g, ax 0.0205 g | noise / gravity | ±1.11° | ±1.14° |
| Gyro noise | p 0.00102, q 0.00101 rad/s | noise × √(Δt × t) | 0.013° after 10 s | 0.013° after 10 s |

Only the gyro errors grow with time, because we add up the rates.

### 8. Corrections

**Solution 1: subtract the gyro bias.** The bias is the average of the first 3.5 s, before the yaw turn. We subtract it from every sample. The drift in 10 s goes from 1.65° to 0.01° in roll and from -1.52° to -0.20° in pitch. What is left in pitch comes mostly from the yaw turn.

![Bias removed](figures/07_bias_removed.png)

**Solution 2: low-pass filter.** The tilt changes slowly and the vibration is fast, so a filter can separate them. We used a 4th order Butterworth filter at 5 Hz, before atan2. The standard deviation goes from 16.7° to 0.26° in roll and from 15.9° to 0.26° in pitch.

![Low-pass filter](figures/08_low_pass_filter.png)

**Solution 3: complementary filter.** At every step we move the angle with the gyroscope and pull it a little towards the accelerometer angle (99.5% and 0.5%). It uses the results of solutions 1 and 2. We get roll 1.81° ± 0.06° and pitch 0.23° ± 0.07°.

![Complementary filter](figures/09_complementary_filter.png)

**Solution 4: Kalman filter.** It also combines both sensors, but it calculates the weight itself and learns the gyro bias. We get roll 1.85° ± 0.08° and pitch 0.27° ± 0.09°. The learned bias is +0.0027 rad/s for p and -0.0026 rad/s for q. It is close to what we measured but not exact, because 10 s is short.

![Kalman filter](figures/10_kalman_filter.png)

On this recording solutions 3 and 4 work about equally well.

### 9. What if the wind pushes the aircraft?

The accelerometer feels a push and our formula reads it as tilt. The gyroscope doesn't notice it, because the aircraft doesn't rotate. So we can compare the two:

- If the angles are close, the Kalman filter works as usual.
- If they are far apart, it is probably a push. Then we use only the gyroscope until the push is over.

There is no push like this in our recording, so we haven't tested this. It is our suggestion for a real flight.

## Part 2: height and vertical speed

### Why the IMU is not enough

The IMU measures acceleration and rotation, but not height. We have to add up the acceleration to get speed, and add up the speed to get height. If the acceleration has a small constant error b, the speed error is b · t and the height error is ½ · b · t².

### What each sensor measures matters

| Sensor | It measures | To get height | Height error after time t |
|---|---|---|---|
| IMU | acceleration | add up twice | ½ · b · t² |
| GPS speed | speed | add up once | b · t |
| Barometer | air pressure | no adding up | stays about b |
| GPS height | signal travel time | no adding up | stays about b |
| Radio altimeter | echo travel time | no adding up | stays about b |

The IMU is better for a few seconds, because it is fast and smooth. The other sensors are better over a longer time. So we need both.

### Redundancy

If we use one sensor, we won't know when it is wrong. If we use two, we see that they don't match, but not which one is wrong. If we use three, we can usually find the wrong one.

Sudden errors can come from the flight conditions or from the system design. For example, a gust changes the air pressure for a moment, and a barometer in the propeller air will read wrong.

### Depending on GPS

GPS works all over the world, gives position and speed, and its error doesn't keep growing. But it is slower than the IMU, we can lose the signal in a city, and someone can block it or fake it. So we would use it with other sensors, not alone.

### The algorithm

![Flowchart](figures/part2_flowchart.png)

| Problem | What the algorithm does |
|---|---|
| Noise | Corrects only a little each time, so the height doesn't jump |
| Sudden wrong value | Ignores it and goes on with the IMU |
| IMU drift | Keeps correcting it with the other sensors |
| Weather changes | Uses GPS to correct the barometer |
| GPS is lost | Goes on with the barometer and the IMU |

We couldn't test this, because our data only has an IMU. The next step would be to try it with a real barometer and GPS.

Sources are in [references.md](references.md).
