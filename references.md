# References

The formulas and methods come from these sources. The numbers for Part 1 come from our own data.

## Part 1

| Topic | Source |
|---|---|
| IMU errors, bias and noise | Woodman (2007), [An Introduction to Inertial Navigation](https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-696.html), UCAM-CL-TR-696, University of Cambridge |
| Inertial sensors | Titterton & Weston (2004), *Strapdown Inertial Navigation Technology*, 2nd ed. |
| Roll and pitch from the accelerometer | Pedley (2013), [Tilt Sensing Using a Three-Axis Accelerometer](https://www.nxp.jp/docs/en/application-note/AN3461.pdf), NXP AN3461 |
| 3-2-1 Euler angles and body rates | Stevens, Lewis & Johnson (2015), *Aircraft Control and Simulation*, 3rd ed. |
| Vibration | ArduPilot, [Measuring Vibration](https://ardupilot.org/copter/docs/common-measuring-vibration.html) |
| Vibration that shifts the average | Pham & DeSimone, [Vibration Rectification in MEMS Accelerometers](https://www.analog.com/en/resources/technical-articles/vibration-rectification-in-mems-accelerometers.html), Analog Devices |
| Fourier transform | 3Blue1Brown, [But what is the Fourier Transform?](https://www.youtube.com/watch?v=spUNpyF58BY) |
| Low-pass filter | [SciPy documentation, scipy.signal](https://docs.scipy.org/doc/scipy/reference/signal.html) |
| Complementary filter | Higgins (1975), A comparison of complementary and Kalman filtering, *IEEE Trans. AES*, 11(3) |
| Complementary filter | Colton (2007), *The Balance Filter*, MIT |
| Complementary filter | AHRS documentation, [Complementary Filter](https://ahrs.readthedocs.io/en/stable/filters/complementary.html) |
| Kalman filter | Kalman (1960), A new approach to linear filtering and prediction problems, *J. Basic Engineering*, 82(1) |
| Kalman filter | Welch & Bishop, [An Introduction to the Kalman Filter](https://www.cs.unc.edu/~welch/kalman/kalmanIntro.html), TR 95-041 |
| Push read as tilt | Euston et al. (2008), A complementary filter for attitude estimation of a fixed-wing UAV, *IROS* |
| Push read as tilt | Douglas, MathWorks, [Sensor Fusion Part 2](https://www.mathworks.com/videos/sensor-fusion-part-2-fusing-a-mag-accel-and-gyro-to-estimate-orientation-1569411056638.html) |
| Comparing a sensor with the prediction | Groves (2013), *Principles of GNSS, Inertial, and Multisensor Integrated Navigation Systems*, 2nd ed. |

## Part 2

- Woodman (2007) and Groves (2013), see above
- U.S. Department of Defense (2020), *GPS Standard Positioning Service Performance Standard*, 5th ed.
- Bosch Sensortec, *BMP388 Digital Pressure Sensor*, datasheet
- PX4 Autopilot documentation, *Using the ECL EKF*
- ArduPilot documentation: *Ground Effect*, *Windspeed and Baro*, *Thrust Compensation of Barometer*
- NTIA (2014), *Federal Spectrum Use Summary, 4200-4400 MHz*
- PolyU AAE Virtual Lab, *Three Channels and a Vote*
- Lacagnina (2010), Automation at Odds, *AeroSafety World*, June 2010
- EASA, *Safety Information Bulletin 2022-02R4, GNSS Outage and Alterations*
- FAA, *5G and Aviation Safety*
