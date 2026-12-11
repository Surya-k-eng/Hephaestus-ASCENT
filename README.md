\# ASCENT 🔋🚁

\### Autonomous Battery Swap and Charging Base Station for Drones

\*Part of the Icarus drone system · repo: Hephaestus\*



!\[ASCENT base station with a drone on the landing platform](images/fig13-assembled-with-drone.jpg)



\[!\[ASCENT demo: autonomous battery swap](https://img.youtube.com/vi/bjAyfPhSSEc/maxresdefault.jpg)](https://www.youtube.com/watch?v=bjAyfPhSSEc)

▶️ \*\*\[Watch the full demo, shown to the ISRO jury](https://www.youtube.com/watch?v=bjAyfPhSSEc)\*\*



> 🔒 \*\*Detailed design, mechanism and algorithms are currently under IP disclosure\*\* and will be published after filing.



\## The problem

Small multirotor drones fly for minutes on one battery, and every battery change needs a person at the drone. That blocks unattended missions in remote or hazardous places.



\## What ASCENT does

A ground station that handles the entire turnaround with \*\*no human involved\*\*:



1\. \*\*Detects\*\* a landed drone

2\. \*\*Aligns\*\* it mechanically, so it rests in the same position every time

3\. \*\*Swaps\*\* the depleted battery for a charged one

4\. \*\*Charges\*\* the removed battery immediately, ready for the next cycle

5\. \*\*Resets\*\* and waits for the next landing



The result is a drone that can fly repeated missions unattended.



\## Status

✅ The complete station is \*\*built, tested with a real drone, and recorded on video\*\*.



\## Highlights

\- \*\*Low-cost and repeatable:\*\* simple stepper-driven mechanics and embedded control, with no robotic arm

\- \*\*Works with an ordinary small drone:\*\* the station does the alignment, so the drone doesn't need to land precisely

\- \*\*Fully autonomous cycle:\*\* runs as a non-blocking state machine on an embedded controller

\- \*\*Portable:\*\* the whole station is a single carry-able unit



\## Tech stack

Embedded control (Arduino MEGA + CNC shield) · stepper motors and drivers · linear actuation · contact charging · limit-switch homing · ultrasonic sensing · 3D-printed parts (PLA+/PETG) · aluminium extrusion frame



\## Gallery

| Annotated top view | CAD with drone | Front view |

|---|---|---|

| !\[Annotated top view](images/fig01-top-view-annotated.jpg) | !\[CAD with drone on platform](images/fig03-cad-drone-on-platform.jpg) | !\[Front view of the landing station](images/fig07-front-view-landing-station.jpg) |



\## Part of a bigger system

\- \*\*Icarus:\*\* the drone

\- \*\*Daedalus:\*\* the lightweight image matcher for drone frames

\- \*\*ASCENT:\*\* the base station that keeps Icarus flying



\## Contact

Design details available on request once the disclosure process allows.

📫 \*\[your email]\* · \*\[LinkedIn]\*

