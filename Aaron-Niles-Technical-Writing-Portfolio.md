# How to Use an LFO (Low Frequency Oscillator) to Modulate Modulate Pitch
# Table of Contents
1. [Introduction](#Introduction)
2. [What Is An Oscillator?](#What-Is-An-Oscillator)
3. [What Is An LFO?](#What-Is-An-LFO)
4. [Modulating Pitch With An LFO](#Modulating-Pitch-With-An-LFO)

## Introduction

This article explains how to use an LFO (Low-Frequency Oscillator) to modulate the pitch of a host oscillator. But before we dive into LFOs and pitch modulation, we first need to understand what is meant by the term "oscillator" and the principle of oscillation.

## What Is An Oscillator? 

The term oscillation is used to describe the repeated movement of something from a starting point to an end point and back again. Applied to sound, oscillators, or waveforms, are audio signals that move back and forth continuously and steadily. Imagine a game of professional table tennis. As the ball is hit between two players, it oscillates from one paddle to another. As soon the ball stops being hit, oscillation stops.  

Oscillators, the primary sound generators, are the building blocks of sound. The most common types of oscillators are:

* Sine wave
* Square wave
* Triangle wave
* Saw wave (Sawtooth)

![Table of the Four Primary Waveforms](https://github.com/ajniles/portfolio-aaron/blob/main/Waveforms.svg.png)

The names of the individual oscillators correlate to how they react over time. As an example, a saw wave, or sawtooth, is named that way because its extreme edges resemble the sharp edges of a saw. 

The shape of an oscillator has a direct effect on how it is heard. This shape, and the the sound the oscillator generates, can be altered in various ways. One of the primary ways it can be altered is through the use of an LFO.

## What Is An LFO?

Like oscillators, LFOs generate signal using waveforms. They even behave like oscillators. But unlike oscillators, LFOs are inaudible. Their primary function is therefore not to generate sound, but to alter or modulate a pre-existing one. If we return to our table tennis example, imagine that midway through a match the hollow ball is filled with water. The effects would be immediately obvious. The rhythm and pacing of the ball's oscillation between the two players would change drastically. An external force, in this case water, has been applied to the ball to affect its movement, rotation and speed. 

In similar fashion, an LFO is an external force (an oscillator) which is used to alter the shape and sound of a host sound or oscillator.

![Image of a Low Frequency Oscillator](https://github.com/ajniles/portfolio-aaron/blob/main/LFO.jpeg)

## Modulating Pitch With An LFO

| col 1 | col 2 | col 3 |
--- | --- | --- 
| col1 text | col2 text | col3 text |