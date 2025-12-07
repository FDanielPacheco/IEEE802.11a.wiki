<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/gr_transmitter_phy.png" alt="transmitter_phy" width="1100" height="auto" />

Fig. 1. GRC implementation of the IEEE 802.11a/g physical link layer of the transmitter.

The physical layer of the IEEE 802.11 a/g transmitter starts by receiving the tagged symbols and applying the `OFDM Carrier Allocator` as seen in Fig. 1,
followed by the IFFT and finally the addition of the `OFDM Cyclic Prefixer`. Additionally, its amplitude is decreased and `Packet Pad2` is used before transmitting the symbols over the air.

## OFDM Carrier Allocator

This block converts a stream of complex scalar modulation symbols into frequency-domain OFDM symbols suitable for transmission. Each output OFDM symbol is represented as a vector of length equal to the `FFT length` field, ready to be processed by an IFFT block to generate the time-domain waveform. In addition to mapping data symbols to carriers, the block supports the insertion of pilot symbols at specific subcarriers, enabling channel estimation and tracking at the receiver. 

Carrier indexing follows the convention where index 0 corresponds to the DC carrier, which should not be allocated. Carriers below DC can be indexed negatively or with high positive numbers, with index -1 and the maximum index both identifying the subcarrier immediately below DC.
The block propagates tags from input symbols to the corresponding OFDM symbol, preserving metadata across the frequency-domain mapping. 

The block parameter fields are as follows, based on [techinical specifications](Brief-overview-of-OFDM#ieee-80211-ofdm-technical-specifications).
- FFT Length: 64, because the IEEE 802.11a/g symbol without considering the cyclic prefix has 64 samples at a 20 MHz sampling frequency.
- Ocupied Carriers: (list(range(-26, -21)) + list(range(-20, -7)) + list(range(-6, 0)) + list(range(1, 7)) + list(range(8, 21)) +list( range(22, 27)),)
- Pilot Carriers: ((-21, -7, 7, 21), )

The rest of the parameters, pilot symbols and sync words, can be better visualized to their dimensions in the correspondent tables in the document [3].

## OFDM Cyclic Prefixer 

DM symbols that have already been transformed into the time domain by an IFFT block. The cyclic prefix replicates the last CP Length samples of each OFDM symbol and prepends them to the symbol, creating a guard interval that mitigates inter-symbol interference caused by multipath propagation. Pulse shaping is applied using a raised cosine filter, smoothing symbol transitions and reducing out-of-band spectral leakage.

The input to the block is a stream of time-domain OFDM symbols, optionally grouped as entire frames. When processing complete frames, a Length Tag Key must be specified; this tag indicates the number of OFDM symbols within the frame. The output is a continuous stream of scalar complex symbols, each including the cyclic prefix and the pulse-shaped waveform. If the roll off parameter is greater than zero, the final OFDM symbol in a frame is followed by the pulse shaping delay line, ensuring the entire frame is properly shaped for transmission.

Key parameters of the block include FFT length, which defines the length of the OFDM symbols, CP Length, specifying the number of samples to use for the cyclic prefix, and roll off. This sets the length of the pulse shaping flanks in samples. Roll off is sometimes expressed as a percentage of the FFT length, calculated as:

```math
 \beta(\%) = \frac{\beta(\text{samples})}{\text{FFT Length}} \, 100.
```

For the IEEE 802.11a/g the FFT length is set to 64 samples, and the cyclic prefix to 16 samples, totalizing with the 80 samples per OFDM symbol, as previously mentioned in the receiver. For the roll off, a value of 2% is used.

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/outputwaveform.jpeg" alt="out" width="1100" height="auto" />

Fig. 2. Power spectrum of the transmitted IEEE 802.11a/g signal, illustrating the OFDM subcarrier allocation and overall spectral occupancy.


## Reference

[1] B. Bloessl, M. Segata, C. Sommer, and F. Dressler, “An IEEE 802.11a/g/p OFDM receiver for GNU radio,” in Proceedings of the Second Workshop on Software Radio Implementation Forum, 2013, pp. 9–16. doi: 10.1145/2491246.2491248. 

[2] B. Bloessl, M. Segata, C. Sommer and F. Dressler, "Towards an Open Source IEEE 802.11p stack: A full SDR-based transceiver in GNU Radio," 2013 IEEE Vehicular Networking Conference, Boston, MA, USA, 2013, pp. 143-149, doi: 10.1109/VNC.2013.6737601.

[3] "IEEE Standard for Information technology--Telecommunications and information exchange between systems Local and metropolitan area networks--Specific requirements Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," in IEEE Std 802.11-2012 (Revision of IEEE Std 802.11-2007), pp.1-2793, 29 March 2012, doi: 10.1109/IEEESTD.2012.6178212.

