![image](https://github.com/ta-david-yu/2D-Platformer-Hunter/blob/master/platformer-preview.gif)  
# Unity 2D Platformer Engine
A modern and modular 2D platformer engine for Unity that delivers smooth player movement, responsive controls, and customizable gameplay mechanics. Built with a raycast-based collision system, the project is designed to be easy to understand, modify, and expand for platformer games of any scale.

<details open="open">
  <summary>Table of Contents</summary>
  <ol>
    <li>
        <a href="#description">Description</a>
    </li>
    <li>
		<a href="#installation">Installation</a>
    </li>
    <li>
        <a href="#design">Design</a>
    </li>
    <li>
        <a href="#features">Features</a>
    </li>
      <li>
        <a href="#misc-notes">Misc Notes</a>
    </li>
    <li>
        <a href="#credits">Credits</a>
    </li>
    <li>
        <a href="#license">License</a>
    </li>
  </ol>
</details>

---

# Contents

- Introduction
- Requirements
- Getting Started
- System Design
- Core Features
- Customization
- Future Improvements
- License

---

# Introduction

This project provides a complete character controller for developing 2D platformer games in Unity. It focuses on responsive movement, accurate collision detection, and a modular architecture that allows developers to add or replace gameplay features with minimal effort.

Whether you're creating a simple platformer or a larger adventure game, this controller serves as a flexible foundation for your project.

---

# Requirements

- Unity 2022 or later
- 2D Project Template
- Basic understanding of Unity components and prefabs

---

# Getting Started

1. Clone or download the project.
2. Open it in Unity.
3. Allow Unity to import all required assets.
4. Configure collision layers if necessary.
5. Open the sample scene.
6. Press **Play** to test the controller.

---

# System Design

The project is divided into multiple independent systems to improve readability and maintainability.

### Input Handler

Processes player or AI input and converts it into movement commands.

### Character Logic

Handles player actions including movement, jumping, climbing, wall interaction, and dashing.

### Physics Motor

Applies velocity, gravity, collision detection, and platform interactions using raycast technology for consistent movement.

### Event System

Gameplay systems such as animations, audio, particles, and UI can react to character events without modifying the movement code.

---

# Core Features

## Movement

- Smooth horizontal movement
- Adjustable walking speed
- Responsive acceleration and deceleration
- Stable movement across uneven terrain

## Jump Mechanics

- Standard jumping
- Variable jump height
- Air jump support
- Jump buffering
- Coyote time
- Wall jumping

## Wall Interaction

- Wall sliding
- Wall climbing
- Configurable wall behavior

## Climbing

- Ladder support
- Rope climbing
- Climb zones
- Automatic alignment while climbing

## Dash

- High-speed dash movement
- Adjustable distance and duration
- Modular dash behavior

## Platform Support

- Moving platforms
- One-way platforms
- Platform carrying system
- Waypoint-based movement

## Collision

- Raycast collision detection
- Reliable obstacle detection
- Smooth slope handling
- Stable edge detection

---

# Customization

Most gameplay values can be modified directly from the Unity Inspector, including:

- Movement speed
- Jump force
- Gravity
- Dash settings
- Climbing speed
- Wall slide speed
- Collision distances

The modular architecture also allows developers to create additional abilities without changing the existing controller.

---

# Future Improvements

Potential additions include:

- Swimming mechanics
- Grappling hook
- Crouching and crawling
- Checkpoint system
- Combat support
- Save and load functionality
- Mobile touch controls
- Multiplayer compatibility

---

# License

This project is intended for educational purposes, personal learning, and game development. You are free to customize, improve, and integrate the controller into your own Unity projects while following the applicable licensing terms.
