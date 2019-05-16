The OFDMModulator object modulates using the orthogonal frequency division modulation method. The output is a baseband representation of the modulated signal.
Orthogonal frequency division modulation (OFDM) divides a high-rate transmit data stream into N lower-rate streams, each of which has a symbol duration larger than the channel delay spread. This serves to mitigate intersymbol interference (ISI). The individual substreams are sent over N parallel subchannels which are orthogonal to each other. Through the use of an inverse fast Fourier transform (IFFT), OFDM can be transmitted using a single radio. Specifically, the OFDM Modulator System object modulates an input signal using orthogonal frequency division modulation. The output is a baseband representation of the modulated signal:

![](https://github.com/Aviya-B/Final-Project/blob/master/pic/1.png)

where {Xk} are data symbols, N is the number of subcarriers, and T is the OFDM symbol time. The subcarrier spacing of Δf = 1/T makes them orthogonal over each symbol period. This is expressed as:

![](https://github.com/Aviya-B/Final-Project/blob/master/pic/2.png)

The data symbols, Xk, are usually complex and can be from any modulation alphabet, e.g., QPSK, 16-QAM, or 64-QAM.

The figure shows an OFDM modulator. It consists of a bank of N complex modulators, where each corresponds to one OFDM subcarrier.


![](https://github.com/Aviya-B/Final-Project/blob/master/pic/3.png)