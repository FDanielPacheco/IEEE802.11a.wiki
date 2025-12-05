Orthogonal Frequency-Division Multiplexing (OFDM) is a digital 
multicarrier modulation technique that divides a high-rate data 
stream into multiple lower-rate substreams transmitted simultaneously 
over a set of orthogonal subcarriers. This approach converts a 
frequency-selective wideband channel into multiple flat-fading 
narrowband channels, simplifying equalization and improving 
robustness to multipath effects.

## Real-Life Problems Solved

The primary issue addressed by OFDM is Inter-Symbol 
Interference (ISI), which arises from multipath propagation.
In wireless environments, transmitted signals encounter 
reflections, diffractions, and scatterings caused by objects 
in the surroundings. As a result, multiple delayed copies of 
the same signal arrive at the receiver. The differences in 
propagation paths cause delay spread, which leads to 
overlapping symbols and, consequently, ISI.

When the channel’s delay spread exceeds the symbol duration, 
the receiver struggles to correctly distinguish consecutive symbols.
OFDM mitigates this by extending the symbol duration: since data 
is transmitted in parallel over many subcarriers, each subcarrier
operates at a lower data rate, effectively increasing the symbol
time relative to the channel delay spread.

To further reduce ISI, each OFDM symbol includes a Cyclic Prefix
(CP), a guard interval created by copying the end of the symbol 
to its beginning. This introduces some redundancy, but it allows 
the receiver to handle multipath reflections more effectively, 
ensuring the orthogonality of subcarriers is preserved.

## Why OFDM Is an Effective Solution

For a narrowband signal, the channel frequency response is approximately
flat, meaning all frequency components experience similar attenuation. 
However, for wideband signals, the channel response varies across the 
spectrum, leading to frequency-selective fading and signal distortion.

OFDM overcomes this issue by splitting the wideband channel into multiple 
narrowband subchannels, each modulated by an independent subcarrier. Since 
each subcarrier experiences a nearly flat channel response, simpler 
equalization can be applied per subcarrier at the receiver.

By designing the subcarriers to be orthogonal to each other, OFDM allows their 
spectra to overlap without causing Inter-Carrier Interference (ICI). This orthogonality
also enables efficient implementation using the IFFT/FFT, which generates and 
demodulates all subcarriers simultaneously. As a result, OFDM achieves high spectral 
efficiency while maintaining low-complexity processing.

Another advantage of OFDM is its flexibility with modulation schemes. 
Traditional modulations such as M-ary Amplitude Shift Keying (MASK), 
Frequency Shift Keying (MFSK), Phase Shift Keying (MPSK), or Quadrature 
Amplitude Modulation (QAM) can be independently applied to each subcarrier, 
allowing adaptive modulation based on channel conditions.

## OFDM Waveform

Each subcarrier can be described as:

```math
s(t) = A(t) \, \exp \Big( j \, \omega \, t + j \, \phi(t) \Big)
```
Where $A_c(t)$ and $\phi_c(t)$ represent the amplitude and phase of 
the signal, respectively, which remain constant over the symbol 
duration $T_s$. Since an OFDM symbol consists of $N$ orthogonal subcarriers, 
the total signal can be expressed as:

```math
s_s(t) = \sum^{N-1}_{n=0} A_n(t) \, \exp \Big[ j \, ( \omega_0 + n \, \Delta\omega ) \, t + j \, \phi_n(t)  \Big]
```

Sampling this signal at period $T$ (with $T_s = N T$) gives:

```math
s_s[k] = s_s(k \, T) = \sum^{N-1}_{n=0} A_n \, \exp \Big[ j \, ( \omega_0 + n \, \Delta\omega ) \, k \, T + j \, \phi_n  \Big] 
```

By choosing the subcarrier spacing as 
$\Delta\omega = \frac{2\pi}{T_s} = \frac{2\pi}{N \, T_c}$, 
the OFDM subcarriers remain orthogonal over the symbol duration. 
With $\omega_0 = 0$, the discrete-time signal becomes:

```math
s_s[k] = \sum^{N-1}_{n=0} X_n \, \exp \Bigg[ j \, \frac{n \, 2 \, \pi \, k}{N}  \Bigg] 
```

This expression is the Inverse Discrete Fourier Transform (IDFT) 
of the modulated data symbols $X_n = A_n e^{j \phi_n}$
In practical systems, the OFDM waveform is generated using the 
Inverse Fast Fourier Transform (IFFT), and recovered at the receiver 
using the FFT.

Note, the orthogonality condition is satisfied because:

```math
\int_0^{T_s} dt \, \text{exp} \Big( j \, (w_n - w_m) \, t \Big ) = 0, \quad \text{for } n \ne m
```
In practice, this integration window of duration $T_s$ is realized 
by the receiver's matched filter (or equivalently, by the FFT operation) 
that processes one OFDM symbol at a time. Proper time synchronization 
ensures that the window boundaries align with the transmitted symbol, 
preserving subcarrier orthogonality.


## IEEE 802.11 OFDM Technical Specifications

The following tables summarize the key physical layer parameters used 
for OFDM in the 802.11a (5 GHz band) and 802.11g (2.4 GHz band) standards.

Tab. 1. OFDM parameters

Parameter | Value | Notes
-- | -- | --
Channel Bandwidth | 20 MHz | Standard channel width.
FFT / IFFT Size | 64 points | Defines the number of subcarriers.

<img src="https://openofdm.readthedocs.io/en/latest/_images/subcarrier.png" alt="subcarrier_organizationrl" width="600" height="auto" />

Fig. 1. Subcarriers organization [1]

Tab. 2. OFDM subcarriers

Parameter | Value | Notes
-- | -- | --
Total Subcarriers | 64 | Indices $-32$ to $+31$.
Used Subcarriers | 52 | Includes Data and Pilot subcarriers.
Unused Subcarriers | 12 | DC Null and Guard Bands.
Data Subcarriers | 48 | Carries payload data.
Pilot Subcarriers | 4 | Located at subcarriers: $-21, -7, +7, +21$.
Subcarrier Spacing | 15.625 kHz | $20 \text{ MHz} / 64$.

The unused subcarriers consist of the DC subcarrier (index 0) and guard bands 
at the lower and upper edges of the spectrum.

These subcarriers along the edges are used to decrease the complexity of 
antialiasing filters. Given a sample rate of 20 MHz (complex), and a 
pass-band of 16.25 MHz a low order (e.g., 3th-order) low-pass filter is capable
of having high selectivity for the pass-band. IEEE802.11a/g receivers are made 
for a large population, and any cost savings that can be achieved by the design 
of the waveform are attractive to hardware manufacturers.

The null subcarrier at DC follow the same principle, to allow RF designers to implement
direct-conversion (zero-IF) RF receivers, which skip the Intermediate Frequency (IF)
stage done by heterodynes receivers, and rejection of the image frequencies, to downsample
the baseband signal from the original carrier frequency direcly to the baseband. One 
disadvantage of zero-IF receivers is that they typically encounter a strong interfering 
signal at DC. This can be caused by direct leakage of the Local Oscilator (LO) signal through 
the mixer stage to the antenna input and then reflected into the mixer stage. The overall effect is that 
the LO energy will self-mix and create a DC offset signal. The offset may be large enough 
to overload the baseband amplifiers and prevent receiving the wanted OFDM signal.

Tab. 3. OFDM Symbol

Parameter | Value | Notes
-- | -- | --
Sampling Rate | 20 MHz | Determines the symbol duration.
Useful Symbol Duration ($T_u$) | $3.2 \text{μs}$ | $1 / (15.625 \text{kHz})$.
Cyclic Prefix Duration ($T_{c}$) | $0.8 \text{ μs}$ | $T_u / 4$.
Total OFDM Symbol Duration | $4.0 \text{μs}$ | $T_u + T_c$.
Useful Samples per Symbol | 64 samples |  
Cyclic Prefix Samples | 16 samples |  
Total Samples per Symbol | 80 samples |  

The frame preamble begins with the Short Training Field (STF), a repetitive sequence enabling  
detection of incoming packets and initial synchronization. It is followed by 
the Long Training Field (LTF), which offers longer, more stable reference symbols used to estimate 
the radio channel and perform fine timing and frequency corrections.

Tab. 4. OFDM Packet Detection Sequences

Field | Contents | Duration | Repetition | Purpose
-- | -- | -- | -- | --
STF | 10 short OFDM symbols | 8 μs | 10 repetitions of a short sequence | Packet detection, AGC convergence, coarse frequency offset estimation
LTF | 2 long OFDM symbols | 8 μs | 2 repetitions | Channel estimation, fine frequency offset correction

The packet structure is demonstrated in Fig.2. 

![ieee_packet](https://openofdm.readthedocs.io/en/latest/_images/training.png)

Fig. 2. IEEE 802.11a/g OFDM Packet Structure [1]

## References

[1] J. Shi and OpenOFDM Project Contributors, "OpenOFDM: Synthesizable, Modular Verilog Implementation of 802.11 OFDM Decoder." Accessed: Dec. 4, 2025. [Online]. Available: https://openofdm.readthedocs.io/en/latest/overview.html

[2] B. Bloessl, M. Segata, C. Sommer, and F. Dressler, “An IEEE 802.11a/g/p OFDM receiver for GNU radio,” in Proceedings of the Second Workshop on Software Radio Implementation Forum, 2013, pp. 9–16. doi: 10.1145/2491246.2491248. 