---
name: metronome
description: Build professional, sample-accurate metronomes for musicians. Use this skill when creating metronome features for music apps, especially those targeting guitarists/bassists. Covers timing architecture, psychoacoustics, and UI patterns.
license: MIT
---

This skill provides comprehensive guidance for building professional-grade metronomes that meet the exacting standards of practicing musicians. The core principle: **timing is not merely a feature; it is the product.**

## Critical Understanding

**Timing drift exceeding 20 milliseconds compromises usability.** Standard timer APIs (setTimeout, setInterval, NSTimer) are fundamentally unsuitable for metronome development due to jitter of 50-100ms under load.

This skill addresses three critical domains:
1. **Programmatic Architecture** - Sample-accurate timing via Web Audio API / AVAudioEngine
2. **Psychoacoustic Engineering** - Frequency masking and sound design for instruments
3. **Musician-Centric UX** - Hands-free operation and pedagogical features

---

## Part 1: Timing Architecture

### 1.1 Why Standard Timers Fail

| Method | Typical Jitter | Suitability | Notes |
|--------|---------------|-------------|-------|
| setTimeout/setInterval | 50-100ms | **Unusable** | Affected by JS event loop, UI blocking |
| requestAnimationFrame | ~16ms | Poor | Locked to display refresh, stops in background |
| Web Audio API (scheduled) | **0ms** | **Ideal** | Sample-accurate, requires lookahead pattern |

**Key insight:** The audio subsystem operates on a separate high-priority thread with its own clock (sample time). By scheduling audio events using this clock instead of the main thread's clock, we achieve sample-accurate precision.

### 1.2 The Lookahead Scheduling Pattern

**Architecture Components:**

1. **Audio Context Clock**: Use `audioContext.currentTime` (seconds since context creation)
2. **Lookahead Window**: Schedule beats 100-200ms into the future
3. **Scheduler Timer**: A setInterval/setTimeout that runs frequently (every 25-50ms) to check if new beats need scheduling
4. **Beat Queue**: Audio hardware maintains queue of scheduled-but-not-yet-played beats

**Why this works:** Even if the main thread hangs for 100ms, the audio hardware continues playing pre-scheduled beats without interruption.

### 1.3 Core Math

**Beat Duration in Seconds:**
```
secondsPerBeat = 60 / BPM
```

**Beat Duration in Samples (for native implementations):**
```
samplesPerBeat = (sampleRate × 60) / BPM
```

**Example:** 120 BPM at 44.1kHz = (44100 × 60) / 120 = **22,050 samples per beat**

---

## Part 2: Implementation Patterns

### 2.1 Web Audio API (React/React Native Web)

```typescript
// Core metronome engine using Web Audio API
class MetronomeEngine {
  private audioContext: AudioContext | null = null;
  private nextBeatTime: number = 0;
  private schedulerTimer: number | null = null;
  private isPlaying: boolean = false;

  // Timing constants
  private readonly LOOKAHEAD_MS = 100;    // How far ahead to schedule (ms)
  private readonly SCHEDULER_INTERVAL = 25; // How often to check (ms)

  private bpm: number = 120;
  private clickBuffer: AudioBuffer | null = null;

  async init() {
    this.audioContext = new AudioContext();
    this.clickBuffer = await this.loadClickSound();
  }

  private async loadClickSound(): Promise<AudioBuffer> {
    // Load and decode audio file, or synthesize programmatically
    // CRITICAL: Match sample rate to hardware to avoid conversion latency
    const response = await fetch('/sounds/click.wav');
    const arrayBuffer = await response.arrayBuffer();
    return this.audioContext!.decodeAudioData(arrayBuffer);
  }

  start() {
    if (!this.audioContext) return;

    // Resume context if suspended (browser autoplay policy)
    if (this.audioContext.state === 'suspended') {
      this.audioContext.resume();
    }

    this.isPlaying = true;
    this.nextBeatTime = this.audioContext.currentTime + 0.05; // Small initial delay
    this.scheduler();
  }

  stop() {
    this.isPlaying = false;
    if (this.schedulerTimer) {
      clearTimeout(this.schedulerTimer);
      this.schedulerTimer = null;
    }
  }

  private scheduler = () => {
    if (!this.isPlaying || !this.audioContext) return;

    const lookaheadEnd = this.audioContext.currentTime + (this.LOOKAHEAD_MS / 1000);

    // Schedule all beats within the lookahead window
    while (this.nextBeatTime < lookaheadEnd) {
      this.scheduleClick(this.nextBeatTime);
      this.nextBeatTime += 60 / this.bpm; // Advance to next beat
    }

    // Schedule next check
    this.schedulerTimer = window.setTimeout(this.scheduler, this.SCHEDULER_INTERVAL);
  };

  private scheduleClick(time: number) {
    if (!this.audioContext || !this.clickBuffer) return;

    const source = this.audioContext.createBufferSource();
    source.buffer = this.clickBuffer;
    source.connect(this.audioContext.destination);
    source.start(time); // Schedule at precise future time

    // Schedule visual feedback (accounting for scheduling latency)
    const delayMs = Math.max(0, (time - this.audioContext.currentTime) * 1000);
    setTimeout(() => this.onBeat(), delayMs);
  }

  private onBeat() {
    // Trigger visual feedback, haptics, etc.
    // This runs approximately when the audio plays
  }

  setTempo(bpm: number) {
    this.bpm = Math.max(20, Math.min(300, bpm));
    // No need to recalculate anything - next scheduler loop uses new BPM
  }
}
```

### 2.2 React Native with expo-av or react-native-audio-api

For React Native, use `expo-av` for basic playback or `react-native-audio-api` for low-level control:

```typescript
// Using expo-av (simpler but less precise)
import { Audio } from 'expo-av';

// For sample-accurate timing, use react-native-audio-api
// which provides Web Audio API-compatible interface
import { AudioContext } from 'react-native-audio-api';
```

**Critical for native:** The same lookahead pattern applies. Never rely on JS timers for beat timing - use the audio engine's scheduling.

### 2.3 Visual Feedback Synchronization

**Problem:** Audio is scheduled ahead (e.g., 100ms in future). UI updates triggered at scheduling time will precede audio playback.

**Solution:**
```typescript
private scheduleClick(time: number) {
  // Schedule audio
  source.start(time);

  // Calculate delay until playback
  const delayMs = Math.max(0, (time - this.audioContext.currentTime) * 1000);

  // Schedule visual update to coincide with audio
  setTimeout(() => {
    this.triggerVisualFeedback();
    this.triggerHaptics();
  }, delayMs);
}
```

Visual tolerance (30-60ms) is more forgiving than auditory tolerance (20ms).

---

## Part 3: Sound Design for Musicians

### 3.1 The Frequency Masking Problem

Musicians' instruments occupy specific frequency ranges that can mask metronome clicks:

| Instrument | Interference Range | Solution |
|------------|-------------------|----------|
| Acoustic Guitar | 200Hz - 1kHz | High-mid percussion (woodblock, 2.5kHz) |
| Electric Guitar (distorted) | 100Hz - 5kHz (broadband) | High-frequency chip/synth (>5kHz) or sharp cowbell |
| Bass Guitar | 40Hz - 200Hz | High-pass filtered click (remove <500Hz) |

### 3.2 Click Sound Requirements

**Essential characteristics:**
- **Sharp transient**: 0-5ms rise time (instant attack)
- **Complex harmonics**: Woodblock > pure sine wave (harmonics remain audible if fundamental is masked)
- **High-frequency content**: Above 5kHz survives distorted guitar frequencies

**Avoid:**
- Soft sine waves (ambiguous beat moment)
- Low-pitched thuds (mask with bass frequencies)
- Frequencies matching common keys (440Hz blends into A major)

### 3.3 Recommended Click Types

```typescript
type ClickSound =
  | 'woodblock'      // Classic, cuts through most mixes
  | 'cowbell'        // Sharp attack, distinctive
  | 'rimshot'        // Drum-like, familiar to musicians
  | 'hihat'          // High-frequency, blends well
  | 'synth-chip'     // 8-bit style, very high frequency
  | 'clave'          // Latin percussion, clear transient
```

### 3.4 User-Adjustable Sound Options

Allow users to:
- **Pitch shift**: Avoid click blending with song key
- **High-pass filter**: Essential for bassists (remove <400-500Hz)
- **Volume per beat**: Accent patterns (strong/weak/mute)

---

## Part 4: UI/UX for Musicians

### 4.1 Physical Ergonomics

**Both hands are on the instrument.** Design for:
- Large touch targets (minimum 44pt, prefer 80pt+ for start/stop)
- Macro gestures (full-screen swipes for tempo adjustment)
- Pinky/knuckle operability
- Bluetooth foot pedal support (AirTurn, iRig)

### 4.2 Essential Controls

**Tempo Control:**
```typescript
// Large rotary dial - mimics physical gear knobs
<RotaryKnob
  value={bpm}
  min={20}
  max={300}
  onChange={setBpm}
  size={200} // Large for gross motor control
/>

// Tap tempo - large tappable area
<TapTempoButton
  onTap={handleTap}
  minWidth={120}
  minHeight={80}
/>
```

**Tap Tempo Algorithm:**
```typescript
const tapTimes: number[] = [];
const TAP_TIMEOUT = 2000; // Reset if no tap for 2 seconds
const MIN_TAPS = 2;
const MAX_TAPS = 8;

function handleTap() {
  const now = Date.now();

  // Reset if too long since last tap
  if (tapTimes.length > 0 && now - tapTimes[tapTimes.length - 1] > TAP_TIMEOUT) {
    tapTimes.length = 0;
  }

  tapTimes.push(now);

  // Keep only recent taps
  if (tapTimes.length > MAX_TAPS) {
    tapTimes.shift();
  }

  // Calculate BPM from average interval
  if (tapTimes.length >= MIN_TAPS) {
    const intervals = [];
    for (let i = 1; i < tapTimes.length; i++) {
      intervals.push(tapTimes[i] - tapTimes[i - 1]);
    }
    const avgInterval = intervals.reduce((a, b) => a + b, 0) / intervals.length;
    const bpm = Math.round(60000 / avgInterval);
    setBpm(Math.max(20, Math.min(300, bpm)));
  }
}
```

### 4.3 Visual Feedback

**Pendulum animation** is preferred over flash:
- Provides **predictive** visual information
- Brain anticipates beat arrival (unlike reactive flash)
- Matches physical metronome mental model

```typescript
// Pendulum animation with CSS
const pendulumStyle = {
  transform: `rotate(${angle}deg)`,
  transition: `transform ${60 / bpm}s linear`,
  transformOrigin: 'top center',
};
```

**High Contrast Dark Mode:**
- Pure black background (#000000 for OLED)
- Neon accent colors (green, orange, cyan)
- Visible under stage lighting without face glow

### 4.4 Accessibility

**Haptic Feedback (Critical):**
```typescript
import * as Haptics from 'expo-haptics';

function onBeat(isDownbeat: boolean) {
  Haptics.impactAsync(
    isDownbeat
      ? Haptics.ImpactFeedbackStyle.Heavy
      : Haptics.ImpactFeedbackStyle.Light
  );
}
```

- Essential for hearing-impaired musicians
- Critical in loud environments (can't hear click over drums/amps)
- Provides tactile confirmation of beat

---

## Part 5: Advanced Features

### 5.1 Speed Trainer (Tempo Ramping)

Progressive overload for speed development:

```typescript
interface SpeedTrainerConfig {
  startBpm: number;      // e.g., 80
  endBpm: number;        // e.g., 120
  incrementBpm: number;  // e.g., 5
  barsPerStep: number;   // e.g., 4
  beatsPerBar: number;   // e.g., 4
}

function useSpeedTrainer(config: SpeedTrainerConfig) {
  const [currentBpm, setCurrentBpm] = useState(config.startBpm);
  const [currentBar, setCurrentBar] = useState(0);
  const [currentBeat, setCurrentBeat] = useState(0);

  const onBeat = useCallback(() => {
    const newBeat = (currentBeat + 1) % config.beatsPerBar;
    setCurrentBeat(newBeat);

    if (newBeat === 0) {
      const newBar = currentBar + 1;
      setCurrentBar(newBar);

      // Check if time to increment tempo
      if (newBar % config.barsPerStep === 0 && currentBpm < config.endBpm) {
        setCurrentBpm(prev => Math.min(prev + config.incrementBpm, config.endBpm));
      }
    }
  }, [currentBeat, currentBar, currentBpm, config]);

  return { currentBpm, currentBar, currentBeat, onBeat };
}
```

### 5.2 Gap Click (Internal Clock Training)

Mutes periodically to test musician's internal timing:

```typescript
interface GapClickConfig {
  playBars: number;  // e.g., 3 bars of clicks
  muteBars: number;  // e.g., 1 bar of silence
}

function useGapClick(config: GapClickConfig) {
  const [currentBar, setCurrentBar] = useState(0);
  const totalCycle = config.playBars + config.muteBars;

  const shouldPlay = currentBar % totalCycle < config.playBars;

  // CRITICAL: Continue tracking time even when muted
  // Do not schedule audio, but DO increment beat counter
  // This maintains the grid for when clicks return
}
```

### 5.3 Time Signatures and Subdivisions

Support for odd meters (7/8, 5/4, 9/8) and accent patterns:

```typescript
interface TimeSignature {
  beats: number;           // Numerator (e.g., 7)
  subdivision: number;     // Denominator (e.g., 8)
  grouping?: number[];     // e.g., [2, 2, 3] for 7/8
  accents?: ('strong' | 'medium' | 'weak' | 'mute')[];
}

// Example: 7/8 grouped as 2+2+3
const sevenEight: TimeSignature = {
  beats: 7,
  subdivision: 8,
  grouping: [2, 2, 3],
  accents: ['strong', 'weak', 'medium', 'weak', 'medium', 'weak', 'weak'],
};
```

---

## Part 6: System Integration

### 6.1 Background Audio

**Required for metronome to continue when screen locks:**

```typescript
// React Native (expo-av)
import { Audio } from 'expo-av';

await Audio.setAudioModeAsync({
  playsInSilentModeOnIOS: true,
  staysActiveInBackground: true,
  shouldDuckAndroid: false,
});
```

**iOS Info.plist:**
```xml
<key>UIBackgroundModes</key>
<array>
  <string>audio</string>
</array>
```

### 6.2 Mixing with Other Audio

**Critical:** Allow backing tracks (Spotify, YouTube) to play simultaneously:

```typescript
// iOS: Use mixWithOthers option
await Audio.setAudioModeAsync({
  playsInSilentModeOnIOS: true,
  allowsRecordingIOS: false,
  interruptionModeIOS: Audio.INTERRUPTION_MODE_IOS_MIX_WITH_OTHERS,
  interruptionModeAndroid: Audio.INTERRUPTION_MODE_ANDROID_DUCK_OTHERS,
});
```

Without this, starting the metronome silences the user's backing track.

### 6.3 Interruption Handling

Handle phone calls, Siri activation gracefully:

```typescript
// Listen for audio session interruptions
// On interruption: pause and save state
// Do NOT auto-resume (respect user context)
```

### 6.4 Screen Dimming Prevention

```typescript
import { activateKeepAwakeAsync, deactivateKeepAwake } from 'expo-keep-awake';

// When playback starts
await activateKeepAwakeAsync();

// When playback stops - ALWAYS re-enable dimming
deactivateKeepAwake();
```

**Always re-enable dimming on stop** - battery drain is a common source of negative reviews.

---

## Part 7: Testing Checklist

Before considering a metronome feature complete:

- [ ] **Timing accuracy**: Record output and verify <5ms drift over 5 minutes
- [ ] **Background playback**: Metronome continues when app backgrounded
- [ ] **Screen lock**: Continues playing when screen locks
- [ ] **Tempo change smoothness**: No glitches when changing tempo during playback
- [ ] **Mixing**: Doesn't silence other audio apps
- [ ] **Interruption recovery**: Handles phone calls gracefully
- [ ] **Haptic feedback**: Works on supported devices
- [ ] **Large touch targets**: Start/stop button easily tappable with instrument in hand
- [ ] **Visual sync**: Flash/pendulum syncs with audio (not early)
- [ ] **Memory stability**: No leaks during extended playback (30+ minutes)

---

## Quick Reference Card

### Timing Constants
```typescript
const LOOKAHEAD_MS = 100;      // Schedule beats this far ahead
const SCHEDULER_INTERVAL = 25; // Check for new beats every 25ms
const TIMING_TOLERANCE = 20;   // Max acceptable jitter (ms)
```

### BPM Ranges
```typescript
const BPM_MIN = 20;   // Largo
const BPM_MAX = 300;  // Prestissimo
const BPM_DEFAULT = 120;
```

### Touch Targets
```typescript
const MIN_TOUCH_TARGET = 44;    // Apple HIG minimum
const PREFERRED_START_STOP = 80; // For instrument-in-hand use
```

### Click Sound Frequencies
```typescript
// Avoid these ranges based on instrument:
const GUITAR_RANGE = { min: 200, max: 1000 };      // Hz
const DISTORTED_RANGE = { min: 100, max: 5000 };   // Hz
const BASS_RANGE = { min: 40, max: 200 };          // Hz

// Safe click frequencies: >5kHz for distorted guitar contexts
```

---

## Related Resources

- Web Audio API: https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API
- expo-av: https://docs.expo.dev/versions/latest/sdk/audio/
- react-native-audio-api: https://github.com/software-mansion/react-native-audio-api
- Apple Human Interface Guidelines (Touch Targets): https://developer.apple.com/design/human-interface-guidelines/
