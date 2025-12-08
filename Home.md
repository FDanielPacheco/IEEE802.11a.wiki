### Wiki of IEEE 802.11a OFDM receiver based on GNURadio

This Wiki provides an overview of each signal processing block 
used in the GNU Radio module implemented in this repository. It 
also includes a brief theoretical background on the OFDM technique
used in the IEEE 802.11a standard.

[Week 1]
- [Brief overview of OFDM](Brief-overview-of-OFDM)
  - [Real-Life Problems Solved](Brief-overview-of-OFDM#real-life-problems-solved)
  - [Why OFDM Is an Effective Solution](Brief-overview-of-OFDM#why-ofdm-is-an-effective-solution)
  - [OFDM Waveform](Brief-overview-of-OFDM#ofdm-waveform)
  - [IEEE 802.11a/g OFDM Technical Specifications](Brief-overview-of-OFDM#ieee-80211-ofdm-technical-specifications)
- [GNU Radio Basic Concepts](GNU-Radio-Basic-Concepts)
  - [GNU Radio Software Layers](GNU-Radio-Basic-Concepts#GNU-Radio-Software-Layers)
  - [Block Structure and the Scheduler](GNU-Radio-Basic-Concepts#Block-Structure-and-the-Scheduler)
  - [VOLK](GNU-Radio-Basic-Concepts#Vector-Optimized-Library-of-Kernels)
  - [Message Passing and Metadata](GNU-Radio-Basic-Concepts#Message-Passing-and-Metadata)

[Week 2/3/4]
- [Frame Detection](Frame-Detection)
  - [Autocorrelation](Frame-Detection#autocorrelation)
  - [Matched Filtering](Frame-Detection#matched-filtering)
  - [GRC Implementation - Autocorrelator](Frame-Detection#grc-implementation---autocorrelator)
  - [Frequency Offset Correction](Frame-Detection#matched-filtering)
  - [GRC Implementation - Synchronization with STS and LTS](Frame-Detection#grc-implementation---synchronization-with-sts-and-lts)

[Week 4/5/6]
- [Frame Decoding](Frame-Decoding)
  - [WiFi Frame Equalizer Block](Frame-Decoding#wifi-frame-equalizer-block)
  - [Demodulation](Frame-Decoding#demodulation)
  - [Deinterleaving](Frame-Decoding#deinterleaving)
  - [Convolutional Decoding](Frame-Decoding#convolutional-decoding)
  - [Descrambling](Frame-Decoding#descrambling)
  - [Frame Fields and OFDM MAC](Frame-Decoding#frame-fields-and-ofdm-mac)
  - [Wireshark](Frame-Decoding#wireshark)

[Week 6]
- [Transmitter - Data Link Layer](Transmitter-Data-Link-Layer)
  - [Message Strobe](Transmitter-Data-Link-Layer#message-strobe)
  - [WiFi MAC](Transmitter-Data-Link-Layer#wifi-mac)
  - [WiFi Mapper](Transmitter-Data-Link-Layer#wifi-mapper)
  - [Tagged Stream Mux](Transmitter-Data-Link-Layer#tagged-stream-mux)
- [Transmitter - Physical Layer](Transmitter-Physical-Layer)
  - [OFDM Carrier Allocator](Transmitter-Physical-Layer#ofdm-carrier-allocator)
  - [OFDM Cyclic Prefixer](Transmitter-Physical-Layer#ofdm-cyclic-prefixer)
- [Channel](Channel)