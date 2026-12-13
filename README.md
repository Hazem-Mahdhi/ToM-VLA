# ToM-VLA: Theory-of-Mind Vision-Language-Action for Ambiguity-Aware Human-Robot Interaction

> **Note:** : This repository is actively under development. 

---

## Overview

In real-world Human-Robot Interaction, human instructions are inherently underspecified (e.g., *"Hand me that"*, *"Pass me the cup"* when multiple cups are on a table). Standard Vision-Language-Action (VLA) models tend to be overly impulsive—executing high-risk grasps on the wrong object rather than recognizing referential ambiguity.

**ToM-VLA** bridges cognitive psychology (**Theory of Mind**) and embodied robotics. By combining lightweight non-verbal perception (3D gaze estimation, active speaker detection, and spatial entropy filtering) with a fine-tuned Vision-Language Model (**Qwen2.5-VL-3B**), the system infers human intent from visual attention cues and dynamically decides whether to **execute** an action or **ask for clarification** before moving.

---

## System Architecture

```text
[RGB Camera + Audio] 
       │
       ├──► Non-Verbal Perception (CPU Real-Time)
       │     ├─ YOLOv8s (Graspable Object Whitelist)
       │     ├─ MediaPipe Face Mesh / Pose (3D Gaze Cone & Active Speaker MAR)
       │     └─ Spatial Entropy & Consensus Gate
       │
       ▼
[Visual Prompting: Set-of-Mark + ±15° Attention Cone]
       │
       ▼
[Cognitive Module: Fine-Tuned Qwen2.5-VL-3B (QLoRA)]
       │
       ├──► Clear Intent (High Confidence) ──► [MuJoCo IK Controller] ──► Grasp & Handover
       └──► Referential Ambiguity         ──► [Safety Hold]          ──► Clarification Query