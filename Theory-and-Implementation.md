# Wiki of IEEE 802.11a OFDM receiver based on GNURadio.

This wiki will provide an overview of each block used on the 
GNURadio module provided in the source files of this repository.

## Brief overview of OFDM

Orthogonal Frequency-Division Multiplexing (OFDM) is a digital 
encoding technique of frequency multiplexing that separates a high-rate 
data stream into multiple lower-rate data streams across the spectrum
using unique orthogonal subcarriers. 
This essentially transforms a frequency-selective wideband channel 
into multiple non-selective narrowband channels.

### Real-Life Problems Solved

The main problem OFDM was designed to solve is Inter-Symbol 
Interference (ISI) caused by multipath propagation.
The multipath in wireless communication exists because a radiated
signal by an antenna, independently of its radiation shape, will
suffer from reflections and scattering on environment objects
which leads to multiple paths before reaching the receiver antenna. 
These different paths have varying lengths, meaning the delayed 
versions of the signal arrive at the receiver at slightly different 
times. This effect is called the delay spread, and introduces the 
phenomena of a time variant channel.

When the delay spread is significant (i.e., longer than the symbol duration), 
the energy from one transmitted symbol enters into the time window 
of the next symbol, causing ISI and making it difficult for the 
receiver to distinguish between consecutive symbols.

The OFDM significantly increases the symbol duration by dividing the data rate 
across many subcarriers. By making the symbol duration much longer than the 
channel's delay spread, OFDM effectively mitigates or eliminates ISI.
In reality, a OFDM symbol also includes a cyclic prefix (i.e., an additional
overhead) to improve even more the ISI at the cost of increasing effective 
total symbol time. 

### Why OFDM Came to Be a Good Solution



## Frame Detection

### Autocorrelation

### Matched Filtering

## Frame Decoding