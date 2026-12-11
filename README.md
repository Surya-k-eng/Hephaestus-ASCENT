# Hephaestus-ASCENT
### Autonomous Battery Swap and Charging Base Station for Drones
*Part of the Icarus drone system · repo: Hephaestus-ASCENT*
***
🏅 **National Finalist (Top 20 of 500+ teams), ISRO Robotics Challenge – URSC (IROC-U) 2026**

<p align="center">
  <img src="images/demo.gif" alt="ASCENT autonomous battery swap, looping" width="700">
</p>

▶️ **[Watch the full demo, shown to the ISRO jury](https://www.youtube.com/watch?v=bjAyfPhSSEc)**

> 🔒 **Detailed design, mechanism and algorithms are currently under IP disclosure** and will be published after filing.

## The problem
<img align="left" src="images/fig03-cad-drone-on-platform.jpg" alt="CAD model of ASCENT with a drone on the landing platform" width="260">

Small multirotor drones fly for minutes on one battery, and every battery change needs a person at the drone. That blocks unattended missions in remote or hazardous places.

<br clear="all">

## What ASCENT does
<img align="right" src="images/fig13-assembled-with-drone.jpg" alt="The built ASCENT station with a drone on the landing platform" width="260">

A ground station that handles the entire turnaround with **no human involved**:

1. **Detects** a landed drone
2. **Aligns** it mechanically, so it rests in the same position every time
3. **Swaps** the depleted battery for a charged one
4. **Charges** the removed battery immediately, ready for the next cycle
5. **Resets** and waits for the next landing

The result is a drone that can fly repeated missions unattended.

<br clear="all">

## Status
 The complete station is **built, tested with a real drone, and recorded on video**.

## Highlights
<img align="right" src="images/fig11-charger-and-smps.jpg" alt="Battery charger and power supply that charge the removed battery" width="260">

- **Low-cost and repeatable:** simple stepper-driven mechanics and embedded control, with no robotic arm
- **Works with an ordinary small drone:** the station does the alignment, so the drone doesn't need to land precisely
- **Fully autonomous cycle:** runs as a non-blocking state machine on an embedded controller
- **Portable:** the whole station is a single carry-able unit

<br clear="all">

## Tech stack
<img align="left" src="images/fig01-top-view-annotated.jpg" alt="Annotated top view" width="260">

Embedded control (Arduino MEGA + CNC shield) · stepper motors and drivers · linear actuation · contact charging · limit-switch homing · ultrasonic sensing · 3D-printed parts (PLA+/PETG) · aluminium extrusion frame

<br clear="all">

## Part of a bigger system
<img align="right" src="images/fig07-front-view-landing-station.jpg" alt="Front view of the landing station" width="260">

- **Icarus:** the drone
- **Daedalus:** the lightweight image matcher for drone frames
- **ASCENT:** the base station that keeps Icarus flying

<br clear="all">

## Contact
Design details available on request once the disclosure process allows.

📫 *suryak.engineer@gmail.com* · *https://www.linkedin.com/in/surya-k-926994292/*
