# How to Modulate Pitch With an LFO (Low-Frequency Oscillator) In Synapse Audio's Dune 2

## Summary

This article explains how to use an LFO (Low-Frequency Oscillator) to modulate the pitch of a host oscillator in Synapse Audio's Dune 2. But before we dive into LFOs and pitch modulation, we first need to understand what we mean by the term "oscillator" and the principle of oscillation.

##  Table of Contents
1. [What Is An Oscillator?](#What-Is-An-Oscillator)
2. [What Is An LFO?](#What-Is-An-LFO)
3. [Modulating Pitch With An LFO](#Modulating-Pitch-With-An-LFO)

## What Is An Oscillator? 

Oscillators, the primary sound generators, are the building blocks of sound. The most common types of oscillators are:

* Sine wave
* Square wave
* Triangle wave
* Saw wave (Sawtooth)

![Table of the Four Primary Waveforms](https://github.com/ajniles/portfolio-aaron/blob/main/Waveforms.svg.png)

The term oscillation is used to describe the repeated movement of something from a starting point to an end point and back again. Applied to sound, oscillators, or waveforms, are audio signals that move back and forth continuously and steadily. Imagine a game of professional table tennis. As the ball is hit between two players, it oscillates from one paddle to another. As soon as one player stops hitting the ball, oscillation stops.  

The names of the individual oscillators correlate to how they react over time. As an example, a saw wave, or sawtooth, is named that way because its extreme edges resemble the sharp edges of a saw. 

The shape of an oscillator has a direct effect on how it is heard. This shape, and the the sound the oscillator generates, can be altered in various ways. One of the primary ways it can be altered is through the use of an LFO.

## What Is An LFO?

Like oscillators, LFOs generate signal using waveforms. They even behave like oscillators. But unlike oscillators, LFOs are inaudible. Their primary function is not to generate sound, but to alter or modulate a pre-existing one. 

If we return to our table tennis example, imagine that midway through a match a large fan is aimed at the center of the table. The addition of air will affect the ball's movement, rotation and speed. The rhythm and pacing of the ball's oscillation between the two players would change drastically.

In similar fashion, an LFO acts an external force which is applied to an oscillator to alter its shape and sound.

![Image of a Low Frequency Oscillator](https://github.com/ajniles/portfolio-aaron/blob/main/LFO.jpeg)

## Modulating Pitch With An LFO

| **Step 1** | **Open Dune 2 in your DAW** | 
--- | --- |
| **Step 2** | **Load Initialize Patch** | 
| **Step 3** | **Click on Mod Matrix Tab** |