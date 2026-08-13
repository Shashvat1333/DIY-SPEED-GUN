Speed Gun Project Journal
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Day 1**: August 13, 2026

Time spent: **3 hours 30 minutes**

Started my DIY radar speed gun project today. Chose the CDM324 24GHz Doppler sensor over the cheaper HB100 for better resolution on fast, small objects. Mapped out the signal chain: raw signal through an RC bandpass filter, boosted by an LM386 amp, then read by an ESP32 which runs an FFT to get speed and shows it on an SSD1306 OLED. Sourced all the parts including the sensor, amp, ESP32, OLED, battery holder, and materials for the build. Also designed a two stage conical horn antenna in CAD to extend range, planning to print it and line it with copper foil tape to make it conductive. Was hoping it would roughly double my range, but learned horn gain depends on aperture size vs wavelength, so it'll realistically only add a few meters.
Next: design the main body of the speed gun, look into the wiring.

<img width="467" height="336" alt="image" src="https://github.com/user-attachments/assets/5ad94e54-611e-4759-b2f1-df7b9777f766" />


-------------------------------------------------------------------------------------------------------------------------------------------------------------------
