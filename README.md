This is a result of the milling experience from 2001 in Bremen with several channnels
This data in raw_data folder

| Device | Channel | File | Sensor | Operating range | LPF corner [kHz] | Sampling rate [kHz] | Decimation | Saved SR [kHz] |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | 0 | `ch0.txt` | Force X | 0–3 kHz | 1.5 | 50 | 10 | 5 |
| 1 | 1 | `ch1.txt` | Force Y | 0–3 kHz | 1.5 | 50 | 10 | 5 |
| 1 | 2 | `ch2.txt` | Force Z | 0–3 kHz | 1.5 | 50 | 10 | 5 |
| 1 | 3 | `ch3.txt` | Torque | 0–500 Hz | 1 | 50 | 10 | 5 |
| 1 | 4 | `ch4.txt` | Active power | 0–500 Hz | 1 | 50 | 10 | 5 |
| 1 | 5 | `ch5.txt` | Number of revolutions | – | 3 | 50 | 5 | 10 |
| 1 | 6 | `ch6.txt` | Triangulator | – | 3 | 50 | 5 | 10 |
| 2 | 0 | `ch7.txt` | Acoustic emission | 10 Hz–250 kHz | 40 | 100 | – | 100 |
| 2 | 1 | `ch8.txt` | Acceleration X | 0–10 kHz | 6 | 100 | 5 | 20 |
| 2 | 2 | `ch9.txt` | Acceleration Y | 0–10 kHz | 6 | 100 | 5 | 20 |


Fräsen: milling insert VB is visible 

Data: used spectrogarms from CH7 Acoustic emission senzor subfolder: new, worn and held_out(parts what is held_out for test)

Program: the 2 used program from colab --> processing raw_data, and training of the spectrums 
