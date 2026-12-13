# Hey Echo (concept)

Old Amazon Echo Dots (roughly 3rd generation), gutted and rebuilt as cheap wake-word speakers. Say "Hey Echo" in any room, and the nearest Dot acts as a Bluetooth headset for the AI assistant app on my Android phone. The Dots never connect to Amazon.

**Started:** November 2026, with AI assistance (Claude) for planning.
**Status:** idea stage, with design notes; no hardware built yet.

## Approach

- **Hardware:** keep the Dot's shell and speaker. Add an ESP32, microphones and an amplifier. The light ring is a later nice-to-have. Salvaged boards from old Bluetooth headsets may cut cost.
- **No home internet needed:** the phone supplies the connection through its assistant app, so no hotspot or home network is required.
- **Multi-room:** a hub Dot tracks the session. When more than one Dot hears the wake word, the one that heard it best answers. Saying it in another room moves the conversation there.
- **Sessions:** end after about 90 seconds of quiet. A short recorded prompt at the start asks the assistant to keep replies brief.

## What's left

1. Open one Dot and confirm which parts can be reused
2. Get a single ESP32 working as a Bluetooth headset with wake-word detection
3. Add the hub and multi-room logic
4. Design 3D-printed mounts for the new boards
