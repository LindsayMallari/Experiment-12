# Experiment 12: PCM Encoding

## Objectives
- Observe how an analog signal is converted into a **binary bitstream (0s and 1s)** using PCM.
- Study the processes of **sampling, quantisation, and encoding** using the Emona Telecoms-Trainer.
- Identify the relationship between **analog input voltages and their 8-bit PCM codes**.
- Examine **quantisation error** and the role of the **Frame Synchronisation (FS) signal**.

---

## Materials
- Emona Telecomms-Trainer 101 with power supply
- Dual-channel 20 MHz oscilloscope
- Modules: Master Signals, PCM Encoder, Variable DCV, VCO
- Oscilloscope leads and patch cables

---

## Procedure

### Part A: PCM Encoding with a Fixed DC Voltage
1. Set the PCM Encoder to **PCM mode**.
2. Use the **8 kHz digital signal** from the Master Signals module as the clock.
3. Apply **0 V DC** to the PCM Encoder input.
4. Observe the **Frame Synchronisation (FS)** and **clock signals** on the oscilloscope.
5. Display the **PCM data output** and sketch the **10-bit frame waveform**.

### Part B: PCM Encoding with Variable DC Voltage
1. Connect the **Variable DCV module** to the PCM Encoder input.
2. Adjust the DC voltage and observe how the **binary output code changes**.
3. Record the voltage values corresponding to the **maximum, midpoint, and minimum codes**.

### Part C: Quantisation
1. Set the DC voltage near the **midpoint**.
2. Slightly adjust the voltage and observe that the **binary output remains the same until a quantisation threshold is crossed**.

### Part D: PCM Encoding of a Continuous Signal
1. Use the **VCO module** to clock the PCM Encoder.
2. Apply a **sine wave signal** to the encoder input.
3. Observe the **PCM DATA output changing continuously** as the input signal varies.

---

## Results

| Output Code | Input Voltage |
|-------------|--------------|
| 11111111 | +2.50 V |
| 10000000 | 0.00 V |
| 00000000 | −2.50 V |

---

## Key Observations
- A **frame begins at the MSB (bit-7)** and ends at the **LSB (bit-0)**.
- Each bit duration is determined by the **8 kHz clock signal**.
- As the **input voltage increases**, the **binary value also increases**.
- Noise near a quantisation boundary can cause the output code to **toggle between values**.

---

## Learnings
This experiment showed how **Pulse Code Modulation (PCM)** converts analog signals into digital data. The process involves **sampling the signal, assigning it to discrete quantisation levels, and encoding the result as binary numbers**. It also highlighted the presence of **quantisation error**, which can be reduced by increasing the number of quantisation levels.
