# Instrument Tuner Skill

## Overview

This skill provides comprehensive guidance for building professional-grade guitar and bass tuners. It addresses the critical engineering challenges that separate consumer-grade tuning apps from professional hardware-equivalent implementations.

**Target Platform (Phase 1)**: iOS with React Native/Expo
**Future Platforms (Phase 2)**: Android, Web

---

## When to Use This Skill

Use `/instrument-tuner` when:
- Building a chromatic tuner for guitar or bass
- Implementing pitch detection algorithms
- Solving bass frequency detection challenges
- Creating strobe or needle tuner visualizations
- Optimizing real-time audio DSP performance
- Configuring iOS audio sessions for instrument input

---

## Critical Understanding: Why Most Tuners Fail

### The Market Gap

The App Store is saturated with basic tuning apps, but professional musicians lack tools matching hardware standards. Success requires:
- **Sub-cent accuracy** (professional intonation demands ~1 cent precision)
- **Ultra-low latency** (psychoacoustic disconnect when display lags)
- **Bass frequency robustness** (fundamentally different engineering challenge)

### The Bass Problem (Critical Pain Point)

| String | Frequency | Challenge |
|--------|-----------|-----------|
| Low B (5-string bass) | 30.9 Hz | Period = 32.4ms; requires extended analysis windows |
| Low E (bass/guitar) | 41.2 Hz | iPhone mics capture negligible energy below 100 Hz |
| G1 | 49 Hz | Dangerously close to 50Hz mains hum |
| B1 | 61.7 Hz | Dangerously close to 60Hz mains hum |

**Common Failure**: Octave jumping (locking to 82.4 Hz instead of 41.2 Hz fundamental)

**Root Cause**: When fundamental frequency energy falls below microphone noise floor, naive algorithms identify the strongest harmonic instead.

---

## Acoustic Physics Foundation

### Inharmonicity in Stiff Strings

Real guitar/bass strings deviate from ideal harmonic series due to stiffness. The nth partial frequency:

```
f_n = n * f_0 * sqrt(1 + B * n^2)
```

Where B is the inharmonicity coefficient depending on:
- String radius
- Young's modulus
- Tension

**Impact**: Spectral comb filters misalign with actual partials, causing jitter or lock failure. Algorithms must tolerate quasi-periodicity.

### Missing Fundamental Phenomenon

When fundamental frequency energy (e.g., 41.2 Hz) falls below microphone noise floor:
- Human ear reconstructs "virtual pitch" from harmonic spacing
- Naive FFT peak-picker identifies strongest harmonic (82.4 Hz) instead

**Solution**: Reconstruct missing fundamental through:
- Waveform envelope periodicity analysis
- Harmonic spacing correlation (not peak energy measurement)

---

## Pitch Detection Algorithm Architecture

### Why FFT Alone Fails

FFT trades time and frequency resolution (Heisenberg-Gabor limit):

```
Frequency Resolution = Sample Rate / Window Size
```

At 44.1 kHz with 1024-sample buffer: resolution ≈ 43 Hz

This **cannot distinguish Low E (41.2 Hz) from F (43.6 Hz)** without:
- Massive interpolation, or
- 16,384-sample windows (>370ms latency - unacceptable)

### YIN Algorithm (Industry Standard)

YIN is the gold standard for monophonic pitch detection. Six processing steps:

#### Step 1: Autocorrelation Function (ACF)
Measures signal similarity at lag τ. Sensitive to amplitude changes.

#### Step 2: Difference Function
Uses squared difference instead of correlation:
```
d(τ) = Σ (x[j] - x[j + τ])^2
```
More robust against amplitude modulation.

#### Step 3: Cumulative Mean Normalized Difference (CMNDF)
**Critical YIN innovation.** Normalizes by dividing each value by average difference up to that point:
```
d'(τ) = d(τ) / [(1/τ) * Σ d(j)] for j=1 to τ
```
Creates distinct minima at true period, enabling absolute thresholding.

#### Step 4: Absolute Thresholding
Select first CMNDF valley below threshold (typically 0.1-0.15) to avoid sub-harmonic errors.

#### Step 5: Parabolic Interpolation
Fit parabola to lowest sample and neighbors for fractional lag precision - achieves hyper-accuracy without increasing sample rate.

#### Step 6: Best Local Estimate (Optional)
Refine via raw difference function. Often Step 5 alone provides cent-level precision.

### McLeod Pitch Method (MPM) Alternative

Uses normalized square difference function. Computationally efficient but:
- Can exhibit "pitch cutoff" below 80Hz in some implementations
- YIN marginally more robust for low-frequency, inharmonic bass signals

### Harmonic Product Spectrum (HPS) for Bass Verification

Use as secondary verification layer for bass:

```
HPS(f) = |X(f)| * |X(2f)| * |X(3f)| * ...
```

When original spectrum peaks at f₀, downsampled versions align and reinforce at fundamental frequency.

**Implementation**: When YIN detects <200Hz, run lightweight HPS check to confirm true fundamental vs octave error.

---

## iOS Implementation Architecture

### Audio Session Configuration (CRITICAL)

```swift
// React Native: Use react-native-audio-api or native module

let audioSession = AVAudioSession.sharedInstance()

// CRITICAL: Must use .playAndRecord category
try audioSession.setCategory(.playAndRecord, options: [.defaultToSpeaker])

// CRITICAL: .measurement mode disables hardware AGC and high-pass filters
// Default modes (.voiceChat, .default) aggressively cut frequencies below 100 Hz
try audioSession.setMode(.measurement)

try audioSession.setActive(true)
```

**Why .measurement mode is non-negotiable:**
- Default modes enable hardware-level Automatic Gain Control (AGC)
- High-pass filters designed for speech cut frequencies below 100 Hz
- This effectively silences bass guitar fundamentals
- .measurement provides raw broadband microphone signal

### AVAudioEngine Graph

```
[Input Node] → [Mixer Node] → [Tap] → [Circular Buffer] → [DSP Thread]
```

**Critical Threading Warning:** The tap block runs on high-priority real-time audio thread. NEVER perform:
- Memory allocation (creating new Arrays)
- Lock acquisition
- UI updates

Copy raw bytes to circular buffer and signal separate DSP thread.

### Interrupt Handling

```swift
NotificationCenter.default.addObserver(
    forName: AVAudioSession.interruptionNotification,
    object: nil,
    queue: nil
) { notification in
    guard let info = notification.userInfo,
          let typeValue = info[AVAudioSessionInterruptionTypeKey] as? UInt,
          let type = AVAudioSession.InterruptionType(rawValue: typeValue) else { return }

    switch type {
    case .began:
        // Stop engine, pause UI
        break
    case .ended:
        if let optionsValue = info[AVAudioSessionInterruptionOptionKey] as? UInt,
           AVAudioSession.InterruptionOptions(rawValue: optionsValue).contains(.shouldResume) {
            // Restart engine
        }
    @unknown default:
        break
    }
}
```

Failure to handle leaves tuner dead after phone calls.

---

## Multi-Rate Processing Strategy (Solving Bass Latency)

### The Physical Constraint

Low B string (30.9 Hz) has period ~32.4ms. YIN requires 2-3 full cycles:
- At 44.1 kHz: ~4277 samples minimum
- Standard 512-1024 sample buffers (11-23ms) cannot capture even one oscillation

### Dual-Path Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Audio Input                          │
└─────────────────────────────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           ▼                               ▼
┌─────────────────────┐         ┌─────────────────────┐
│     FAST PATH       │         │     SLOW PATH       │
│    Guitar/High      │         │     Bass/Low        │
├─────────────────────┤         ├─────────────────────┤
│ Buffer: 1024 samples│         │ Downsample 4x       │
│ Latency: ~23ms      │         │ 44.1kHz → 11.025kHz │
│ Target: >100 Hz     │         │ Buffer: 1024 @ 11kHz│
│ Standard YIN        │         │ = ~93ms audio       │
└─────────────────────┘         │ YIN on downsampled  │
           │                    └─────────────────────┘
           │                               │
           └───────────────┬───────────────┘
                           ▼
              ┌─────────────────────┐
              │  Intelligent Merge  │
              │  - Fast if stable   │
              │  - Slow for <100Hz  │
              │  - HPS verification │
              └─────────────────────┘
```

**Performance**: YIN on 1024 downsampled samples is **16x faster** than 4096 samples.

### Intelligent Path Switching

```typescript
function selectBestPitch(fastResult: PitchResult, slowResult: PitchResult): PitchResult {
  // If fast path stable with high confidence, use it
  if (fastResult.confidence > 0.85 && fastResult.frequency > 100) {
    return fastResult;
  }

  // If fast path unstable or boundary pitch (80-100Hz)
  if (fastResult.confidence < 0.7 || (fastResult.frequency >= 80 && fastResult.frequency <= 100)) {
    // Check slow path
    if (slowResult.confidence > 0.8 && slowResult.frequency < 100) {
      // Verify with HPS
      if (verifyWithHPS(slowResult.frequency)) {
        return slowResult;
      }
    }
  }

  return fastResult;
}
```

### Spectral Whitening for Bass Enhancement

Pre-processing step that significantly improves YIN robustness on low B string:

1. Compute magnitude spectrum via FFT
2. Calculate spectral envelope (smoothed magnitude)
3. Divide raw magnitude by envelope (flattening spectrum)
4. Convert back to time domain (IFFT)
5. Run YIN on whitened signal

This amplifies weak fundamental peaks relative to strong harmonics.

---

## DSP Optimization: Apple Accelerate Framework

### Why Native Swift Fails

Swift's safety checks and object overhead consume excessive CPU cycles in tight loops, causing:
- Battery drain
- Thermal throttling
- Audio glitches

### vDSP for SIMD Optimization

Apple's Accelerate Framework provides NEON SIMD co-processor access:

```swift
import Accelerate

// Accelerated difference function (O(n²) → O(n log n))
func computeDifferenceFunction(signal: [Float], maxLag: Int) -> [Float] {
    let n = signal.count
    var difference = [Float](repeating: 0, count: maxLag)

    // Term 1: Fixed energy (compute once)
    var energy: Float = 0
    vDSP_svesq(signal, 1, &energy, vDSP_Length(n))

    // Term 2: Autocorrelation via FFT
    let fftSetup = vDSP_create_fftsetup(vDSP_Length(log2(Float(n))), FFTRadix(kFFTRadix2))!

    // ... FFT-based autocorrelation computation
    // (multiply spectrum by complex conjugate, IFFT)

    vDSP_destroy_fftsetup(fftSetup)

    return difference
}
```

**Key vDSP Functions:**
- `vDSP_svesq`: Sum of squared elements
- `vDSP_fft_zrip`: In-place real FFT
- `vDSP_vdiv`: Vector division
- `vDSP_vsub`: Vector subtraction
- `vDSP_vadd`: Vector addition

### Memory Management for Real-Time

Use **TPCircularBuffer** (C implementation) or lock-free ring buffer:
- Audio callbacks write small chunks (256 samples) at irregular intervals
- DSP thread reads fixed-size overlapping windows (4096 samples)
- No garbage collection pauses

---

## Visualization Systems

### Strobe Display (Professional)

Mathematical foundation - phase rotation rate indicates tuning error:

```
φ(t) = 2π * f_strobe * t
Δφ = 2π * (f_measured - f_target)
```

- If Δφ = 0: Pattern stationary (in tune)
- If Δφ > 0: Clockwise rotation (sharp)
- If Δφ < 0: Counter-clockwise (flat)
- Rotation speed ∝ error magnitude

### Metal Shader Implementation

Standard UIKit/Core Animation introduces jitter. Use Metal for sub-pixel precision:

```metal
fragment float4 strobeFragment(
    VertexOut in [[stage_in]],
    constant float &phase [[buffer(0)]],
    constant int &sectors [[buffer(1)]]
) {
    float angle = atan2(in.position.y, in.position.x);
    float pattern = sin(float(sectors) * angle + phase);
    return float4(pattern, pattern, pattern, 1.0);
}
```

Sync to display refresh via CAMetalDisplayLink or MTKView delegate.

### Needle Mode with Kalman Filter

Raw YIN output exhibits jitter. 1D Kalman Filter provides optimal smoothing:

```typescript
class KalmanFilter {
  private x: number = 0;      // State estimate
  private P: number = 1;      // Error covariance
  private Q: number = 0.1;    // Process noise
  private R: number = 0.5;    // Measurement noise

  update(measurement: number): number {
    // Prediction
    const xPred = this.x;
    const PPred = this.P + this.Q;

    // Update
    const K = PPred / (PPred + this.R);  // Kalman gain
    this.x = xPred + K * (measurement - xPred);
    this.P = (1 - K) * PPred;

    return this.x;
  }

  // Dynamic tuning based on pitch change rate
  adjustNoise(isRapidChange: boolean) {
    if (isRapidChange) {
      this.Q = 0.5;  // Trust measurement more
    } else {
      this.Q = 0.05; // Trust prediction more
    }
  }
}
```

---

## React Native / Expo Implementation

### Recommended Libraries

| Need | Library | Notes |
|------|---------|-------|
| Audio Input | `react-native-audio-api` | Low-level audio access |
| Audio Input (Alt) | `expo-av` | Higher-level, may have latency |
| Native DSP | Native Module | Write YIN in Swift/Kotlin |
| Visualization | `react-native-skia` | GPU-accelerated drawing |
| Visualization (Alt) | `expo-gl` | WebGL for Metal-like shaders |

### Architecture Pattern

```
┌─────────────────────────────────────────────────────────┐
│                    React Native JS                       │
│  - UI Components (Tuner display, note selector)          │
│  - State management (current note, cents deviation)      │
│  - User settings (reference pitch, tuning presets)       │
└─────────────────────────────────────────────────────────┘
                           │
                    Native Bridge
                           │
┌─────────────────────────────────────────────────────────┐
│                  Native Module (Swift)                   │
│  - AVAudioEngine setup with .measurement mode            │
│  - Circular buffer management                            │
│  - YIN algorithm (Accelerate/vDSP optimized)             │
│  - Multi-rate processing (fast/slow paths)               │
│  - Pitch result callback to JS                           │
└─────────────────────────────────────────────────────────┘
```

### Expo Native Module Template

```swift
// ios/TunerModule.swift
import ExpoModulesCore
import AVFoundation
import Accelerate

public class TunerModule: Module {
    private var audioEngine: AVAudioEngine?
    private var isRunning = false

    public func definition() -> ModuleDefinition {
        Name("Tuner")

        Events("onPitchDetected")

        AsyncFunction("start") { (promise: Promise) in
            self.startAudioEngine(promise: promise)
        }

        AsyncFunction("stop") { (promise: Promise) in
            self.stopAudioEngine()
            promise.resolve(nil)
        }

        Function("setReferenceFrequency") { (freq: Double) in
            self.referenceA4 = freq
        }
    }

    private func startAudioEngine(promise: Promise) {
        let session = AVAudioSession.sharedInstance()

        do {
            // CRITICAL: .measurement mode for bass frequencies
            try session.setCategory(.playAndRecord, options: [.defaultToSpeaker])
            try session.setMode(.measurement)
            try session.setActive(true)

            audioEngine = AVAudioEngine()
            let inputNode = audioEngine!.inputNode
            let format = inputNode.outputFormat(forBus: 0)

            inputNode.installTap(onBus: 0, bufferSize: 1024, format: format) { buffer, time in
                // Copy to circular buffer (no allocation here!)
                self.processAudioBuffer(buffer)
            }

            try audioEngine!.start()
            isRunning = true
            promise.resolve(nil)
        } catch {
            promise.reject("AUDIO_ERROR", error.localizedDescription)
        }
    }

    private func processAudioBuffer(_ buffer: AVAudioPCMBuffer) {
        // Run YIN on DSP queue (not audio thread)
        dspQueue.async {
            let pitch = self.yinDetector.detectPitch(buffer)

            if let pitch = pitch {
                let note = self.frequencyToNote(pitch.frequency)

                DispatchQueue.main.async {
                    self.sendEvent("onPitchDetected", [
                        "frequency": pitch.frequency,
                        "confidence": pitch.confidence,
                        "note": note.name,
                        "octave": note.octave,
                        "cents": note.cents
                    ])
                }
            }
        }
    }
}
```

---

## Frequency Reference Tables

### Standard Tuning (A4 = 440 Hz)

#### Guitar (6-String)
| String | Note | Frequency (Hz) |
|--------|------|----------------|
| 6 (Low E) | E2 | 82.41 |
| 5 | A2 | 110.00 |
| 4 | D3 | 146.83 |
| 3 | G3 | 196.00 |
| 2 | B3 | 246.94 |
| 1 (High E) | E4 | 329.63 |

#### Bass (4-String)
| String | Note | Frequency (Hz) |
|--------|------|----------------|
| 4 (Low E) | E1 | 41.20 |
| 3 | A1 | 55.00 |
| 2 | D2 | 73.42 |
| 1 | G2 | 98.00 |

#### Bass (5-String)
| String | Note | Frequency (Hz) |
|--------|------|----------------|
| 5 (Low B) | B0 | 30.87 |
| 4 | E1 | 41.20 |
| 3 | A1 | 55.00 |
| 2 | D2 | 73.42 |
| 1 | G2 | 98.00 |

### Common Alternate Tunings

| Tuning | Strings (low to high) | Use Case |
|--------|----------------------|----------|
| Drop D | D-A-D-G-B-E | Heavy rock, metal |
| DADGAD | D-A-D-G-A-D | Celtic, fingerstyle |
| Open G | D-G-D-G-B-D | Slide guitar, blues |
| Open D | D-A-D-F#-A-D | Slide guitar |
| Half-Step Down | Eb-Ab-Db-Gb-Bb-Eb | Rock (easier bends) |

### Reference Pitch Variations

| Reference | A4 Frequency | Use Case |
|-----------|-------------|----------|
| Standard | 440 Hz | Modern standard |
| Baroque | 415 Hz | Historical performance |
| Scientific | 432 Hz | Alternative tuning |
| Orchestral | 442-443 Hz | Some European orchestras |

---

## App Store Compliance

### Info.plist Requirements

```xml
<key>NSMicrophoneUsageDescription</key>
<string>This app uses the microphone to analyze the frequency of your musical instrument for tuning purposes. No audio is recorded or stored.</string>
```

**Bad example** (likely rejection): "Need mic access"

### Permission Flow Best Practices

1. **DO NOT** request permission immediately on launch (dark pattern)
2. Show onboarding explaining necessity first
3. Trigger system prompt when user taps "Start Tuning"
4. Handle denial gracefully with Settings link:

```typescript
import { Linking, Platform } from 'react-native';

const openSettings = () => {
  if (Platform.OS === 'ios') {
    Linking.openURL('app-settings:');
  }
};
```

### Monetization Guidelines

User sentiment strongly opposes subscriptions for utility apps.

**Recommended Models:**
- Paid upfront ($2.99-$4.99)
- Freemium: Free needle tuner, one-time IAP ($1.99-$2.99) for:
  - Strobe mode
  - Alternate tunings library
  - Custom reference pitch

**Ad Placement Rules:**
- NEVER interrupt tuning workflow
- No interstitials during processing
- Banner ads only, placed away from visualization

---

## Implementation Comparison

| Component | Basic Implementation | Professional Implementation |
|-----------|---------------------|----------------------------|
| Pitch Algorithm | FFT Peak Picking | YIN + Parabolic Interpolation |
| Bass Strategy | Standard Analysis | Multi-Rate + HPS Verification |
| Audio Mode | Default | .measurement Mode |
| Visualization | Core Animation | Metal Shaders / react-native-skia |
| Math Engine | JavaScript | Native vDSP / Accelerate |
| Latency | High (Large Buffers) | Adaptive Overlapped Windows |
| Smoothing | Moving Average | Kalman Filter |

---

## Phase 2: Android & Web Considerations

### Android
- Use **Oboe** library for low-latency audio
- AudioRecord with VOICE_RECOGNITION preset (similar to iOS .measurement)
- Native DSP via JNI with ARM NEON intrinsics
- Kotlin coroutines for threading

### Web
- Web Audio API with AudioWorklet (not ScriptProcessorNode)
- WebAssembly for YIN implementation
- Canvas/WebGL for visualization
- Pitch.js or Meyda libraries as reference

---

## Quick Reference: Critical Settings

```
Audio Session Category: .playAndRecord
Audio Session Mode: .measurement (CRITICAL for bass)
Buffer Size: 1024 (fast path) / 4096 equivalent (slow path)
YIN Threshold: 0.1-0.15
Sample Rate: 44.1 kHz (standard) / 11.025 kHz (downsampled)
Min Detectable: 30 Hz (with multi-rate processing)
Target Accuracy: <1 cent
Target Latency: <50ms (guitar) / <150ms (bass)
```

---

## Checklist: Before Building

- [ ] Understand YIN algorithm and why FFT alone fails
- [ ] Plan multi-rate architecture for bass support
- [ ] Configure audio session with .measurement mode
- [ ] Choose visualization approach (needle vs strobe)
- [ ] Plan native module for DSP (don't do YIN in JS)
- [ ] Design permission flow (not on launch)
- [ ] Plan monetization strategy (avoid subscriptions)
- [ ] Test with actual bass guitar (critical)
- [ ] Verify near 50/60Hz mains hum rejection
- [ ] Implement proper interrupt handling

---

## Resources

- [YIN Paper](http://audition.ens.fr/adc/pdf/2002_JASA_YIN.pdf) - Original algorithm
- [Apple Accelerate Documentation](https://developer.apple.com/documentation/accelerate)
- [AVAudioSession Programming Guide](https://developer.apple.com/library/archive/documentation/Audio/Conceptual/AudioSessionProgrammingGuide/)
- [react-native-audio-api](https://github.com/software-mansion/react-native-audio-api)
- [react-native-skia](https://shopify.github.io/react-native-skia/)
