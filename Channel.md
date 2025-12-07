<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/gr_channel.png" alt="transmitter" width="900" height="auto" />

Fig. 1. GRC implementation of an AWGN channel with multipath, including independent transmitter and receiver oscillator frequencies. By enabling the additional blocks, the system can also operate with an external SDR as the input and/or output device, or alternatively replay previously recorded measurements from a file.

The channel model in GRC serves as a basic simulator for evaluating, designing, and testing wireless signals, waveforms, and algorithms under controlled conditions. It allows the transmitter output to be altered in a manner that emulates realistic channel impairments, including AWGN, frequency offsets, timing errors, and multipath propagation.

The block parameters include:

- Noise Voltage: Specifies the Root-Mean-Square (RMS) voltage of the additive AWGN source. In this implementation, the noise voltage is set to 1, and the actual noise power is scaled according to the desired SNR by multiplying the transmitted signal with a factor:

```math
e = \sqrt{10^{\text{SNR}/10}}
```

This formulation allows to dynamically adjust the SNR in run time via a GUI slider, enabling interactive experimentation with different noise levels without modifying the flowgraph.

- Frequency Offset: The normalized frequency offset emulates the effect of oscillator mismatches between transmitter and receiver. A value of 0 indicates no offset, while, for example, 0.25 corresponds to a quarter of the symbol rate.

- Sample Timing Offset ($\epsilon$): Represents a mismatch between the transmitter and receiver sampling clocks. A value of 1.0 means no timing error, whereas values slightly different from 1 emulate clock rate discrepancies, which can cause symbol misalignment.

- Multipath Taps: The block can emulate multipath propagation using a FIR filter. The taps parameter specifies the relative amplitudes and delays of the channel paths. By adjusting these taps, simple multipath delay profiles can be simulated to study their effect on OFDM symbols.

- Noise Seed: Provides a seed for the pseudo-random noise generator, allowing the AWGN to be reproducible across simulations.

This channel model provides a simple yet flexible framework to test OFDM systems like IEEE 802.11a/g. For more advanced scenarios involving time-variant fading channels, the `Channel Model 2` block could be used. 

## References

[1] GNU Radio, Accessed: Dec. 4, 2025. [Online]. Available: https://wiki.gnuradio.org/index.php/Tutorials