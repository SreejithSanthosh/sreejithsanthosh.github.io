---
title: "How do you pump a swing?"
date: 2026-11-01
summary: "Internal forces cannot change angular momentum, yet a person on a swing goes higher without touching the ground. Where does the angular momentum come from?"
ShowReadingTime: false
---

Anyone who has been on a playground knows that you can make a swing go higher just by moving your body at the right moments, without ever touching the ground. That raises a puzzle. Your muscles exert only internal forces, and internal forces cannot change the total angular momentum of the swing about its pivot. So where does the extra angular momentum come from? In this note I model the swinger as a double pendulum (rope plus seat and upper body, with the legs as a second link) driven by a torque at the hip. I derive the equations of motion and simulate both free and pumped swinging. Well-timed pumping, with a hip flip just before each turning point, makes the amplitude grow steadily. Pumping at a fixed rhythm fails at large amplitude because the swing's period lengthens, so timing matters more than strength. With air drag the amplitude saturates, growing roughly like the square root of the pumping amplitude. The resolution of the puzzle is that one of the equations of motion is exactly the angular-momentum balance about the pivot: *all* of the angular momentum is supplied by gravity's torque about the pivot, while *all* of the energy is supplied by the rider's muscles. The hip flip uses muscular work to make the next excursion a little larger, and gravity, acting over that larger excursion, pays out more angular momentum.

**Read the full note:** [How a swing is pumped: a double-pendulum model with a hip torque (PDF)](/blog/swing_pumping_model.pdf)
