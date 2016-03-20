A z.code file consist of a head, which contains all the information the printer displays in the print menu (time, material...) followed by a list of commands the printer will execute during printing.

### Head

The head is block of 128 bytes at the beginning of the file. The first 16 bytes contain the ascii characters of "ZCode" followed by zeros:  
`5A 43 6F 64 65 00 00 00 00 00 00 00 00 00 00 00`

| Offset (Hex)   | Type          | Content  |
| ------------- | ------------- | ----- |
| 00      | char[5] | ASCII Characters of "ZCode" |
| 10      | byte[38]      |   Unknown |
| 36 | int32_t      |    Printing time in seconds. Chaotic behaviour: Negative values will start the print automatically |
| 3A      | byte[4]      |   Unknown |
| 3E      | int8_t      | Printing Material: 0 - "Z-ABS", 1 - "Z-Ultrat", 2 - "Z-Glass", 3 - "Z-HIPS", 4 - "Z-PCABS", 5 - "Z-PETG", else: ""|
| 3F | byte[64] | Unknown |