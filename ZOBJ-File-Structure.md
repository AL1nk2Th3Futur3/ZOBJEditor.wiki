The file structure for ZOBJs is made up of specific commands that execute data

### Commands:
| Command | Format | Description |
| --- | --- | --- |
| [E7](https://github.com/AL1nk2Th3Futur3/ZOBJEditor/wiki/_new#e7-command-breakdown) | E7 00 00 00 00 00 00 00 | The start of the display list |
| [01](https://github.com/AL1nk2Th3Futur3/ZOBJEditor/wiki/_new#01-command-breakdown) | 01 XX XX YY BB ZZ ZZ ZZ | The vertex location and size |
| [FD](https://github.com/AL1nk2Th3Futur3/ZOBJEditor/wiki/_new#fd-command-breakdown) | FD TT 00 00 BB XX XX XX | The texture type and location |
| [FA](https://github.com/AL1nk2Th3Futur3/ZOBJEditor/wiki/_new#fa-command-breakdown) | FA 00 00 00 RR GG BB AA | The colour that's use if not textured |
| [DF](https://github.com/AL1nk2Th3Futur3/ZOBJEditor/wiki/_new#df-command-breakdown) | DF 00 00 00 00 00 00 00 | The end of the display list

### E7 Command Breakdown:

### 01 Command Breakdown:

### FD Command Breakdown:

### FA Command Breakdown:

### DF Command Breakdown:

### Bank List Reference:
| Byte | Description |
| --- | --- |
| 06 | Inside the .zobj |
| 05 | gameplay_field_keep |
| 04 | gameplay_keep |
| 03 | Inside the .zmap that the actor is in |
| 02 | Inside the .zscene that the actor is in |# 