# PLC input/output map

Transcribed from Table 2 of the ENG251 group report. Addresses are documented project values, not verified live hardware configuration.

| Address | Signal | Function |
| --- | --- | --- |
| I10.0 | H0 | Left position |
| I10.1 | H1 | Middle-left position |
| I10.2 | H2 | Middle position |
| I10.3 | H3 | Middle-right position |
| I10.4 | H4 | Right position |
| I11.0 | V0 | Highest suction-cup position |
| I11.1 | V1 | Four-disk height |
| I11.2 | V2 | Three-disk height |
| I11.3 | V3 | Two-disk height |
| I11.4 | V4 | One-disk height |
| I11.5 | Start | Start operation |
| I11.6 | Stop | Stop operation |
| I11.7 | Suction | Contact between suction cup and disk |
| Q4.0 | Left | Move motor left |
| Q4.1 | Right | Move motor right |
| Q4.2 | Up | Raise suction cup |
| Q4.3 | Down | Lower suction cup |
| Q4.4 | Suction | Activate suction |
| Q4.5 | Green light | Normal operation |
| Q4.6 | Amber light | Startup, warning and re-initialisation |
| Q4.7 | Red light | Dormant or emergency-stop indication |
| Q5.0 | Buzzer | Audible warning |

[Return to project overview](../README.md)
