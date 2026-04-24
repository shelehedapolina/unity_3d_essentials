# Project Overview

This project covers the deliverables for both the **3D Essentials** and **Audio Essentials** tutorials. To streamline your review, I've placed everything related to the assignment inside a dedicated folder: `Assets/TaskScene`.

## Implemented Features

### Player Controller (Camera Movement)
I wrote a script that enables first-person navigation through the scene. Movement is handled via the **WASD** keys, while the **mouse** controls the camera's view direction. This makes it convenient to evaluate the spatial audio from various positions and angles.

### Ball Bounce SFX (Collision Trigger)
I built the `TriggerSoundOnBallFall` script, which listens for the moment the ball makes contact with the ground and plays the `SFX_Ball_Bounce` clip via `AudioSource.PlayOneShot`. A **Volume** slider is also exposed in the Inspector so the audio level can be tweaked easily.

### Environmental Audio & Atmosphere
Ambient audio has been layered into the scene to enhance the atmosphere:
- **Thunder SFX** — taken from the *Free Sound Effects Pack*.
- **Ambient Wind** — taken from the *Nature Essentials* pack.

Both clips are configured with **3D spatial settings**, so they behave naturally as the player moves around the environment.

## Project Setup
The `.gitignore` template provided in the classroom materials is included as instructed.

## How to Review
Open the project in Unity and head to `Assets/TaskScene`. Load the `TaskScene` (or `FinalTaskScene`) file to view the finished setup, complete with lighting, scripts, and properly wired audio components.
