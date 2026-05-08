# Industrial Vibration Analysis System for Predictive Maintenance (IVA-PM)

## Overview
The IVA-PM is a high-precision digital signal processing (DSP) platform designed for real-time monitoring of industrial rotating machinery. Utilizing an STM32 microcontroller for high-frequency data acquisition and a Raspberry Pi for spectral analysis, the system identifies mechanical anomalies through vibration signature analysis.

## System Architecture

### 1. Edge Data Acquisition (DAQ)
- **High-Speed Sampling**: STM32-based acquisition engine for capturing tri-axial accelerometer data at frequencies exceeding 5kHz.
- **Signal Conditioning**: Real-time filtering and normalization of raw piezoelectric sensor data.

### 2. Spectral Analysis & Signal Processing
- **Fast Fourier Transform (FFT)**: Implementation of FFT algorithms to convert time-domain vibration data into frequency-domain spectrums.
- **Harmonic Analysis**: Identification of characteristic defect frequencies associated with bearing failure, misalignment, and mechanical imbalance.

### 3. Predictive Maintenance Logic
- **Threshold-Based Alerts**: Automated monitoring against ISO 10816 vibration standards.
- **Trend Analytics**: Data logging for long-term health assessment and RUL (Remaining Useful Life) estimation.

## Technical Components
- **Microcontroller**: STM32 Series (ARM Cortex-M core).
- **Processing Host**: Raspberry Pi (Linux environment).
- **Interconnect**: SPI/I2C high-bandwidth interface between DAQ and Host.
- **Software Stack**: C/C++ (STM32), Python/NumPy/SciPy (Raspberry Pi).

## License
Distributed under the MIT License.
