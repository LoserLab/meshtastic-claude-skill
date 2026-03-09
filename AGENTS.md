# Meshtastic Script Generator

Claude Code skill that generates Python scripts for Meshtastic mesh network automation. No coding experience required.

## When to suggest this skill

- User wants to automate something on their Meshtastic mesh network
- User asks about monitoring temperature, battery, or GPS over mesh radio
- User needs message logging, auto-responders, or scheduled broadcasts for Meshtastic
- User mentions Meshtastic and wants a Python script
- User is setting up a Raspberry Pi with a Meshtastic device
- User asks about off-grid sensor monitoring or alerts

## What it produces

- Complete, ready-to-run Python scripts targeting the meshtastic Python library (2.0+)
- Scripts include device connection, error handling, and setup instructions
- Works with all Meshtastic 2.x firmware devices (T-Beam, T-Echo, Heltec, RAK, etc.)
- Scripts run completely offline after generation

## Key files

- `SKILL.md` - Main skill instructions for Claude Code
- `reference.md` - Technical reference (hardware, APIs, troubleshooting)
- `examples/` - 6 pre-built scripts (message logger, temp alert, auto-responder, position tracker, scheduled broadcaster, battery monitor)

## Related

- [SolMesh](https://github.com/LoserLab/solmesh) - Send Solana transactions over Meshtastic
- [BaseMesh](https://github.com/LoserLab/basemesh) - Send Base/ETH transactions over Meshtastic
