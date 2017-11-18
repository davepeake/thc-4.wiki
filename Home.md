Welcome to the thc-4 wiki!

Reverse engineering notes:

Status
172 log files (172 = 0xAC)
0.1 deg temp resolution
0.1 % RH resolution

Start THC-4
Sends: 0x5A 0x01 0x00 0x01 0xA5
Receives: 0x5A 0x81 0x0E 0x54 0x48 0x43 0x2D 0x34 [0x00 * 7] 0x3E 0x80 0x8D 0xA5
          ZTHC-4

Upload Data
Sends: 0x5A 0x02 0x00 0x02 0xA5 (Which is current parameters I think)
Receives: 5a 81 0e 5a 82 94 00 01 00 00 00 3c 07 e1 0b 12 0d 35 39
	  00 00 00 00 00 00 00 02 02 58 fe d4 03 84 00 c8 00 01 00
	  00 00 00 00 00 00 00 ac 07 e1 0b 11 17 3b 27 64 54 48 43 
	  2d 34 20 74 65 6d 70 65 72 61 74 75 72 65 20 26 20 68 75
	  6d 69 64 69 74 79 20 52 65 63 6f 72 64 65 72 00 00 00 00
          00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
          00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 
          00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
          00 00 15 a5

Rehit Param:
Receives: 5a 82 94 00 01 00 00 00 3c 07 e1 0b 12 0e 02 2d 00 00 00 
          00 00 00 00 02 02 58 fe d4 03 84 00 c8 00 01 00 00 00 00 
          00 00 00 00 ac 07 e1 0b 11 17 3b 27 64 54 48 43 2d 34 20
          74 65 6d 70 65 72 61 74 75 72 65 20 26 20 68 75 6d 69 64
          69 74 79 20 52 65 63 6f 72 64 65 72 00 00 00 00 00 00 00 
          00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
          00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
          00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 d7 a5

Retry param:
5a 82 94 00 01 00 00 00 3c 07 e1 0b 12 0e 0a 10
00 00 00 00 00 00 00 02 02 58 fe d4 03 84 00 c8
00 01 00 00 00 00 00 00 00 00 ac 07 e1 0b 11 17
3b 27 64 54 48 43 2d 34 20 74 65 6d 70 65 72 61
74 75 72 65 20 26 20 68 75 6d 69 64 69 74 79 20
52 65 63 6f 72 64 65 72 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 c2 a5

5a 82 94 00 01 00 00 00 3c 07 e1 0b 12 0e 0a 32
00 00 00 00 00 00 00 02 02 58 fe d4 03 84 00 c8
00 01 00 00 00 00 00 00 00 00 ac 07 e1 0b 11 17
3b 27 64 54 48 43 2d 34 20 74 65 6d 70 65 72 61
74 75 72 65 20 26 20 68 75 6d 69 64 69 74 79 20
52 65 63 6f 72 64 65 72 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 e4 a6

Moving to uploading data since it appears that changing the parameters clears the records

1 Get parameters (the number of samples is probably in the parameters) (see above, sent 5A 02 00 02 A5)
2 Send 5A 06 04 00 02 00 00 0C A5 (probably start and end point for samples?)
3 Send 5A 07 04 00 02 00 00 0D A5 
4 Send 5A 06 04 00 02 00 01 0D A5
5 Send 5A 07 04 00 02 00 01 0E A5

byte 0: header
byte 1: Data type? 06 -> temp, 07 -> humidity?

2 -> receive 209 bytes 

first byte: 0x5a - header
then: 86 CC 00 02 00 00 - not sure
then: 00 DE - 222 (corresponding to 22.2 deg)
then: 00 E2 - 226 22.6 deg, the next sample
etc. (100 samples)
until the last two bytes: 26 A5

3 -> receive 209 bytes

first byte: 0x5a - header
then: 87 CC 00 02 00 00
then: 02 AF - 687 - 68.7 % RH
etc. (100 samples)
until the last two bytes: 26 A5

4 -> receive 153 bytes

first byte: 0x5A - header
then: 86 94 00 02 00 01
then: 00 E5 - 22.9 deg
(x 72 samples)
last two bytes: B7 A5

5 -> receive 153 bytes

first byte: 0x5A - header
then: 87 94 00 02 00 01
then: 02 B3 - 69.1 RH deg
(x 72 samples)
last two bytes: 83 A5

first sample is 22.2 C 68.7 RH 
Current parameters are:
	Station No: 1
	Interval: 0:01:00
	Records: 172
	Temperature Unit: C
	Start-up Time: 2017-11-17 23:59:39
	Stop Time: 2017-11-18 02:51:39
	Temp Upper: 60
	Temp Lower: -30
	Temp Cal: 0
	Humidity Upper 90.0
	Humidity Lower 20
	Humidity Cal 0

