## Frame Detection

In practical OFDM systems, accurate frame detection is essential to correctly identify 
the start of each OFDM symbol before demodulation. Due to channel impairments such as 
multipath propagation, frequency offset, and additive noise, the receiver must employ 
robust synchronization techniques to recover symbol timing and carrier frequency.

The objective of frame detection is to determine the beginning of an OFDM frame 
within a continuous stream of received samples. Incorrect detection leads to loss 
of orthogonality between subcarriers, ICI, and degraded demodulation performance.

Typically, frame detection is performed in two steps:
- Coarse timing estimation: Detecting the approximate start of the OFDM frame.
- Fine timing and frequency estimation: Refining synchronization using known preamble 
symbols or pilot subcarriers.

Several techniques exist for coarse detection, the most common being 
_matched filtering_ and _autocorrelation-based_ methods, both leveraging 
the known structure of the transmitted preamble.

### Matched Filtering Method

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
The time instant $\hat{n_0}$ that maximizes $| \Re_{rx}[n] |$ corresponds to the estimated start of the frame:

```math
    \hat{n}_0 = \arg \max_n \mid y[n] \, \mid
```

Matched filtering offers high detection accuracy and good noise resilience, but 
its computational complexity increases linearly with the preamble length. It is 
particularly effective when the transmitted preamble has good autocorrelation 
properties (e.g., Zadoff–Chu or m-sequences).

### Autocorrelation-Based Method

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

This approach is computationally simpler than matched filtering and more robust 
to carrier frequency offset (CFO), making it popular in practical systems such as 
IEEE 802.11 and DVB-T.

### Comparison and Practical Considerations

Matched filtering provides the highest theoretical detection sensitivity under 
AWGN conditions, but requires precise knowledge of the transmitted preamble 
and higher computational effort.

Autocorrelation methods, on the other hand, are simpler and effective when 
the preamble includes periodic structures. However, they can exhibit increased 
false-alarm probability in low SNR or in channels with strong multipath.

In practice, modern OFDM systems often combine both methods:
- Autocorrelation is used for coarse timing and frequency offset estimation.
- Matched filtering refines the synchronization using known preamble or 
pilot sequences for fine timing.

This hybrid approach achieves a balance between robustness and computational efficiency.

### Frequency Offset Correction
