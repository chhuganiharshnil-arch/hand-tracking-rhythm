# FINGERHERO — Pixel Rhythm Game

> A browser-based rhythmic pixel game played with index finger tracking via webcam.

## Hand Tracking Gesture Triggers

The game uses MediaPipe Hands to track the user's hand landmarks in real-time through the webcam.

- **Index Fingertip Tracking:** The system isolates the index fingertip by capturing Landmark 8 (`lms[8]`).
- **Coordinate Normalization:** The tip coordinates (`x` and `y`) are normalized to a 0-1 scale. Since the webcam video is mirrored for a more intuitive user experience, the x-coordinate is inverted (`fingerX = 1 - tip.x`).
- **Hit Detection:** In the game loop, the normalized fingertip coordinates are translated into game canvas dimensions (`px` and `py`). The game then calculates the distance between the fingertip and each active target's center. A target is considered "hit" if this distance is within the target's radius plus a margin (`dist < this.r + 10`).

## Timing Synchronization

FINGERHERO synchronizes target spawning and hit validation using high-resolution timing via `performance.now()`.

- **Target Lifespan:** Each target is assigned a `born` timestamp and a fixed `life` duration (dependent on difficulty: 2800ms for easy, 2200ms for normal, 1600ms for hard).
- **Progress Calculation:** A target's progression is determined by a normalized value between 0 and 1: `(performance.now() - this.born) / this.life`. This `progress` value continuously updates the visual timer arc draining around the target.
- **Timing Assessment (Hit Quality):** When a target is hit, the exact moment (`performance.now()`) is evaluated. The remaining time (`1 - progress`) dictates the accuracy of the hit:
  - **PERFECT:** The target is hit with more than 45% of its lifespan remaining (`timingRatio > 0.45`). Yields 100 points multiplied by the current combo.
  - **GOOD:** The target is hit with 45% or less of its lifespan remaining. Yields 50 points multiplied by the current combo.
- **Miss Handling:** If the `progress` reaches or exceeds `1` (100% of its lifespan) without being hit, the target expires, counting as a "MISS", which drops a life and resets the combo.
- **Visual & Audio Sync:** The `progress` and exact timing also drive expanding ring animations, pulse effects (`Math.sin(performance.now() * 0.006)`), and procedural audio tones generation via the Web Audio API to ensure visual and auditory feedback aligns perfectly with interaction timing.
