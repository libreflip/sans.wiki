# Libreflip protocol

- Prepare machine (thingy all the way up + lights on)
- Flip page (╯°□°）╯︵ ┻━┻
- Finish scan Part 1 (Thingy all the way up)
- Finish scan Part 2 (Thingy all the way down + lights off)

## Commands

Protocol is split into 4 byte command code and additional 4 bytes of instruction code. The protocol communication is terminated by a 0-byte.

The following combinations of commands are possible

- Vacuum ( 🌬️ )
  - On ( 👍 )
  - Off ( 👎 )
  - Get State ( 🤔 )
- Lighting ( :flashlight: )
  - On ( 👍 )
  - Off ( 👎 )
  - Get State ( 🤔 )
- Turn page ( ↩️  OR ↪️ )

This results in the following command table

| Command   | Instruction  |         Code            |         Instruction            |
|-----------|--------------|-------------------------|---------------------------------|
| Vacuum    | Activate     | `11110000 10011111 10001100 10101100` | `11110000 10011111 10010001 10001101` |
| Vacuum    | Deactivate   | `11110000 10011111 10001100 10101100` | `11110000 10011111 10010001 10001110` |
| Vacuum    | Get Status   | `11110000 10011111 10001100 10101100` | `11110000 10011111 10100100 10010100` |
| Lighting  | Activate     | `11110000 10011111 10010100 10100110` | `11110000 10011111 10010001 10001101` |
| Lighting  | Deactivate   | `11110000 10011111 10010100 10100110` | `11110000 10011111 10010001 10001110` |
| Lighting  | Get Status   | `11110000 10011111 10010100 10100110` | `11110000 10011111 10100100 10010100` |
| Flip Page | --------     | `00000000 11100010 10000110 10101010` | `00000000 00000000 00000000 00000000` |
