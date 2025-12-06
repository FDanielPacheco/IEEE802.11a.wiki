### Wiki of IEEE 802.11a OFDM receiver based on GNURadio

This Wiki provides an overview of each signal processing block 
used in the GNU Radio module implemented in this repository. It 
also includes a brief theoretical background on the OFDM technique
used in the IEEE 802.11a standard.

[Week1]
- [Brief overview of OFDM](Brief-overview-of-OFDM)
  - [Real-Life Problems Solved](Brief-overview-of-OFDM#real-life-problems-solved)
  - [Why OFDM Is an Effective Solution](Brief-overview-of-OFDM#why-ofdm-is-an-effective-solution)
  - [OFDM Waveform](Brief-overview-of-OFDM#ofdm-waveform)
- [GNU Radio Basic Concepts](GNU-Radio-Basic-Concepts)
  - [GNU Radio Software Layers](GNU-Radio-Basic-Concepts#GNU-Radio-Software-Layers)
  - [Block Structure and the Scheduler](GNU-Radio-Basic-Concepts#Block-Structure-and-the-Scheduler)
  - [VOLK](GNU-Radio-Basic-Concepts#Vector-Optimized-Library-of-Kernels)
  - [Message Passing and Metadata](GNU-Radio-Basic-Concepts#Message-Passing-and-Metadata)

[Week2]
- [Frame Detection](Frame-Detection)
  - [Autocorrelation](Frame-Detection#autocorrelation)
  - [Matched Filtering](Frame-Detection#matched-filtering)

[Week3]
  - [Frequency Offset Correction](Frame-Detection#matched-filtering)
 

[Week4]
- [Frame Decoding](Frame-Decoding)
  - [Symbol Equalization](Frame-Decoding#symbol-equalization)
  - [Demodulation](Frame-Decoding#demodulation)

[Week5]
  - [Deinterleaving](Frame-Decoding#deinterleaving)
  - [Convolutional Decoding](Frame-Decoding#convolutional-decoding)

[Week6]
  - [Descrambling](Frame-Decoding#descrambling)
