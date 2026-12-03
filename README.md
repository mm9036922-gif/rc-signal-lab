# RC Signal Lab

**A browser-based lab that combines a function generator, passive RC filters and an FFT spectrum analyzer in one project.**

**Live demo:** https://mm9036922-gif.github.io/rc-signal-lab/

Electronic Circuits 3 project, Thebes Academy, academic year 2026 / 2027.
Course doctor: Dr. Sayed Soliman. Project by **Mustafa Mahmoud Salah**.

![RC Signal Lab: a 1.585 kHz sine wave through an RC low-pass filter](docs/01-sine-lowpass.svg)

## What it is

RC Signal Lab models a small bench setup in a single web page. You generate a signal, pass it through a filter built only from resistors and capacitors, and see the result in the time domain, on a Bode plot and as a frequency spectrum. All the numbers come from the real component values you type in, so you can see how R and C change the cutoff frequency and the shape of the output.

It is plain HTML, CSS and JavaScript. It draws on the HTML Canvas and uses no libraries, no build step and no network access, so it works offline in any modern browser.

## Three modules, one project

| Module | What it does |
| --- | --- |
| **1. Function generator** | Sine, square, triangle and sawtooth waves. Frequency from 1 Hz to 100 kHz (log slider), amplitude 0.1 to 10 V, DC offset, and duty cycle for the square wave. A "Play filtered sound" button plays the output at a safe volume between 20 Hz and 20 kHz. |
| **2. RC filters** | Low-pass, high-pass and band-pass (RC high-pass followed by an RC low-pass, with loading included), plus bypass. R and C are set in Ω to MΩ and pF to µF. The page shows the cutoff or centre frequency, time constant, bandwidth, quality factor, gain, phase, and a circuit diagram. Oscilloscope view of input and output, and a Bode plot (magnitude and phase) from 1 Hz to 1 MHz with the generator frequency marked. |
| **3. Spectrum analyzer (FFT)** | Radix-2 FFT of 16384 samples with a Hann or rectangular window. Log or linear frequency axis, dBV or volts. It shows the spectrum before and after the filter, with harmonic, bin width and sample rate readouts. |

The three parts are connected. The generator feeds the filter, the filter output feeds the oscilloscope, and both signals feed the analyzer.

## Screenshots

| Square wave, low-pass | Square wave, high-pass |
| --- | --- |
| ![Square wave through the low-pass filter](docs/02-square-lowpass.svg) | ![Square wave through the high-pass filter](docs/03-square-highpass.svg) |

| Triangle wave, band-pass |
| --- |
| ![Triangle wave through the band-pass filter](docs/04-triangle-bandpass.svg) |

## Formulas used

For a sinusoid of angular frequency $\omega = 2\pi f$, a resistor has impedance $R$ and a capacitor has impedance $\frac{1}{j\omega C}$.

**Low-pass**

$$H(j\omega)=\frac{1}{1+j\omega RC},\qquad f_c=\frac{1}{2\pi RC},\qquad \tau = RC$$

**High-pass**

$$H(j\omega)=\frac{j\omega RC}{1+j\omega RC},\qquad f_c=\frac{1}{2\pi RC}$$

**Band-pass** (RC high-pass followed by RC low-pass, second stage loads the first)

$$H(s)=\frac{sR_1C_1}{1+s\,(R_1C_1+R_1C_2+R_2C_2)+s^2R_1C_1R_2C_2},\qquad s=j\omega$$

**Gain and phase**

$$|H|_{\mathrm{dB}}=20\log_{10}|H|,\qquad \varphi=\arg H(j\omega)$$

At $f_c$ a first-order filter has a gain of $\frac{1}{\sqrt 2}$ ($-3$ dB) and a phase of $\mp 45^\circ$, and the slope is 20 dB per decade.

**Fourier series of the test waves** (peak amplitude $A$)

| Wave | Harmonics | Amplitude of harmonic $n$ |
| --- | --- | --- |
| Sine | $n=1$ only | $A$ |
| Square | odd $n$ | $\frac{4A}{n\pi}$ |
| Triangle | odd $n$ | $\frac{8A}{n^2\pi^2}$ |
| Sawtooth | all $n$ | $\frac{2A}{n\pi}$ |

**FFT**

$$A_k=\frac{2\,|X[k]|}{N\,g_c},\qquad \Delta f=\frac{f_s}{N},\qquad w[i]=0.5-0.5\cos\!\left(\frac{2\pi i}{N}\right)$$

Here $N=16384$, $g_c$ is the coherent gain of the window and $f_s$ is the sample rate. The filtered signal is computed by multiplying each FFT bin by $H(j2\pi f)$ and applying an inverse FFT, so the oscilloscope shows the steady-state response.

## How to run

**Online:** open https://mm9036922-gif.github.io/rc-signal-lab/

**Locally:**

1. Download or clone this repository.
2. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).

```bash
git clone https://github.com/mm9036922-gif/rc-signal-lab.git
cd rc-signal-lab
# then open index.html in your browser
```

No install and no server are needed.

## Verification

- Cutoff frequency: the program reports $-3$ dB and $\pm 45^\circ$ at $f_c$, as the formulas predict.
- Band-pass: the closed-form transfer function was checked against a direct impedance calculation of the RC ladder at several frequencies and matched to machine precision.
- Spectrum: a 2 V sine shows a single peak of 2.000 V at the generator frequency. Square and triangle waves show only odd harmonics with the expected $1/n$ and $1/n^2$ trends.

## Project structure

```
index.html   the whole application (HTML, CSS and JavaScript)
docs/        screenshots used in this README
```

## Author

**Mustafa Mahmoud Salah**
Electronic Circuits 3, Thebes Academy, 2026 / 2027
