# Wiki of IEEE 802.11a OFDM receiver based on GNURadio.

This Wiki provides an overview of each signal processing block 
used in the GNU Radio module implemented in this repository. It 
also includes a brief theoretical background on the OFDM technique
used in the IEEE 802.11a standard.

## Brief overview of OFDM

Orthogonal Frequency-Division Multiplexing (OFDM) is a digital 
multicarrier modulation technique that divides a high-rate data 
stream into multiple lower-rate substreams transmitted simultaneously 
over a set of orthogonal subcarriers. This approach converts a 
frequency-selective wideband channel into multiple flat-fading 
narrowband channels, simplifying equalization and improving 
robustness to multipath effects.

### Real-Life Problems Solved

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

To further reduce ISI, each OFDM symbol includes a cyclic prefix
(CP), a guard interval created by copying the end of the symbol 
to its beginning. This introduces some redundancy, but it allows 
the receiver to handle multipath reflections more effectively, 
ensuring the orthogonality of subcarriers is preserved.

### Why OFDM Is an Effective Solution

For a narrowband signal, the channel frequency response is approximately
flat, meaning all frequency components experience similar attenuation. 
However, for wideband signals, the channel response varies across the 
spectrum, leading to frequency-selective fading and signal distortion.

OFDM overcomes this issue by splitting the wideband channel into multiple 
narrowband subchannels, each modulated by an independent subcarrier. Since 
each subcarrier experiences a nearly flat channel response, simpler 
equalization can be applied per subcarrier at the receiver.

Another advantage of OFDM is its flexibility with modulation schemes. 
Traditional modulations such as M-ary Amplitude Shift Keying (MASK), 
Frequency Shift Keying (MFSK), Phase Shift Keying (MPSK), or Quadrature 
Amplitude Modulation (QAM) can be independently applied to each subcarrier, 
allowing adaptive modulation based on channel conditions.

## Frame Detection

### Autocorrelation

### Matched Filtering

## Frame Decoding