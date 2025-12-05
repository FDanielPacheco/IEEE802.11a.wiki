-After the symbol constellation has been received and equalized in magnitude and phase we must extract the bit values from the constellations symbols.
This stage is done in four main parts : demodulation, deinterleaving, convulotional decoding and descrambling.

## Demodulation
This stage maps the output samples of the FFT into points in the IQ plane corresponding to the 48 data subcarriers per OFDM symbol.

<img width="675" height="300" alt="image" src="https://github.com/user-attachments/assets/72259226-ec50-445a-8cb8-b0ef9812d198" />

Fig 1 Symbol constellation for BPSK (up left), QPSK (down left) and 16-QAM (right)

