# Data Directory

## Overview

This directory contains extracellular neural recordings from multi-unit electrodes.

## Files

- **05.mat** - Recording 1 (60 seconds, 30 kHz sampling)
- **10.mat** - Recording 2 (60 seconds, 30 kHz sampling)

## Data Format

Each `.mat` file contains two variables:

```matlab
time  % Vector of timestamps (seconds)
      % Length: 1,800,000 samples
      % Range: 0 to 60 seconds

wave  % Vector of voltage measurements (microvolts)
      % Length: 1,800,000 samples
      % Pre-processed: High-pass filtered (>300 Hz)
```

## Loading Data

```matlab
% Load file
data = load('05.mat');

% Access variables
time = data.time;  % 1,800,000 x 1 vector
wave = data.wave;  % 1,800,000 x 1 vector

% Sampling rate
fs = 30000;  % 30 kHz
dt = 1/fs;   % 0.0333 ms
```

## Recording Details

- **Electrode Type:** Tetrode or stereotrode
- **Recording Setup:** Extracellular multi-unit
- **Animal Model:** [Specify if known]
- **Brain Region:** [Specify if known]
- **Preprocessing:** High-pass filtered to remove slow drifts

## Expected Signal Properties

- **Spike Duration:** 1-2 ms
- **Spike Amplitude:** 50-200 µV (negative-going)
- **Noise Level:** 10-30 µV RMS
- **Typical SNR:** 10-15 dB
- **Firing Rates:** 50-150 Hz (multi-unit)

## Data Usage

This data is used for educational purposes in BME 526 - Introduction to Neural Engineering.

**Analysis Pipeline:**
1. Load data
2. Detect spikes (threshold crossing)
3. Extract waveforms (±1 ms around peaks)
4. Perform PCA for clustering
5. Separate individual neurons

## Notes

- Data is already filtered (>300 Hz high-pass)
- No further preprocessing required
- Spikes appear as negative deflections
- Multiple neurons may be present in each recording
