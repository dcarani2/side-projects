# Navigation overlay (concept)

A personal Android add-on that gives an offline map app the live information people usually get from Google Maps or Waze: traffic, road closures and hazards. The difference is that no third party ever receives my precise location.

**Started:** September 2026, with AI assistance (Claude) for planning.
**Status:** idea stage. A full design and requirements set exists; no code yet.

## Approach

- **OsmAnd does the map, routing and turn-by-turn,** offline. The overlay feeds it markers and alerts through OsmAnd's app interface.
- **Live data:** TomTom traffic flow and incident tiles (free tier) and the Illinois DOT's public road-closure feed.
- **Search:** an on-device index built from OpenStreetMap extracts, so searches never leave the phone.
- **Alerts** only cover problems along the active route, ahead of the driver.
- **Trip detection** mainly uses the car's Bluetooth connection.

## Privacy rules

- Routing always happens on the phone.
- Outbound requests carry only coarse map-tile areas, never precise coordinates.
- No Google Play Services, analytics or ad SDKs.
- Licensed third-party data isn't stored long term.

## Structure

All logic lives in a platform-independent Kotlin module, so the same core could later back a standalone app or an iOS version. Updates are built and signed by GitHub Actions and installed by Obtainium. No home server is involved.

## What's left

Everything from the first build phase on: project skeleton, the OsmAnd connection, then the data providers one at a time.
