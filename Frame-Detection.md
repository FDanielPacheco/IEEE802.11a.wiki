In practical OFDM systems, accurate frame detection is essential to correctly identify 
the start of each OFDM symbol before applying FFT and demodulation. Due to channel 
impairments such as multipath propagation, Sampling Frequency Offset (SFO) between 
the receiver and transmitter and noise, the receiver must employ robust synchronization 
techniques to recover symbol timing and carrier frequency.

The objective of frame detection is to determine the beginning of an OFDM frame 
within a continuous stream of received samples. Incorrect detection leads to loss 
of orthogonality between subcarriers, ICI, and degraded demodulation performance.

Typically, frame detection is performed in two steps:
- Coarse timing estimation: Detecting the approximate start of the OFDM frame.
- Fine timing and frequency estimation: Refining synchronization using known preamble 
symbols and/or pilot subcarriers.

Several techniques exist for coarse detection, the most common being 
_matched filtering_ and _autocorrelation-based_ methods, both leveraging 
the known structure of the transmitted preamble.

![inputwaveform](https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/inputwaveform.jpg)

Fig. 1. In-Phase of Short Preamble of IEEE 802.11a/g, only the relative amplitude is important. 

## Matched Filtering Method

Matched filtering is an optimal detection technique in the presence of 
Additive White Gaussian Noise (AWGN). The received signal $r(t)$ is correlated 
with a known reference signal $x(t)$, typically corresponding to the preamble or 
training symbol used at the transmitter.
The matched filter output $\Re_{rx}(\tau)$ is given by:

```math
    \Re_{rx}(\tau) = r(\tau) \, * \, x^* (- \tau) = \int_{-\infty}^{+\infty} \, dt \, r(t) \, x^*(t - \tau)
```
  
In discrete-time, this becomes a convolution:

```math
    \Re_{rx}[n] = \sum_{k=0}^{L-1} r[k] \, x^*[k - n]
```

Where $L$ is the length of the preamble sequence.  
The time instant $\hat{n_0}$ that maximizes $| \Re_{rx}[n] |$ corresponds to the
estimated start of the frame:

```math
    \hat{n}_0 = \arg \max_n \mid y[n] \, \mid
```

Matched filtering offers high detection accuracy and good noise resilience, but 
its computational complexity increases with the preamble length. It is particularly
effective when the transmitted preamble has good autocorrelation properties.

## Autocorrelation-Based Method

Autocorrelation-based detection exploits the repetitive structure present in 
many OFDM preambles. Instead of correlating the received signal with a known 
reference, the method measures the similarity between successive signal segments 
within the same received sequence.

Let $r[n]$ be the received baseband samples, and $L$ the length of one repeated 
preamble segment. The autocorrelation function $\Re_{r}[n]$ can be expressed as:

```math
    \Re_{r}[n] = \sum_{k=0}^{L-1} r[n+k] \, r^*[n+k+L]
```

A normalized detection metric can then be defined as:

```math
    M[n] = \, \mid \Re_{r}[n] \mid ^2 \Bigg( \sum_{k=0}^{L-1} \mid r[n+k+L] \mid ^2 \Bigg)^{-2}
```

When the received signal aligns with the repeated preamble, $M[n]$ exhibits a 
strong peak, indicating the potential start of the OFDM frame.

This approach is computationally simpler than matched filtering and tolerant to 
Carrier Frequency Offset (CFO), because both repeated segments experience the 
same phase rotation. Making it popular in practical systems such as 
IEEE802.11 and DVB-T.

## Comparison and Practical Considerations

Matched filtering provides the highest theoretical detection sensitivity under 
AWGN conditions, but requires precise knowledge of the transmitted preamble 
and higher computational effort.

Autocorrelation methods, on the other hand, are simpler and effective when 
the preamble includes periodic structures. However, they can exhibit increased 
false-alarm probability in low SNR or in channels with strong multipath or there 
is a very low input signal if not previously filtered.

In practice, modern OFDM systems often combine both methods:
- Autocorrelation is used for coarse timing and frequency offset estimation.
- Matched filtering refines the synchronization using known preamble or 
pilot sequences for fine timing.

This hybrid approach achieves a balance between robustness and computational efficiency.

## GRC Implementation

Here is the improved version **fully in Markdown**, ready to paste into GitHub.

---

## GRC Implementation

The autocorrelator implemented in the IEEE 802.11a/g receiver is responsible for detecting the start of a packet by exploiting the repeated structure of the STF, shown in Fig. 1 of this section. The correlator computes a moving average of the conjugate of the input signal with a delayed version of itself. The two key parameters are:

* Autocorrelation window ( $N_{\text{win}}$ )
* Power (energy) window ( $N_{\text{pw}}$ ) for normalization

Both windows are implemented as multiples of the 16-sample STF periodicity.

Fig. 2 shows the block-level implementation. Although these windows could theoretically be equal in an ideal channel, real systems must handle fading, noise, and overlapping packets. Using a separate power window stabilizes the normalization term and ensures that the autocorrelation output remains reliably bounded between 0 and 1, even under interference.

![autocorrelator](https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/gr_autocorrelator.png)

Fig. 2. GRC implementation of the autocorrelator. The top branch computes the autocorrelation; the bottom branch computes the signal power for normalization.

The normalized autocorrelation output is visualized using a Time Sink (Fig. 3). The autocorrelation values (black trace) remain within ($[0,1]$). The delayed input waveform (red trace) is amplitude-scaled and vertically shifted strictly for visualization, and therefore its vertical axis has no absolute meaning. The center red line is a plotting artifact.

![autocorrelator\_out](https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/autocorrelation%2Bwaveform.jpg)

Fig. 3. Autocorrelation output (top) and delayed input waveform (bottom), delayed by 16 samples corresponding to the STF periodicity.

This output confirms that the STF spans 8 µs and that the autocorrelator correctly identifies its repeated structure. In a basic packet-detection strategy, the following block (e.g., `WiFi Short Sync`) would:

1. Check if the autocorrelation exceeds a threshold (e.g., 0.7).
2. Count how many consecutive samples remain above this threshold.
3. If the count exceeds another threshold (e.g., 20 samples), insert a stream tag marking the start of a packet.

![autocorrelator\_comp](https://github.com/FDanielPacheco/IEEE802.11a/blob/main/assets/autocorrelator_comparsion.png)

Fig. 4. Autocorrelation comparison for different ( $N_{\text{win}}$ ) values under two SNR conditions, generated using the Channel Model block.

Fig. 4 illustrates the effect of window size and SNR on the autocorrelation. At low SNR, noise reduces the similarity between repeated STF sequences, lowering the correlation peaks. When the window size is minimal, equal to a single 16-sample STF, each repetition accumulates different noise, making each segment slightly unique and reducing the correlation value.

Increasing the window size averages across multiple STF repetitions, producing a more global similarity measure. This suppresses noise variations, stabilizes the correlation output, and significantly improves packet detection robustness under fading or interference.


## Frequency Offset Correction

When the received signal is down converted and sampled, this process introduces a carrier frequency offset (CFO). The CFO must be estimated and corrected to maintain the orthogonality of the OFDM subcarriers. In an OFDM receiver, the CFO estimation is performed in two stages. The first stage uses the short training sequence (STS) of the preamble and provides a coarse frequency estimate.

The STS consists of ten consecutive and identical segments $S_i$, where each segment contains 16 complex samples $x_{i,j}$. Thus,

```math 
   S_i = {x_{i,0},x_{i,1},...,x_{i,15}} \; for \;  i = 0,...,9
```
Because each 16-sample segment is identical, every sample repeats with a period of $N = 16$. When a carrier frequency offset is present, the received samples can be written as:
``` math 
    r[n]=x[n]e^{jωn},
```
where $\omega$ is the discrete-time frequency offset. The phase difference between samples separated by 16 positions is therefore constant and equal to $16\omega$.

This property allows us to estimate the frequency offset by computing the autocorrelation of the received signal with a lag of 16 samples. The estimate is obtained from the phase of the averaged correlation:
```math
   \alpha = arg\Big(\frac{1}{16}\sum_{i=0}^{N - 15}r[n]\overline{r}[n + 16]\Big),
```
where $N$ is the window size over which the correlation is computed, and the overline denotes complex conjugation.

The value $\alpha$ is proportional to the carrier frequency offset and can be used to perform coarse correction before fine estimation using the long training sequence (LTS).
