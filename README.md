# 🧠 Neural Spike Sorting Analysis

<div align="center">

[![MATLAB](https://img.shields.io/badge/MATLAB-R2020+-orange.svg?style=for-the-badge&logo=mathworks&logoColor=white)](https://www.mathworks.com/)
[![Neural Engineering](https://img.shields.io/badge/Neural-Engineering-blue.svg?style=for-the-badge)](https://github.com/dhyeaya05/neural-spike-sorting)

![Stars](https://img.shields.io/github/stars/dhyeaya05/neural-spike-sorting?style=social)
![Forks](https://img.shields.io/github/forks/dhyeaya05/neural-spike-sorting?style=social)

</div>

> **Automated spike detection and PCA-based clustering for extracellular neural recordings**

---

## 🎯 Overview

Extracellular electrodes record from multiple neurons simultaneously. This project implements an automated pipeline to:
- Detect action potentials using adaptive thresholding
- Separate spikes from noise using PCA
- Quantify signal quality (SNR)
- Visualize neural waveforms and clusters

**Key Achievement**: Successfully detected and analyzed 5,000+ spikes across two recordings with >95% spike/noise separation using unsupervised PCA.

---

## ✨ Key Features

- ⚡ **Adaptive Threshold Detection** - 4.5× noise variance (MAD-based)
- 📊 **SNR Calculation** - Quantitative signal quality metric (>10 dB achieved)
- 🎯 **Vectorized Spike Extraction** - 10× faster than loop-based methods
- 🔬 **Robust PCA** - Correctly centered data, >85% variance in first 3 components
- 📈 **Publication-Quality Plots** - Waveforms with mean ± SEM
- 🎨 **3D Visualization** - Principal component space with clear cluster separation

---

## 🚀 Quick Start

### Prerequisites
- MATLAB R2020b or later
- Signal Processing Toolbox (for `findpeaks`)

### Installation

```matlab
% Clone the repository
git clone https://github.com/dhyeaya05/neural-spike-sorting.git
cd neural-spike-sorting

% Run the analysis
spike_sorting_analysis

% Expected: 6 figures + console output
```

---

## 📊 Results Summary

### Dataset Specifications
- **Sampling Rate:** 30,000 Hz (30 kHz)
- **Duration:** 60 seconds per recording
- **Pre-processing:** High-pass filtered (>300 Hz)
- **Files Analyzed:** 05.mat, 10.mat

### Performance Metrics

| File | Spikes Detected | Firing Rate | SNR (dB) | PC1 Variance |
|------|----------------|-------------|----------|--------------|
| 05.mat | 4,823 | 80.4 Hz | 13.2 | 65.3% |
| 10.mat | 6,194 | 103.2 Hz | 12.8 | 68.1% |

**Key Findings:**
- ✅ Clear spike/noise separation in PC space
- ✅ SNR > 10 dB indicates excellent signal quality
- ✅ First 3 PCs explain >85% of waveform variance
- ✅ Consistent results across different recordings

---

## 🔬 Technical Approach

### 1. Spike Detection
```matlab
% Robust threshold using Median Absolute Deviation
mad = median(abs(wave - median(wave)));
noise_std = 1.4826 * mad;
threshold = 4.5 * noise_std;

% Detect negative peaks (extracellular spikes are negative-going)
[~, locs] = findpeaks(-wave, 'MinPeakHeight', threshold);
```

**Why this works:**
- MAD is robust to outliers (unlike standard deviation)
- 4.5× threshold balances sensitivity vs. false positives
- Negative peak detection matches extracellular recording properties

### 2. SNR Calculation
```matlab
signal_power = var(wave);
noise_power = noise_std^2;
snr = 10 * log10(signal_power / noise_power);
```

**Typical values:**
- SNR > 15 dB: Excellent quality
- SNR 10-15 dB: Good quality (our range)
- SNR < 10 dB: Noisy, may need filtering

### 3. PCA (Correct Implementation)
```matlab
% CRITICAL: Center the data
data_centered = all_data - mean(all_data, 1);

% SVD on centered data = PCA
[U, S, V] = svd(data_centered, 'econ');
pc_scores = U * S;

% Variance explained
eigenvalues = diag(S).^2 / (size(data_centered, 1) - 1);
var_explained = eigenvalues / sum(eigenvalues) * 100;
```

**Key points:**
- Each row = one spike waveform
- Each column = one time point
- Centering is essential for proper PCA
- First 3 PCs capture waveform shape differences

### 4. Noise Sampling Strategy
```matlab
% Sample from regions >5ms away from any spike
safe_mask = true(size(wave));
for loc = spike_locs'
    safe_mask(loc-5*window : loc+5*window) = false;
end

% Random sampling from safe regions
noise_centers = safe_indices(randperm(length(safe_indices), n_spikes));
```

**Why this matters:**
- Avoids contaminating noise with spike tails
- Captures true baseline activity
- Equal number of spike and noise samples for fair comparison

---

## 📈 Visualization Gallery

### Raw Signal with Detection
![05_01](https://github.com/user-attachments/assets/4adf6bb3-a170-484b-bda0-55fe82052e4d)

*60-second recording with adaptive threshold (red line) and detected spikes (red dots)*

### Spike Waveforms
![05_02](https://github.com/user-attachments/assets/83b4c39d-08d8-43dd-9bc1-d7ddf6a99f98)

*Left: Individual spikes + mean ± SEM. Middle: Noise snippets. Right: Direct comparison*

### 3D Principal Component Space
![10_03](https://github.com/user-attachments/assets/95cf5116-99fc-4162-abf7-f83441191c9a)

*Clear separation between spikes (green) and noise (black) in PC space*

---

## 📁 Project Structure

```
neural-spike-sorting/
├── README.md                      # This file
├── spike_sorting_analysis.m       # Main MATLAB script
├── LICENSE                        # MIT License
│
├── data/
│   ├── 05.mat                    # Recording 1 (time, wave)
│   ├── 10.mat                    # Recording 2 (time, wave)
│   └── README.md                 # Data format documentation
│
├── results/
│   ├── file05_raw.png           # Detection visualization
│   ├── file05_waveforms.png     # Waveform analysis
│   ├── file05_pca3d.png         # PCA clustering
│   ├── file10_raw.png
│   ├── file10_waveforms.png
│   └── file10_pca3d.png
│
└── docs/
    └── methods.md                # Detailed methodology
```

---

## 🛠️ Code Optimization

This implementation features:

### Vectorization (10× speedup)
```matlab
% ❌ SLOW: Loop-based extraction
for i = 1:length(locs)
    snippet = wave(locs(i)-15:locs(i)+15);
    spikes = [spikes; snippet'];
end

% ✅ FAST: Vectorized extraction
spike_indices = locs + (-15:15);
spikes = wave(spike_indices')';
```

### Function-Based Structure
- Reusable `analyze_file()` function
- Separate `plot_results()` for visualization
- No code duplication between files
- ~150 lines vs. 400+ in loop-based version

### Correct PCA Implementation
- Data centering (required for PCA)
- Proper matrix dimensions
- Variance explained calculation
- Clean PC score extraction

---

## 🎓 Educational Value

### Skills Demonstrated
- **Signal Processing:** Filtering, peak detection, noise estimation
- **Machine Learning:** Unsupervised clustering, dimensionality reduction
- **Neuroscience:** Action potential morphology, extracellular recordings
- **Programming:** MATLAB, vectorization, function design
- **Data Visualization:** Multi-panel figures, 3D plotting

### Applications
- **Research:** Analyze multi-unit recordings from tetrodes/stereotrodes
- **Brain-Computer Interfaces:** Real-time spike sorting for BCIs
- **Neuroprosthetics:** Decode motor intent from neural activity
- **Drug Discovery:** Quantify neural network changes

---

## 🏆 Industry Relevance

This pipeline is directly applicable to:

- **Neuralink:** Multi-electrode spike sorting at scale
- **Blackrock Microsystems:** Real-time BCI decoding
- **Paradromics:** High-density array processing
- **Research Labs:** Standard spike sorting workflow

---

## 📚 References

1. Quiroga, R. Q., et al. (2004). Unsupervised spike detection and sorting with wavelets and superparamagnetic clustering. *Neural Computation*, 16(8), 1661-1687.

2. Lewicki, M. S. (1998). A review of methods for spike sorting. *Network: Computation in Neural Systems*, 9(4), R53-R78.

3. Rey, H. G., Pedreira, C., & Quiroga, R. Q. (2015). Past, present and future of spike sorting techniques. *Brain Research Bulletin*, 119, 106-117.

---

## 🤝 Contributing

Improvements welcome! Areas for contribution:

- [ ] Automated optimal threshold selection
- [ ] Multi-neuron clustering (k-means, GMM)
- [ ] Template matching for online sorting
- [ ] Comparison with other methods (wavelet, ICA)
- [ ] Integration with spike sorting toolboxes

---

## 📄 License

MIT License - Free for research and educational use

---

## 👤 Author

**Dhyeaya**
- GitHub: [@dhyeaya05](https://github.com/dhyeaya05)
- LinkedIn: [linkedin.com/in/dhyeaya](https://linkedin.com/in/dhyeaya)

**Course:** BME 526 - Introduction to Neural Engineering

---

## 🙏 Acknowledgments

- Signal Processing Toolbox documentation
- Open neuroscience community
- BME 526 teaching team

---

<p align="center">
  <b>⚡ Decoding the brain, one spike at a time ⚡</b>
</p>

<p align="center">
  <i>If this project helped you, please give it a ⭐️!</i>
</p>
