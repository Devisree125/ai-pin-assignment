About This Repository:

This repository contains my solution for the AI Pin hiring challenge assignment.

The complete solution is provided in the attached PDF file, which includes:

 1. Hardware and architecture design reasoning

 2. Memory calculation for audio buffering

 3. Privacy protection using hardware-level mic cutoff

 4. Firmware logic implemented using a state-machine approach in C

What I Implemented:

1. Dual-Core Low Power Architecture

   Designed a system using a low-power core for continuous wake-word detection.

   Used a high-performance core only when required for audio capture and cloud communication.

   This minimizes battery usage for a wearable device.

2. Audio Memory Calculation

   Calculated RAM required for 10 seconds of 16 kHz, 16-bit mono audio.

   Compared it with available SRAM.

   Concluded that buffering is not possible without streaming, compression, or external memory.

3. Privacy Hardware Design

   Proposed a physical mute switch that cuts power to the microphone.

   Ensures privacy at hardware level and cannot be overridden by software.

4. Firmware State Machine (C)

   Implemented IDLE, LISTENING, and ERROR states.

   Button press starts listening if battery is above threshold.

   Battery below 10% triggers error state.

   Added safety timeout to prevent continuous listening.

   LED indicates current system state.

Files in This Repository:

medoc.pdf → Full solution document

README.txt → Overview of approach and implementation

Focus Areas:
             1. Low power design
             2. Privacy by hardware
             3. Safe firmware behavior
             4. Clear state-based logic

How to use:

Open the PDF file to view the full assignment solution.