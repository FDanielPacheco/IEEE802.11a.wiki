The previous blocks in the GRC flowgraph serve to detect an incoming frame, correct it for hardware effects at the receiver, and synchronize the OFDM symbol timing before the input reaches the FFT block. During transmission, each OFDM subcarrier may experience different amplitude and phase distortions caused by multipath fading and the wireless channel. These distortions rotate the symbol constellation, potentially causing symbols to cross decision boundaries, which can degrade subsequent demodulation performance.

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/gr_decode.png" alt="inputwaveform" width="1200" height="auto" />  

Fig. 1. GRC block diagram for symbol equalization and frame decoding.

## WiFi Frame Equalizer Block

The WiFi Frame Equalizer block performs OFDM symbol equalization, among other functions. First, it estimates the channel response using known pilot subcarriers, which have fixed amplitude and phase values. The equalizer assumes BPSK or QPSK-style pilot constellations because these simpler constellations allow reliable channel estimation under typical conditions. Using the estimated channel response, the block corrects all subsequent OFDM data symbols, compensating for amplitude attenuation and phase rotation.

After the FFT stage, the receiver has a set of complex samples representing in-phase (I) and quadrature (Q) components for each subcarrier. These samples are now in the frequency domain, unlike the original time-domain OFDM waveform. Pilot subcarriers serve as reference points, allowing the receiver to measure the channel-induced distortions and apply corrections to the data subcarriers.

The channel gain ($H[i]$) is typically estimated using the two LTS:

```math
H[i] = \frac{1}{2} \left(L_1[i] + L_2[i]\right), \quad i \in [-26, 26]
```

where ($L_1$) and ($L_2$) correspond to the received LTS symbols. Each subcarrier is then scaled by the factor (1 / $H[i]$):

```math
[
Y[i] = \frac{X[i]}{H[i]}, \quad i \in [-26, 26]
]
```

effectively compensating for the channel gain.

### Equalization Effects

The equalization procedure has a dramatic impact on the received symbol constellations. Figures 2–4 illustrate different equalization methods for 16-QAM signals affected by local oscillator mismatch:

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/OutputPDU_LS_and_FO.jpg" alt="inputwaveform" width="900" height="auto" />  

Fig. 2. Least Squares (LS) channel estimate  

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/OutputPDU_CombF_FO.jpg" alt="inputwaveform" width="900" height="auto" />  

Fig. 3. Comb filter channel estimate  

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/OutputPDU_LMS_and_FO.jpg" alt="inputwaveform" width="900" height="auto" />  

Fig. 4. Least Mean Squares (LMS) channel estimate  

In Fig. 2, the LS method produces a roughly circular constellation due to imperfect phase and amplitude correction. Fig. 3, using a comb filter, reduces symbol overlap and improves demodulation. Fig. 4 shows the LMS method, which minimizes symbol crossing over decision boundaries, facilitating more reliable detection and improving communication efficiency.

## Demodulation

After equalization, the receiver extracts bit values from the constellation points in four main steps: demodulation, deinterleaving, convolutional decoding, and descrambling.

Demodulation maps each complex FFT output symbol to a corresponding bit sequence according to the modulation type (BPSK, QPSK, 16-QAM, etc.) using a nearest-neighbor decision algorithm. For IEEE 802.11a, 48 data subcarriers are demodulated per OFDM symbol, and each symbol represents 1–6 bits depending on the modulation.

```c
// Example snippet from Wifi Frame Equalizer (comb.cc)
gr_complex pilot[4];
...
for(int i = 0; i < 64; i++) {
  if( (i == 11) || (i == 25) || (i == 32) || (i == 39) || (i == 53) || (i < 6) || (i > 58))
    continue; 
  else {
    symbols[c] = in[i] / d_H[i];
    bits[c] = mod->decision_maker(&symbols[c]);
    c++;  
  }
}
```

List 1. Pilot-based equalization and demodulation logic from [_comb.cc_](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.7/lib/equalizer/comb.cc).

## Deinterleaving

Deinterleaving reverses the **bit interleaving** performed at the transmitter to mitigate burst errors. At the transmitter, bits are spread across subcarriers to prevent consecutive bit errors from affecting the same convolutional code word. The receiver restores the original order, ensuring that each convolutional codeword contains mostly isolated errors, improving error-correction efficiency.

The deinterleaving process involves two permutations to reverse the transmitter interleaving:

Second permutation reversal:

```math
i = s \, \Big\lfloor \frac{j}{s} \Big\rfloor + \Big( j + \Big\lfloor N_{COL} \, \frac{j}{N_{CBPS}} \Big\rfloor \Big) \, \text{mod} \; s
```

First permutation reversal:

```math
k = \text{N}_{COL} \, i - \Big(\text{N}_{CBPS} - 1\Big) \, \Big\lfloor \frac{i}{\text{N}_{ROW}} \Big\rfloor
```

Here, (NCBPS) is the number of coded bits per OFDM symbol, (NCOL) and (NROW) are interleaver dimensions, and (s) depends on the modulation type. These permutations ensure that bits affected by burst errors are separated before convolutional decoding.

<img src="https://github.com/user-attachments/assets/1f71c71a-b712-455a-a113-e70cb0bb02e0" width="611" />  

Fig. 6. Data sequence before interleaving  

<img src="https://github.com/user-attachments/assets/11cbd80f-3442-4750-af6c-4c54ba1942e5" width="617" />  

Fig. 7. Received sequence with burst errors  

<img src="https://github.com/user-attachments/assets/5de781d4-5309-4e3d-918a-12530ff7631a" width="627" />  

Fig. 8. Data sequence after deinterleaving  

## Convolutional Decoding

The deinterleaved bits are decoded using a Viterbi decoder, which performs maximum-likelihood decoding of the convolutional code. Soft inputs derived from the demodulated symbols improve decoding reliability, allowing recovery of the most likely transmitted bit sequence.

## Descrambling

Scrambling at the transmitter randomizes the bitstream using a pseudo-random sequence from a Linear Feedback Shift Register (LFSR) to avoid long runs of 0s or 1s, which can compromise clock recovery. The receiver applies the same sequence to descramble the data. The initial state of the scrambler can be recovered from the first 7 bits of the Service field, ensuring reliable recovery of the original bitstream.

## Frame Fields and OFDM MAC

The receiver uses fields from the IEEE 802.11 MAC frame, including the Frame Control, Duration, Address fields, and the Signal field, to:

- Identify frame type and purpose
- Determine source and destination addresses
- Obtain frame length and modulation parameters
- Synchronize and configure demodulation

The Signal field is crucial because it carries the modulation type, coding rate, and frame length, encoded with BPSK 1/2 modulation and error correction to ensure predictable and reliable decoding due to is binary property.

## Wireshark 

After OFDM equalization and MAC decoding, the received WiFi frames are parsed using the `WiFi Parse MAC` block. The parsed frames are then sent to the `Wireshark Connector` block, which assembles the packet data into the standard Wireshark format. Finally, the data can be saved to disk through a `File Sink` block, allowing for offline analysis and application of various metrics on previously captured transmissions. This setup enables detailed inspection of frame contents, timing, and protocol behavior, supporting both debugging and performance evaluation of the OFDM receiver.

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/wireshark.png" width="900" height="auto" />

Fig. 9. Wireshark output showing the decoded packets captured by the flowgraph.

## References

[1] J. Shi and OpenOFDM Project Contributors, *OpenOFDM: Synthesizable, Modular Verilog Implementation of 802.11 OFDM Decoder*, Accessed: Dec. 4, 2025. [Online]. Available: [https://openofdm.readthedocs.io/en/latest/overview.html](https://openofdm.readthedocs.io/en/latest/overview.html)

[2] B. Bloessl, M. Segata, C. Sommer, and F. Dressler, “An IEEE 802.11a/g/p OFDM receiver for GNU radio,” *Proc. Second Workshop on Software Radio Implementation Forum*, 2013, pp. 9–16. doi: 10.1145/2491246.2491248
