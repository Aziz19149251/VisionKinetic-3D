# VisionKinetic: 3D Gesture-Controlled Particle System

An interactive, real-time 3D visualization built with **Three.js** and **MediaPipe**. This project leverages Computer Vision to allow users to manipulate a particle field using hand gestures captured via a standard webcam.

## 🚀 Key Features
* **Real-time 3D Rendering:** High-performance particle system using Three.js.
* **AI-Powered Interaction:** Hand gesture recognition using MediaPipe Hands.
* **Zero-Install Architecture:** Built as a standalone HTML/JS application using CDNs.

## 🧠 The AI Logic
This project utilizes a **Pre-trained Landmark Detection Model** to process video frames:

1. **Hand Landmarks:** The model identifies 21 specific 3D coordinates (landmarks) on the hand.
2. **Gesture Mapping:** I mapped the $(x, y, z)$ coordinates of the index finger and thumb to the particle group's position.
3. **Dynamic Response:** As the distance between landmarks changes (e.g., pinching), the particle system adjusts its density or velocity, creating a "tangible" feel to the digital particles.

## 🛠️ Tech Stack
* **Three.js:** For the 3D engine and particle physics.
* **MediaPipe / TensorFlow.js:** For hand tracking and landmark extraction.
* **Vanilla JavaScript:** For logic and DOM manipulation.
