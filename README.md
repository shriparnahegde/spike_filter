Overview:

This repository contains the RTL design and testbench for a Digital Spike Filter. In digital hardware design, signals crossing clock domains or originating from noisy external environments often contain narrow, unwanted transient pulses (spikes or glitches). This filter processes incoming digital signals and removes these transient spikes, ensuring that only stable, valid signal transitions are passed through to the rest of the system.

Clean, glitch-free signals are absolutely vital for meeting tight setup and hold constraints during Static Timing Analysis (STA), as well as for maintaining predictable logic states in Design for Testability (DFT) architectures when generating ATPG patterns with industry tools like Cadence Modus.

How It Works:

The design utilizes a digital sampling mechanism synchronized to the system clock.

1.The filter continuously samples the input signal.

2.A change in the input is only propagated to the output if the new logic level remains stable for a predefined number of clock cycles.

3.Pulses shorter than this threshold are classified as noise and ignored, preventing metastability in downstream logic.
