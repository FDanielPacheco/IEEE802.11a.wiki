The previous blocks in the GRC flowgraph served to detect an incoming frame, correct it for hardware effect at the receiver, and synchronize the OFDM time symbol with the input of the FFT block. 

During transmission of the signal, each subcarrier can be affected by different amplitude and phase shifts. The resulting symbol constellation
will be rotated and the symbols received might cross over  decision boundaries, affecting the subsequent demodulation process. 

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/gr_decode.png" alt="inputwaveform" width="1200" height="auto"   />
 
Fig. 1. GRC block diagram for symbol equalization and frame decoding

The WiFi Frame Equalizer block performs several tasks. First, it carries out OFDM equalization: the receiver estimates the channel response using the pilot subcarriers, whose transmitted values are known in advance. Because these pilots have constant amplitude, the equalizer assumes BPSK or QPSK-style pilot constellations. Using this channel estimate, the receiver then corrects (equalizes) all subsequent OFDM data symbols.

After the FFT stage, the receiver obtains a set of complex samples representing the in-phase (I) and quadrature (Q) components of the symbol constellation. Unlike the earlier OFDM waveform, which existed in the time domain, these complex samples are now in the frequency domain—one sample per subcarrier.

Pilot subcarriers are used here as reference points: by comparing the received pilot values to their known transmitted values, the receiver can determine how the channel has distorted the signal (e.g., attenuation, phase rotation, or frequency offset). This information is then applied to equalize the data subcarriers.

The equalization procedure is explained next. 

First the channel gain $H$ is estimated using the two Long Training Sequences (LTS) as in the following expression 

``` math
     H[i] = \frac{1}{2} \Big(L_1[i] + L_2[i]\Big) \, L[i] \, : \, i \in [-26, 26],
```

where  $L_1$ and $L_2$ refer to the two LTS. Then each subcarrier $i$ is scaled by the factor $ \frac{1}{H[i]}$ resulting in:

``` math
     Y[i] = \frac{X[i]}{H[i]}  : \, i \in [-26, 26],
```
effectively compensating for the channel gain.


## GRC - Equalization 

The equalization procedure after the FFT has a dramatic effect on the received constellations. Two illustrative examples are shown next.

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/OutputPDU_LS_and_FO.jpg" alt="inputwaveform" width="900" height="auto"  />

Fig. 2.GRC 16-QAM plot of the received signal affected by local oscilattor mismatch with least square (LS) channel parameter estimate

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/OutputPDU_CombF_FO.jpg" alt="inputwaveform" width="900" height="auto"  />

Fig. 3. GRC 16-QAM plot of the received signal affected by local oscilattor mismatch with Comb filter channel parameter estimate

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/OutputPDU_LMS_and_FO.jpg" alt="inputwaveform" width="900" height="auto" />

Fig. 4. GRC 16-QAM plot of the received signal affected by local oscilattor mismatch with least mean square (LMS) channel parameter estimate


In Fig. 2 the equalization was performed using least squares (LS) estimate. It can be seen that the resulting constellation as a circular shape, a direct effect from the imperfect phase estimation and amplitude shift. On Fig. 3. the same OFDM symbols were estimated via the comb filter, resulting in a clear 
difference in the constellation shape. Here the overlapping of the received symbols is considerably less than in Fig. 2. In Fig. 4 the differnce is even greater than in Fig. 2 and Fig. 3. Here the received symbols do not overlap decision boundaries, thus facilitating the decection process and resulting in a more efficient communications link.

After the symbol constellation has been received and equalized in magnitude and phase we must extract the bit values from the constellations symbols.
This stage is done in four main parts : demodulation, deinterleaving, convulotional decoding and descrambling.
The GNU radio block the performs this operations is represented below:


## Demodulation

 This stage maps the output samples of the FFT, corresponding to points in the IQ plane, into bits as shown in the figure below.

<img src="https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/Demodulation.jpg" alt="inputwaveform" width="500" height="auto" />

Fig 5. Symbol constellation for BPSK (up left), QPSK (down left) and 16-QAM (right)

The equalizaed FFT output symbols, corresponding to 48  data subcarriers are demodulated per OFDM symbol. each symbols represents from 1 up to 6 bits depending on the modulation type. Each symbol get converted to bits using a nearest neighbour decision.

```c
gr_complex pilot[4];

if(n < 2) {
  pilot[0] =  in[11];
  pilot[1] = -in[25];
  pilot[2] =  in[39];
  pilot[3] =  in[53];
} else {
  gr_complex p = POLARITY[(n - 2) % 127];
  pilot[0] = in[11] *  p;
  pilot[1] = in[25] *  p;
  pilot[2] = in[39] *  p;
  pilot[3] = in[53] * -p;
}

gr_complex avg = (pilot[0] + pilot[1] + pilot[2] + pilot[3]) / gr_complex(4, 0);

for(int i = 0; i < 64; i++) {
  gr_complex H;
  if(i <= 11)
    H = gr_complex((11-i) / 11.0, 0) * avg      + gr_complex( i     / 11.0, 0) * pilot[0];
  else 
  if(i <= 25)
    H = gr_complex((25-i) / 14.0, 0) * pilot[0] + gr_complex((i-11) / 14.0, 0) * pilot[1];
  else 
  if(i <= 39)
    H = gr_complex((39-i) / 14.0, 0) * pilot[1] + gr_complex((i-25) / 14.0, 0) * pilot[2];
  else  
  if(i <= 53)
    H = gr_complex((53-i) / 14.0, 0) * pilot[2] + gr_complex((i-39) / 14.0, 0) * pilot[3];
  else
  H = gr_complex((64-i) / 11.0, 0) * pilot[3] + gr_complex((i-53) / 11.0, 0) * avg;

if(n == 0) 
  d_H[i] = H;
else
  d_H[i] = gr_complex(1-alpha, 0) * d_H[i] + gr_complex(alpha, 0) * H;

int c = 0;
for(int i = 0; i < 64; i++) {
  if( (i == 11) || (i == 25) || (i == 32) || (i == 39) || (i == 53) || (i < 6) || ( i > 58))
    continue; 
  else {
    symbols[c] = in[i] / d_H[i];
    bits[c] = mod->decision_maker(&symbols[c]);
    c++;  
  }
}
```

List 1. Code snippet from the `Wifi Frame Equalizer` choses and applies the demodulation according to the user specification [_comb.cc_](https://github.com/bastibl/gr-ieee802-11/blob/maint-3.7/lib/equalizer/comb.cc).


## Deinterleaving
To prevent the effect of burst errors, which tend to affect bits in close proximity, the data bits are interleaved at the transmitter.
This process must be reversed at the receiver side in order to recover the bits in their intended order. 

The interleaving procedure is illustrated next:

Each symbol is color coded and containes exactly four bits.

<img width="611" height="46" alt="image" src="https://github.com/user-attachments/assets/1f71c71a-b712-455a-a113-e70cb0bb02e0" />

Fig 6. Data sequence before interleaving

<img width="617" height="52" alt="image" src="https://github.com/user-attachments/assets/11cbd80f-3442-4750-af6c-4c54ba1942e5" />

Fig 7. Data sequence received and with burst errors

<img width="627" height="52" alt="image" src="https://github.com/user-attachments/assets/5de781d4-5309-4e3d-918a-12530ff7631a" />

Fig 8. Data sequence after deinterleaving

It can be seen that the received sequence, before deinterleaving, as sequence of bits which were corrupted during transmission. 

After deinterleaving the each symbol as exactly one corrupted bit, this facilitates the error correction procedure, at the transmitter making
the need for retransmission less critical.

## Convolutional Decoding

The deinterleaved bit sequence is sent to the Viterbi decoder, which uses soft bits derived from the received constellation points, to decode the convolutional code and recover the most likely original bit sequence sent at the transmitter.

## Descrambling

At the transmitter side scrambling randomizes the bitstream using a pseudo random sequence generated by a linear feedback shift register
(LSFR). This process is necessary to avoid long runs of 0s and  1s which affect clock recovery. 
Descrambling applies the same sequence to recover the original data. Because the first 7 decoded bits of the service field are equal 
to the scramblers initial state then the original sequence can be reliably recovered.

## References 

[1] J. Shi and OpenOFDM Project Contributors, "OpenOFDM: Synthesizable, Modular Verilog Implementation of 802.11 OFDM Decoder." Accessed: Dec. 4, 2025. [Online]. Available: https://openofdm.readthedocs.io/en/latest/overview.html

[2] B. Bloessl, M. Segata, C. Sommer, and F. Dressler, “An IEEE 802.11a/g/p OFDM receiver for GNU radio,” in Proceedings of the Second Workshop on Software Radio Implementation Forum, 2013, pp. 9–16. doi: 10.1145/2491246.2491248.
