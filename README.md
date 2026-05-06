# FPGA-Based Siren Detection Accelerator for Smart Traffic Management

**Team Name:** Dual Cores (Mari Venkatesh M and Adithya Ram S)[cite: 4]

**Application Domain:** Traffic Management System / Edge AI[cite: 4]

## Project Overview
The rapid detection of emergency vehicle sirens is critical for autonomous vehicle navigation and intelligent traffic management[cite: 4]. Current cloud-based AI solutions suffer from network latency, while local CPU/GPU processing is power-intensive[cite: 4]. 

This project proposes a highly optimized, low-power Edge AI solution using a Hardware-Software Co-design approach on a Zynq-7020 SOC FPGA[cite: 4]. By heavily optimizing a custom 1D-Convolutional Neural Network (CNN) through INT8 quantization and physical hardware acceleration, this system achieves a pure inference latency of 31.00 µs while consuming less than 0.07 W of Programmable Logic (PL) power[cite: 4].

## The Acoustic Challenge
If an AI only analyzes raw audio volume, a car horn and a siren sound practically identical[cite: 4]. Our solution utilizes a Hardware-Accelerated Fast Fourier Transform (FFT) combined with a hardware-level bandpass filter (500-2000 Hz) to isolate the specific diagonal "sweep" of a siren[cite: 4].

![Acoustic Feature Extraction](signsl_comp.png)

## 1D-CNN Model Architecture
The custom neural network was engineered specifically for DSP slice utilization, consisting of exactly 3,730 parameters, allowing the entire weight matrix to fit strictly within internal Block RAM (BRAM)[cite: 4].

*   **Input Audio Features:** 2D Tensor (16 frequency channels × 8 time steps) flattened to a 1D 128-element Array[cite: 4].
*   **Layer 1 (1D Convolution):** 32 filters, Kernel=3, stride=1 + ReLU. Output: (32 channels × 8 time steps)[cite: 4].
*   **Layer 2 (Max Pooling):** Kernel=2 (Downsamples temporal axis). Output: (32 channels × 4 time steps)[cite: 4].
*   **Layer 3 (Flatten & Dense FC1):** 128-element flat array → 16 neurons + ReLU. Output: (16)[cite: 4].
*   **Layer 4 (Dense Gate FC2):** 16 neurons → 2 Output classes (Siren vs. Traffic). Output: (2)[cite: 4].
*   **Output Signal:** Boolean Logic Level (1 = Siren Detected, 0 = Normal Traffic)[cite: 4].

## Hardware Integration & Deployment
The system is built on a heterogeneous Zynq-7020 architecture[cite: 4]. The ARM Cortex-A9 runs a bare-metal C application for audio ingestion, offloading the heavy MAC operations to the High-Level Synthesis (HLS) generated IP block via a high-speed AXI4-Stream DMA pipeline[cite: 4].

**Key Hardware Optimizations:**
*   **INT8 Quantization:** All weights, biases, and activations were scaled to 8-bit integers, completely eliminating floating-point operations[cite: 4].
*   **"BRAM Shelf" Architecture:** Incoming audio features are cached locally into BRAM, allowing the compute kernel to bypass continuous AXI handshaking delays during nested convolution loops[cite: 4].
*   **Sensor Fusion (Recall Mitigation):** While a single node has an 80% recall, deploying three acoustically independent nodes (N=3) reduces the system-level miss probability to 0.008, yielding an effective system recall of 99.2%[cite: 4].

![Deployment on ZedBoard](zedboard.png)

## Performance Metrics & Analysis

### Table 1: Comparative Edge AI Performance
| Platform | Inference Latency | System Power | Architecture |
| :--- | :--- | :--- | :--- |
| Raspberry Pi 4 (CPU) | ~15.00 ms[cite: 4] | 5.0 W[cite: 4] | 32bit ARM Cortex[cite: 4] |
| Nvidia Jetson Nano (GPU) | ~4.00 ms[cite: 4] | 10.0 W[cite: 4] | 128-core Maxwell GPU[cite: 4] |
| **Proposed Zynq-7020 FPGA** | **0.031 ms**[cite: 4] | **1.77 W SoC (0.07W PL)**[cite: 4] | **Custom INT8 Pipeline**[cite: 4] |

### Table 2: Post-Implementation Resource Utilization
| Resource Type | Utilized | Available | Utilization % |
| :--- | :--- | :--- | :--- |
| LUT (Look-Up Tables) | 2,561[cite: 4] | 53,200[cite: 4] | 4.81%[cite: 4] |
| FF (Flip-Flops) | 3,748[cite: 4] | 106,400[cite: 4] | 3.52%[cite: 4] |
| BRAM (Block RAM) | 16[cite: 4] | 140[cite: 4] | 11.43%[cite: 4] |
| DSP (Digital Signal Processors) | 81[cite: 4] | 220[cite: 4] | 36.82%[cite: 4] |

### Table 3: BRAM Allocation Strategy
| Memory Element | BRAM Tiles Allocated |
| :--- | :--- |
| Input Audio Buffer (BRAM Shelf) | 1[cite: 4] |
| Conv1 Weights | 4[cite: 4] |
| FC1 Weights | 10[cite: 4] |
| FC2 Weights | 1[cite: 4] |
| **Total Utilized** | **16/140**[cite: 4] |

## Repository Contents
*   `aimodel-trainning.ipynb`: Jupyter notebook containing the dataset preprocessing, CNN definition, and INT8 quantization pipeline.
*   `Dual_Core_Designfiles.zip`: Complete Vivado/Vitis project directories, RTL sources, and HLS C++ code.
*   `Dual_Cores_TechnicalReport.pdf`: Comprehensive project documentation and theoretical analysis.
*   `Dual_Cores.mp4`: Video demonstration of the hardware operation.
*   `signsl_comp.png` / `zedboard.png`: Reference images.