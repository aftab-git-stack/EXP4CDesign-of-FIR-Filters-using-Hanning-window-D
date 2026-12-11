# EXP4CDesign-of-FIR-Filters-using-Hanning-window-
# EXP 4c: DESIGN OF FIR DIGITAL FILTERS USING HANNING WINDOW

## AIM

To design and analyze FIR digital filters using the Hanning Window method in Scilab and obtain the frequency responses of Low Pass, High Pass, Band Pass and Band Stop filters.

## SOFTWARE REQUIRED

- Scilab 6.1.1
- Computer or Laptop

## THEORY

A Finite Impulse Response (FIR) filter is a digital filter whose impulse response has a finite duration.

The Hanning Window, also known as the Hann Window, is a windowing technique used in FIR digital filter design. It reduces spectral leakage and provides better side-lobe attenuation than the Rectangular Window.

The Hanning Window is mathematically represented as:

\[
w(n)=0.5-0.5\cos\left(\frac{2\pi n}{N-1}\right)
\]

Where:

- \(w(n)\) = Hanning Window function
- \(N\) = Window length
- \(n\) = Sample index

The FIR filter impulse response is:

\[
h(n)=h_d(n)\times w(n)
\]

Where:

- \(h(n)\) = Actual impulse response
- \(h_d(n)\) = Ideal impulse response
- \(w(n)\) = Hanning Window

## TYPES OF FIR FILTERS

1. **Low Pass Filter (LPF):** Allows low-frequency signals and attenuates high-frequency signals.
2. **High Pass Filter (HPF):** Allows high-frequency signals and attenuates low-frequency signals.
3. **Band Pass Filter (BPF):** Allows signals within a specified frequency range.
4. **Band Stop Filter (BSF):** Rejects signals within a specified frequency range.

## DESIGN SPECIFICATIONS

| Parameter | Value |
|---|---|
| Filter type | FIR |
| Window type | Hanning |
| Filter order parameter (N) | 21 |
| Sampling frequency | 1000 Hz |
| LPF cut-off frequency | 100 Hz |
| HPF cut-off frequency | 100 Hz |
| BPF lower cut-off | 100 Hz |
| BPF upper cut-off | 300 Hz |
| BSF lower cut-off | 100 Hz |
| BSF upper cut-off | 300 Hz |

## PROGRAM 1: LOW PASS FIR FILTER (LPF)

```scilab
clc;
clear;
close;

// FIR LOW PASS FILTER USING HANNING WINDOW

N = 21;
Fs = 1000;
Fc = 100;

Wn = Fc/(Fs/2);

h = wfir("lp",N,Wn,"re",[0 0]);
win = window("hn",N)';
h = h .* win;

disp("LPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Low Pass Filter - Hanning Window");
xgrid();
```

## PROGRAM 2: HIGH PASS FIR FILTER (HPF)

```scilab
clc;
clear;
close;

// FIR HIGH PASS FILTER USING HANNING WINDOW

N = 21;
Fs = 1000;
Fc = 100;

Wn = Fc/(Fs/2);

h = wfir("hp",N,Wn,"re",[0 0]);
win = window("hn",N)';
h = h .* win;

disp("HPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR High Pass Filter - Hanning Window");
xgrid();
```

## PROGRAM 3: BAND PASS FIR FILTER (BPF)

```scilab
clc;
clear;
close;

// FIR BAND PASS FILTER USING HANNING WINDOW

N = 21;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/(Fs/2) Fc2/(Fs/2)];

h = wfir("bp",N,Wn,"re",[0 0]);
win = window("hn",N)';
h = h .* win;

disp("BPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Band Pass Filter - Hanning Window");
xgrid();
```

## PROGRAM 4: BAND STOP FIR FILTER (BSF)

```scilab
clc;
clear;
close;

// FIR BAND STOP FILTER USING HANNING WINDOW

N = 21;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/(Fs/2) Fc2/(Fs/2)];

h = wfir("sb",N,Wn,"re",[0 0]);
win = window("hn",N)';
h = h .* win;

disp("BSF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Band Stop Filter - Hanning Window");
xgrid();
```

## EXPECTED OUTPUTS

| Filter | Expected frequency response |
|---|---|
| LPF | Passes frequencies below 100 Hz |
<img width="1535" height="802" alt="image" src="https://github.com/user-attachments/assets/684e267e-6dca-4647-9c8e-04121e90fae8" />

| HPF | Passes frequencies above 100 Hz |
<img width="1533" height="801" alt="image" src="https://github.com/user-attachments/assets/a6219a39-bc18-4e1c-ad16-186c4877059b" />


| BPF | Passes frequencies between 100 Hz and 300 Hz |
<img width="1526" height="805" alt="image" src="https://github.com/user-attachments/assets/e7b9fbbf-9840-4a45-8105-603492850880" />

| BSF | Rejects frequencies between 100 Hz and 300 Hz |
<img width="1535" height="805" alt="image" src="https://github.com/user-attachments/assets/210993df-229e-458a-8f96-90c45fe69250" />


The Scilab output displays the filter coefficients and the magnitude response in decibels.

## ADVANTAGES

- Reduces spectral leakage.
- Provides better side-lobe attenuation than the Rectangular Window.
- Produces a smoother frequency response.
- Linear phase response can be achieved using symmetric coefficients.
- Suitable for digital signal processing applications.

## DISADVANTAGES

- Wider transition band than some other window functions.
- Requires more filter coefficients for sharper frequency separation.
- Does not provide a perfectly sharp cut-off frequency.

## RESULT

Thus, FIR digital Low Pass, High Pass, Band Pass and Band Stop filters were designed using the Hanning Window method in Scilab, and their frequency responses were obtained successfully.

