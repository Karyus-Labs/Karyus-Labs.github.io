---
layout: post
title: "Drone flight control with motion capture"
date: 2026-12-15
categories: [Aerospace, Robotics]
tags: [Python, MATLAB, OptiTrack, Control]
description: "A student project at Centrale Méditerranée working toward autonomous flight of a small drone with OptiTrack cameras."
---

We want a DJI RoboMaster TT to follow a path on its own in the flight arena at Centrale Méditerranée. I have led this student project since February 2026. The team now has five people.

## How it works

OptiTrack cameras measure the position of the drone. A Python program reads that position, compares it with the planned path and works out the next command. The command goes to the drone over Wi-Fi, 25 times per second.

## My part

I planned the project and its risk register, then led the software development and the test campaign. A teammate wrote the first version of the OptiTrack link and of the command loop.

## Results so far

In December 2026, the drone flew a 1 m square on its own in 6 flights (7 laps), always within 10 cm of the path.

It also avoided obstacles in flight, using potential fields. We started with virtual obstacles and then used real ones, including one that moved and was tracked by OptiTrack.

The flight software has been tested on the bench, with commands sent at 25 Hz.

The controller is a PID with anti-windup. In simulation, its largest error is about 2 cm along the sides of a 1 m square. We checked it in both Python and MATLAB.

Flight is locked by default in the code. The software also stops the drone if the cameras lose it, and it sets limits on battery and temperature. Automated tests cover these cases.

## Next step

The next step is the final demonstration, planned for January 2027. I'll update this page with the results.

The code belongs to the team, so it isn't public.
