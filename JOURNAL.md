Speed Gun Project Journal
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Day 1**: August 13, 2026

Time spent: **3 hours 30 minutes**

Started my DIY radar speed gun project today. Chose the CDM324 24GHz Doppler sensor over the cheaper HB100 for better resolution on fast, small objects. Mapped out the signal chain: raw signal through an RC bandpass filter, boosted by an LM386 amp, then read by an ESP32 which runs an FFT to get speed and shows it on an SSD1306 OLED. Sourced all the parts including the sensor, amp, ESP32, OLED, battery holder, and materials for the build. Also designed a two stage conical horn antenna in CAD to extend range, planning to print it and line it with copper foil tape to make it conductive. Was hoping it would roughly double my range, but learned horn gain depends on aperture size vs wavelength, so it'll realistically only add a few meters.
Next: design the main body of the speed gun, look into the wiring.

<img width="467" height="336" alt="image" src="https://github.com/user-attachments/assets/5ad94e54-611e-4759-b2f1-df7b9777f766" />


-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Day 2**: August 14, 2026

Time spent: **2 hours**

Worked on finalizing the circuit diagram for the radar speed gun and started on the enclosure design. Ran into a problem with my original amplifier choice, the LM386, turns out it's built as a speaker driver rather than a signal conditioning amp, so it would've pushed out a distorted, overly powerful signal that could overload the ESP32's ADC instead of giving clean readable data. Looked at the MAX9814 mic amp module as a replacement since it has automatic gain control and a clean centered output, but it's built around a microphone input and doesn't have a dedicated general purpose IN pin without desoldering the mic. Ended up settling on an LM358 op-amp breakout wired as a simple non-inverting amplifier running on 3.3V to match the ESP32. Gives me a clearly labeled input for the CDM324's raw Doppler signal and a clean output straight into the ESP32's analog GPIO. With that sorted, finalized the full circuit diagram, mapping out the battery, power switch, ESP32, CDM324, LM358 amp, and OLED display. Then moved on to the enclosure design, working out how the horn antenna, sensor, amp board, and display all fit into a handheld housing.
Next: continue the enclosure design.

<img width="637" height="582" alt="image" src="https://github.com/user-attachments/assets/6bcdb580-11af-4ce7-871c-a45850928b42" />

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
