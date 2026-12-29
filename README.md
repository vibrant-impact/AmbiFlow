# AmbiFlow

<p align="center">
  <img src="Documentation/Media/harmonic-soundstage.gif" alt="AmbiFlow Harmonic Soundstage visualizer" width="320">
</p>

<p align="center">
  <strong>Generative ambient soundscapes for focus, relaxation, and exploration.</strong>
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

---

## About AmbiFlow

AmbiFlow is a SwiftUI audio application that creates evolving ambient soundscapes in real time.

It combines looping environmental sounds, generative Markov-based melodies, musical scales, sampled instruments, and animated visualizations to create an immersive listening experience.

The goal of AmbiFlow is to allow users to shape an ambient environment without needing to compose every note manually.

---

## Features

### Generative music

- Markov-chain random walk melody generation.
- Multiple musical scales and moods.
- Adjustable generative note pace.
- Sampled instrument playback using `AVAudioUnitSampler`.
- Generative voice enable/disable control.

### Ambient sound layers

- Ocean waves.
- Rainfall.
- Deep drone.
- Djembe rhythm.
- Shaker texture.
- Individual volume controls for each atmosphere layer.
- Master volume and effect controls.

### Main melody

- Selectable looping base melodies.
- Main melody volume control.
- Melody playback speed control.
- Enable/disable control.

### Visualizations

- Harmonic Soundstage particle visualization.
- Note particles mapped to frequency.
- Continuous waveform reacting to the final mixed audio signal.
- Visual distinction between generative notes and the complete audio mix.
- Animated ambient waveform movement.

### Presets and scenes

- Curated factory presets.
- User-created saved scenes.
- Community soundscapes.
- Preset loading and scene management.
- Current soundscape name displayed in the app header.

### User experience

- Dark, atmospheric visual design.
- First-launch welcome experience.
- Separate playlists screen.
- Melody, atmosphere, and generative control tabs.
- Responsive visual feedback while audio is playing.

---

## Screenshots

<table>
  <tr>
    <td align="center">
       <img src="Documentation/Screenshots/welcome_view.png" alt="Welcome Screen" width="320"><br>
      <sub><b>Welcome Screen</b></sub>
    </td>
    <td align="center">
      <img src="Documentation/Screenshots/melody_view.png" alt="Main Melody Controls" width="320"><br>
      <sub><b>Main Melody</b></sub>
    </td>
    <td align="center">
      <img src="Documentation/Screenshots/playlist_view.png" alt="Saved Playlists" width="320"><br>
      <sub><b>Saved Playlists</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="Documentation/Screenshots/mixer_view.png" alt="Atmosphere Mixer" width="320"><br>
      <sub><b>Atmosphere Mixer</b></sub>
    </td>
    <td align="center">
      <img src="Documentation/Screenshots/generative_view.png" alt="Generative Voice controls" width="320"><br>
      <sub><b>Generative Voice</b></sub>
    </td>
  </tr>
</table>

---

## Installation

1. Clone the repository and open `AmbiFlow.xcodeproj` in Xcode.
2. **Firebase setup (required for `FirebaseApp.configure()`):** Firebase configuration files are intentionally excluded from version control (`.gitignore`) for security.
   - Create a project in the Firebase Console and register an iOS app matching your `AmbiFlow` bundle identifier.
   - Download `GoogleService-Info.plist` and place it inside the `AmbiFlow/` target folder (not just the repository root).
   - In Xcode, confirm **Target Membership** for `AmbiFlow` is checked and the file is included in **Build Phases → Copy Bundle Resources**.
3. Clean the build folder (`Shift + Cmd + K`) and run on an iOS Simulator (`Cmd + R`).

> **Local/offline testing without Firebase:** If you only want to test local audio or UI flows without a Firebase project, guard or temporarily bypass `FirebaseApp.configure()` in your startup code.

---

## Architecture

- **UI Layer:** SwiftUI views for the welcome flow, playlists, mixer, melody controls, and generative voice controls.
- **Audio Engine:** `AVAudioUnitSampler` and layered ambient playback for real-time mixing.
- **Backend / Sync:** Firebase SDK integration (configured locally via an untracked `GoogleService-Info.plist`).

---

## Roadmap

- Expand community soundscape sharing and preset syncing.
- Add optional offline/no-Firebase startup guard for easier contributor setup.
- Continue refining Harmonic Soundstage visuals and performance.
