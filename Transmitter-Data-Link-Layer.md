To validate the IEEE 802.11a/g receiver, its counterpart—a transmitter—was implemented. As expected, its construction mirrors that of the receiver but with reversed data flow. The processing chain is divided into two layers: the data link layer and the physical (PHY) layer.

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/gr_transmitter_mac.png" alt="transmitter_mac" width="1200" height="auto" />

Fig. 1. GRC implementation of the IEEE 802.11a/g data link layer of the transmitter with predefined MAC addresses and payload message.

## Message Strobe

Fig. 1 illustrates the data link layer implemented in GRC, originally developed by Bloessl *et. al.* [1].
The entry point of the pipeline is the Message Strobe block, a native GNU Radio block that accepts two parameters: the message to be transmitted as a PMT object (refer to the section GRC messages) and the transmission period. In this repository, the Message Strobe is used for periodic message injection into the pipeline. More sophisticated sources (e.g., UDP sockets or higher-level interfaces) could replace this block where needed.

The current implementation transmits a message defined as:

```python
pmt.intern("".join(chr(i) for i in range(ord('A'), ord('Z')+1)) * (pdu_length // 26 + 1))
```

which fills the payload with repeated sequences of the uppercase Latin alphabet, sized to match the PDU length specified in the GUI at runtime.

## WiFi MAC

The next block, still operating in PMT space, is the `WiFi MAC`. It assembles a valid MAC frame by inserting the source address, destination address, and Basic Service Set (BSS) identifier. It also populates the frame control fields, subtype, and sequence number. The output is a complete MAC Protocol Data Unit (MPDU), which may be inspected using the Message Debug block.

Example output:

```
***** VERBOSE PDU DEBUG PRINT ******
((crc_included . #t))
pdu length =        158 bytes
pdu vector contents = 
0000: 08 00 00 00 42 42 42 42 42 42 23 23 23 23 23 23 
0010: ff ff ff ff ff ff 20 00 41 42 43 44 45 46 47 48 
...
************************************
```

Further parsing of the MAC header is performed by the `WiFi Parse MAC` block, yielding:

```
duration: 00 00
frame control: 00 08 (DATA)
Subtype: Data
seq nr: 1
address 1: 42:42:42:42:42:42
address 2: 23:23:23:23:23:23
address 3: ff:ff:ff:ff:ff:ff
instantaneous fer: 0
ABCDEFGHIJKLMNOPQRSTUVWXYZ...
```

To quantify the number of packets transmitted versus received, the `Wireshark Connector` block is used. Its output is written to disk by a `File Sink`, producing a .pcap file compatible with Wireshark or similar tools.

## WiFi Mapper

Continuing in the processing chain, the `WiFi Mapper` consumes the MAC-layer message and constructs the Physical Layer Service Data Unit (PSDU). This unit comprises:

* Service Field (16 bits):
  Initializes the receiver’s descrambler. The first seven bits are zero, enabling reconstruction of the scrambler’s initial state. The remaining bits are reserved.

* Data Field:
  Contains the MAC protocol data unit from the upper layer.

* Tail Bits (6 bits):
  Six zero bits appended to force the convolutional encoder into the zero state at termination.

* Pad Bits:
  Zero bits appended to ensure that the number of coded bits fits exactly into an integer number of OFDM symbols for the selected Modulation and Coding Scheme (MCS).

### Scrambling

To improve spectral properties and prevent extended sequences of identical bits, the PSDU is scrambled using a 7-bit Linear Feedback Shift Register (LFSR) governed by

```math
S(x) = x^7 + x^4 + 1 
```

There are ($2^7 = 128$) possible scrambler states. The transmitter selects one pseudo-randomly. Because the first seven bits of the Service Field are zero, the receiver can deduce the initial LFSR state using a lookup table. This ensures a synchronized scrambler/descrambler pair across the link.

### Convolutional Encoding and Puncturing

The scrambled bits are encoded with the IEEE 802.11a/g rate-1/2 convolutional encoder, defined by a constraint length ($K = 7$) and generator polynomials:

* ($G_0 = 133_8$)
* ($G_1 = 171_8$)

Higher coding rates (2/3, 3/4) are achieved through standardized puncturing patterns that remove selected encoder outputs to increase spectral efficiency.

Table 2 summarizes modulation-dependent PHY parameters.

Tab. 2.  Modulation-Dependent Parameters (IEEE 802.11a/g)

| Modulation | Coding Rate | Bit Rate (Mb/s) | NBPSC | NCBPS | NDBPS |
| ---------- | ----------- | --------------- | ----- | ----- | ----- |
| BPSK       | 1/2         | 6               | 1     | 48    | 24    |
| BPSK       | 3/4         | 9               | 1     | 48    | 36    |
| QPSK       | 1/2         | 12              | 2     | 96    | 48    |
| QPSK       | 3/4         | 18              | 2     | 96    | 72    |
| 16-QAM     | 1/2         | 24              | 4     | 192   | 96    |
| 16-QAM     | 3/4         | 36              | 4     | 192   | 144   |
| 64-QAM     | 2/3         | 48              | 6     | 288   | 192   |
| 64-QAM     | 3/4         | 54              | 6     | 288   | 216   |

Where:

* NBPSC – Number of Bits Per Subcarrier
* NCBPS – Number of Coded Bits Per OFDM Symbol
* NDBPS – Number of Data Bits Per OFDM Symbol

Define:

```math
s = \max\left( \frac{\mathrm{NBPSC}}{2},\ 1 \right)
```

which describes the number of coded bits mapped onto each dimension (I/Q axes) of the QAM constellation.

### Interleaving (Bit Permutation)

Interleaving combats frequency-selective fading and burst errors. The interleaver operates on a per-OFDM-symbol basis and consists of two permutations.

The coded bitstream is notionally written row-wise into a matrix and read column-wise. For 802.11a/g, the matrix has:

* NCOL = 16 columns
* NROW = ($3 \times \mathrm{NBPSC}$) rows

Let:

* (k) – index of bit before interleaving
* (i) – index after the first permutation
* (j) – index after the second permutation

First permutation (frequency-diversity spreading):

```math
i = \left( \frac{N_{\mathrm{CBPS}}}{16} \right)(k \bmod 16)
  + \left\lfloor \frac{k}{16} \right\rfloor 
```

Second permutation (bit-reliability optimization):

```math
j = s\left\lfloor \frac{i}{s} \right\rfloor
  + \left( i + N_{\mathrm{CBPS}} - \left\lfloor \frac{i}{N_{\mathrm{CBPS}}} \right\rfloor \right)
    \bmod s 
```

The resulting interleaved bitstream is significantly more resilient to multipath fading and noise bursts.

### Symbol Mapping and Modulation

After interleaving, bits are grouped according to the number of bits per modulation symbol defined by the MCS. These groups enter the symbol mapper, which transforms them into complex constellation points for the data subcarriers.

The mapper outputs a stream of byte-sized chunks, where each byte represents one modulation symbol. The `Chunks to Symbols` block converts each byte into a complex symbol. At this stage, the `QT GUI Constellation Sink may` be used to visualize the constellation of the resulting PDU.

The resulting tagged streams are forwarded to the PHY layer.

The upper pipeline, containing the packet header generator, produces a tagged stream holding the header (via `ieee802_11.signal_field().formatter()`). This header is converted from bytes to modulation symbols and, as before, passed to a `Tagged Stream Mux` whose length tag is named `packet_len`.

## Tagged Stream Mux

This block merges multiple tagged streams into a single continuous output stream. It accepts N input streams, each marked with packet boundaries via length tags. The block outputs packets sequentially and generates a new length tag representing the sum of the input lengths. Because the original per-stream length tags are no longer meaningful after merging, they are removed. All other metadata tags are propagated unchanged and remain associated with their corresponding items.

In scenarios where a tag must remain on the first item of the output packet, the block supports designating one input port whose head-position tags should be preserved. The constructor parameters configure the block, including the `itemsize` (bytes per item) and the `length tag name` (packet_len), ensuring consistent packet boundary information in the combined stream.


## Reference

[1] B. Bloessl, M. Segata, C. Sommer, and F. Dressler, “An IEEE 802.11a/g/p OFDM receiver for GNU radio,” in Proceedings of the Second Workshop on Software Radio Implementation Forum, 2013, pp. 9–16. doi: 10.1145/2491246.2491248. 

[2] B. Bloessl, M. Segata, C. Sommer and F. Dressler, "Towards an Open Source IEEE 802.11p stack: A full SDR-based transceiver in GNU Radio," 2013 IEEE Vehicular Networking Conference, Boston, MA, USA, 2013, pp. 143-149, doi: 10.1109/VNC.2013.6737601.

[3] J. Shi and OpenOFDM Project Contributors, "OpenOFDM: Synthesizable, Modular Verilog Implementation of 802.11 OFDM Decoder." Accessed: Dec. 4, 2025. [Online]. Available: https://openofdm.readthedocs.io/en/latest/overview.html

[4] GNU Radio, Accessed: Dec. 4, 2025. [Online]. Available: https://wiki.gnuradio.org/index.php/Tutorials

[5] "IEEE Standard for Information technology--Telecommunications and information exchange between systems Local and metropolitan area networks--Specific requirements Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," in IEEE Std 802.11-2012 (Revision of IEEE Std 802.11-2007), pp.1-2793, 29 March 2012, doi: 10.1109/IEEESTD.2012.6178212.

