# 🎹 Project CyberBeat

A high-performance, browser-based 4-key rhythm game featuring a deep cyberpunk aesthetic and a custom Web Audio API synthesis engine.

---

## 🕹️ Core Gameplay
* **4-Track System**: Optimized falling-note mechanics mapped to `D`, `F`, `J`, `K` keys.
* **Note Varieties**: Supports both standard single-tap notes and sustained hold notes.
* **Judgment System**: Three-tier precision detection:
    * ✨ **Perfect (Gold)**: Frame-perfect timing.
    * ✳️ **Great (Green)**: Slight deviation.
    * ❌ **Miss (Red)**: Accuracy failure.
* **Combo Engine**: Dynamic scaling counter located in the center of the viewport.

## 🎵 Audio System
Built entirely on the **Web Audio API** (no external MP3s required):
* **Synthesized Tracks**: Real-time generated electronic music.
* **Layered Patterns**: Includes Kick, Snare, Hi-Hat, Bass lines, and Melodic sequences.
* **SFX**: Discrete hit-sounds mapped to each judgment type for tactile feedback.

## 🏮 Visual Design
A cohesive **Cyberpunk aesthetic** rendered via HTML5 Canvas:
* **Neon Palette**: Tracks color-coded in Green, Cyan, Pink, and Blue.
* **Dynamic Lighting**: 
    * Breathing glow effects on the judgment line.
    * Vertical laser beam animations triggered by key presses.
    * Particle burst effects upon successful note hits.
* **Retro Finish**: Animated perspective background grid and a CRT-style scanline overlay.

## 📊 HUD & UI
* **Score Display**: Top-left positioning with classic 8-digit formatting.
* **Health Bar**: Top-right status indicator with dynamic color-coding.
* **Progress Bar**: Song completion tracker at the bottom of the screen.
* **Three-State Workflow**:
    1.  **Start Screen**: Animated glitch logo and "INSERT COIN" retro prompt.
    2.  **Game Screen**: High-performance 60FPS canvas gameplay.
    3.  **Result Screen**: Detailed performance breakdown including Rating (S/A/B/C), stats grid, and a **Radar Chart** of accuracy.

## 📱 Mobile & Technical
* **Adaptive Viewport**: Automatically detects mobile devices and renders four transparent, color-coded touch zones.
* **Performance**: Locked 60FPS using `requestAnimationFrame`.
* **Accessibility**: Respects `prefers-reduced-motion` CSS media queries to adjust animations.
