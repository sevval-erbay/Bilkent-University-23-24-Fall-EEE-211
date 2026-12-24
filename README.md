# EEE 211 · Analog Electronics

**Şevval Erbay · Bilkent University · Fall 2023**

Over nine labs, I assembled and tested a **TRC-11 AM radio transceiver** operating at 27 MHz. I soldered each stage onto the PCB, checked its behavior against calculations and simulations, and tested the completed radio with a second TRC-11. The two radios communicated over a maximum measured distance of **19.22 m** in the [final range test](Lab%209.pdf).

## How the radio works

**Transmit.** The microphone amplifier boosts the voice signal, which modulates a 27 MHz carrier. A tuned RF amplifier drives the monopole antenna when the push-to-talk switch is pressed.

**Receive.** The mixer combines the incoming 27 MHz signal with a 12 MHz local oscillator. A crystal filter selects the 15 MHz difference frequency. The intermediate-frequency (IF) amplifiers boost the signal, and an envelope detector recovers the audio for the earphone amplifier. Automatic gain control adjusts the IF gain as the received signal strength changes.

## Laboratory reports

| Report | Circuit or technique | What I tested |
| --- | --- | --- |
| [Lab 1](Lab%201.pdf) | Bench instruments and soldering | Compared calculated and measured resistance in a soldered network and measured rise and fall times on an oscilloscope. |
| [Lab 2](Lab%202.pdf) | Oscilloscope probes and power supply | Investigated probe loading and measured 6.12 V at the 7806 regulator output with a 12 V supply. |
| [Lab 3](Lab%203.pdf) | Audio amplifiers | Measured the frequency response of the LM358 microphone amplifier and tested the LM386 earphone amplifier with a frequency sweep. |
| [Lab 4](Lab%204.pdf) | Two-stage IF amplifier | Compared the bias points and voltage gains of two KSP10 transistor stages with LTspice simulations. |
| [Lab 5](Lab%205.pdf) | Tuned RF power amplifier | Tested the 2N2222 transmitter stage at 27 MHz and compared output power and harmonic levels at different input amplitudes. |
| [Lab 6](Lab%206.pdf) | Crystal filter and IF transformer | Characterized quartz crystals, wound the transformer and plotted the IF response in MATLAB. |
| [Lab 7](Lab%207.pdf) | AM detection and gain control | Recovered audio from an AM signal and measured the input level that triggered the gain-control indicator. |
| [Lab 8](Lab%208.pdf) | Oscillator, modulator and mixer | Tested the crystal oscillator, measured the AM envelope and checked how well the receiver rejected an unwanted signal near 3 MHz. |
| [Lab 9](Lab%209.pdf) | Antenna tuning and range | Tuned the monopole antenna, estimated transmitted power and measured the communication range between two radios. |

## Selected measurements

| Measurement | Result | Report pages |
| --- | ---: | --- |
| IF gain at 15.001810 MHz | 49.00 dB | [Lab 6, pp. 6–7](Lab%206.pdf) |
| IF bandwidth at −3 dB | 2.69 kHz | [Lab 6, p. 7](Lab%206.pdf) |
| Image rejection at 3.002 MHz | 11.19 dB | [Lab 8, p. 10](Lab%208.pdf) |
| Maximum communication distance in the two-radio test | 19.22 m | [Lab 9, p. 6](Lab%209.pdf) |

The image rejection test checks a consequence of the mixer design. Both the desired signal (27 − 12 = 15 MHz) and the image (3 + 12 = 15 MHz) can reach the same IF. In Lab 8, I compared the input levels needed at the two frequencies to produce the same gain-control voltage.

## License

[CC0 1.0 Universal](LICENSE)
