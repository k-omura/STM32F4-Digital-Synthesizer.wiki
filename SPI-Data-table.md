# SPI Data table
SPI communication data format.  
It has an unsigned 8-bit size 4 array structure.  
There may be changes due to the addition of functions, so please check occasionally.  
The policy is not to change the order of the currently determined parameters even when changing.  
See the table below for details.  
[c header file here](https://github.com/k-omura/Open-Digital-Synthesizer/blob/main/Inc/synthesizer_parameters.h)

## SPI data format
| byte | content   | partition | 
| ---- | --------- | --------- | 
| 0    | parameter | low       | 
| 1    | parameter | high      | 
| 2    | value     | low       | 
| 3    | value     | high      | 

## Signal
| DEC | HEX    | Parameter  | Description                        | Range                          | 
| --- | ------ | ---------- | ---------------------------------- | ------------------------------ | 
| 0   | 0x0000 | M_VOLUME   | Master Volume                      | 0-100 (%)                      | 
| 1   | 0x0001 | S1_ENABLE  | Enable Signal1                     | 0/1                            | 
| 2   | 0x0002 | S1_FREQ    | Frequency of the Signal1           | 0-34579 (See Freq. Trans. tab) | 
| 3   | 0x0003 | S1_SIN     | Sine amplitude of the Signal1      | 0-                             | 
| 4   | 0x0004 | S1_SQU     | Square amplitude of the Signal1    | 0-                             | 
| 5   | 0x0005 | S1_SAW     | Saw amplitude of the Signal1       | 0-                             | 
| 6   | 0x0006 | S1_TRI     | Triangle amplitude of the Signal1  | 0-                             | 
| 7   | 0x0007 | S2_ENABLE  | Enable Signal2                     | 0/1                            | 
| 8   | 0x0008 | S2_FREQ    | Frequency of the Signal2           | 0-34579 (See Freq. Trans. tab) | 
| 9   | 0x0009 | S2_SIN     | Sine amplitude of the Signal2      | 0-                             | 
| 10  | 0x000A | S2_SQU     | Square amplitude of the Signal2    | 0-                             | 
| 11  | 0x000B | S2_SAW     | Saw amplitude of the Signal2       | 0-                             | 
| 12  | 0x000C | S2_TRI     | Triangle amplitude of the Signal2  | 0-                             | 
| 13  | 0x000D | S3_ENABLE  | Enable Signal3                     | 0/1                            | 
| 14  | 0x000E | S3_FREQ    | Frequency of the Signal3           | 0-34579 (See Freq. Trans. tab) | 
| 15  | 0x000F | S3_SIN     | Sine amplitude of the Signal3      | 0-                             | 
| 16  | 0x0010 | S3_SQU     | Square amplitude of the Signal3    | 0-                             | 
| 17  | 0x0011 | S3_SAW     | Saw amplitude of the Signal3       | 0-                             | 
| 18  | 0x0012 | S3_TRI     | Triangle amplitude of the Signal3  | 0-                             | 
| 19  | 0x0013 | S4_ENABLE  | Enable Signal4                     | 0/1                            | 
| 20  | 0x0014 | S4_FREQ    | Frequency of the Signal4           | 0-34579 (See Freq. Trans. tab) | 
| 21  | 0x0015 | S4_SIN     | Sine amplitude of the Signal4      | 0-                             | 
| 22  | 0x0016 | S4_SQU     | Square amplitude of the Signal4    | 0-                             | 
| 23  | 0x0017 | S4_SAW     | Saw amplitude of the Signal4       | 0-                             | 
| 24  | 0x0018 | S4_TRI     | Triangle amplitude of the Signal4  | 0-                             | 
| 25  | 0x0019 | S5_ENABLE  | Enable Signal5                     | 0/1                            | 
| 26  | 0x001A | S5_FREQ    | Frequency of the Signal5           | 0-34579 (See Freq. Trans. tab) | 
| 27  | 0x001B | S5_SIN     | Sine amplitude of the Signal5      | 0-                             | 
| 28  | 0x001C | S5_SQU     | Square amplitude of the Signal5    | 0-                             | 
| 29  | 0x001D | S5_SAW     | Saw amplitude of the Signal5       | 0-                             | 
| 30  | 0x001E | S5_TRI     | Triangle amplitude of the Signal5  | 0-                             | 
| 31  | 0x001F | S6_ENABLE  | Enable Signal6                     | 0/1                            | 
| 32  | 0x0020 | S6_FREQ    | Frequency of the Signal6           | 20-20k                         | 
| 33  | 0x0021 | S6_SIN     | Sine amplitude of the Signal6      | 0-                             | 
| 34  | 0x0022 | S6_SQU     | Square amplitude of the Signal6    | 0-                             | 
| 35  | 0x0023 | S6_SAW     | Saw amplitude of the Signal6       | 0-                             | 
| 36  | 0x0024 | S6_TRI     | Triangle amplitude of the Signal6  | 0-                             | 
| 37  | 0x0025 | S7_ENABLE  | Enable Signal7                     | 0/1                            | 
| 38  | 0x0026 | S7_FREQ    | Frequency of the Signal7           | 0-34579 (See Freq. Trans. tab) | 
| 39  | 0x0027 | S7_SIN     | Sine amplitude of the Signal7      | 0-                             | 
| 40  | 0x0028 | S7_SQU     | Square amplitude of the Signal7    | 0-                             | 
| 41  | 0x0029 | S7_SAW     | Saw amplitude of the Signal7       | 0-                             | 
| 42  | 0x002A | S7_TRI     | Triangle amplitude of the Signal7  | 0-                             | 
| 43  | 0x002B | S8_ENABLE  | Enable Signal8                     | 0/1                            | 
| 44  | 0x002C | S8_FREQ    | Frequency of the Signal8           | 0-34579 (See Freq. Trans. tab) | 
| 45  | 0x002D | S8_SIN     | Sine amplitude of the Signal8      | 0-                             | 
| 46  | 0x002E | S8_SQU     | Square amplitude of the Signal8    | 0-                             | 
| 47  | 0x002F | S8_SAW     | Saw amplitude of the Signal8       | 0-                             | 
| 48  | 0x0030 | S8_TRI     | Triangle amplitude of the Signal8  | 0-                             | 
| 49  | 0x0031 | S9_ENABLE  | Enable Signal9                     | 0/1                            | 
| 50  | 0x0032 | S9_FREQ    | Frequency of the Signal9           | 0-34579 (See Freq. Trans. tab) | 
| 51  | 0x0033 | S9_SIN     | Sine amplitude of the Signal9      | 0-                             | 
| 52  | 0x0034 | S9_SQU     | Square amplitude of the Signal9    | 0-                             | 
| 53  | 0x0035 | S9_SAW     | Saw amplitude of the Signal9       | 0-                             | 
| 54  | 0x0036 | S9_TRI     | Triangle amplitude of the Signal9  | 0-                             | 
| 55  | 0x0037 | S10_ENABLE | Enable Signal60                    | 0/1                            | 
| 56  | 0x0038 | S10_FREQ   | Frequency of the Signal60          | 0-34579 (See Freq. Trans. tab) | 
| 57  | 0x0039 | S10_SIN    | Sine amplitude of the Signal60     | 0-                             | 
| 58  | 0x003A | S10_SQU    | Square amplitude of the Signal60   | 0-                             | 
| 59  | 0x003B | S10_SAW    | Saw amplitude of the Signal60      | 0-                             | 
| 60  | 0x003C | S10_TRI    | Triangle amplitude of the Signal60 | 0-                             | 

## Behavior
| DEC | HEX    | Parameter  | Description                         | Range                          | 
| --- | ------ | ---------- | ----------------------------------- | ------------------------------ | 
| 61  | 0x003D | EG_ATTACK  | Envelope Generator Attack           |                                | 
| 62  | 0x003E | EG_DECAY   | Envelope Generator Decay            |                                | 
| 63  | 0x003F | EG_SUSTAIN | Envelope Generator Sustain          | 0-                             | 
| 64  | 0x0040 | EG_RELEASE | Envelope Generator Release          |                                | 
| 65  | 0x0041 | LPF_CUTOFF | Cutoff frequency of Low-Pass Filter | 0-34579 (See Freq. Trans. tab) | 
| 66  | 0x0042 | LPF_Q      | Q value of Low-Pass Filter          | 0-100 (Q factor = F_Q/100)     | 