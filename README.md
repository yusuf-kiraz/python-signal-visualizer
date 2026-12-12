🇹🇷 [Türkçe okuma için buraya tıklayın](README.tr.md)

# Signals and Systems — Signal Visualizer

An interactive desktop application built with Python (`CustomTkinter` and `Matplotlib`) for visualizing 20 fundamental and special continuous-time and discrete-time signals in real time.

![Application Screenshot](screenshot.png)

> **Note:** The graphical user interface (GUI) labels are currently in Turkish, as the application was originally developed for a university coursework submission.

## Features
- **20-Signal Library:** 10 Basic Continuous-Time Signals and 10 Discrete / Periodic / Modulated Signals.
- **Real-Time Parameter Control:** Instant plot and mathematical formula updates via Amplitude ($A$) and Frequency / Scale ($f$) sliders.
- **Smart Axis Scaling:** Fixed amplitude ranges of `[-0.8, 5.5]` for non-negative signals and `[-5.5, 5.5]` for bipolar signals.
- **Modern UI:** Clean, minimalist desktop interface with dark theme support.

## Supported Signals

**Basic Signals (10):**
1. Unit Impulse (Approx) $\delta_w(t)$
2. Unit Step $u(t)$
3. Unit Ramp $r(t)$
4. Signum Function $\text{sgn}(t)$
5. Rectangular Pulse $\text{rect}(t)$
6. Triangular Pulse $\text{tri}(t)$
7. Sinc Function $\text{sinc}(t)$
8. Decaying Exponential $e^{-at}u(t)$
9. Sine Wave $\sin(2\pi f t)$
10. Cosine Wave $\cos(2\pi f t)$

**Other Signals (10):**
1. Discrete Unit Impulse $\delta[n]$
2. Discrete Unit Step $u[n]$
3. Discrete Ramp $r[n]$
4. Discrete Exponential $a^n u[n]$
5. Discrete Sinusoid $\sin(\omega n)$
6. Square Wave
7. Sawtooth Wave
8. Damped Sinusoid
9. Gaussian Pulse
10. Amplitude Modulation (AM)

## Installation & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/yusuf-kiraz/python-signal-visualizer.git
   cd python-signal-visualizer
   ```

2. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the application:
   ```bash
   python3 main.py
   ```

## Tech Stack
- Python 3
- CustomTkinter
- Matplotlib
- NumPy & SciPy