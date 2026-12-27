# 2.0.17 candidate — crash fixes

**Do not publish until the build, regression tests and multiplayer checks below pass.**

## Reports
- Mod DB, October 5–6 and December 27: texture atlas/mipmap index exception during map use (including Optimum).
- Mod DB, November 18: protobuf rejects `CartographyWaypoint` after copying. Player could not rejoin.
- Mod DB, December 15: same reporter still encounters map/minimap crashes; the original mod also stalls the server.
- Mod DB, November 7: question about migrating from original 2.0.4 (not a confirmed failure).
- Earlier upstream issues #3–#7 concern stalls, progress, advanced copying and map desync. Existing asynchronous transfer work addresses these paths, but they require regression testing.

## Changes
- Retain the 2.0.16 removal of private texture atlas queue injection; terrain is still committed to the local map database. If terrain is not immediately visible, reopen the map or reconnect. No automatic GPU refresh.
- Use native Waypoint objects for detached snapshots and all new live markers; keep the CartographyWaypoint subclass in the mod's database layer. Normalize previously leaked subclass instances before the mod serializes the vanilla list, preserving all native fields and GUIDs. No deletion of waypoint files.
- Handle exceptions in waypoint capture/application through the existing transfer failure and cleanup paths.
- Explicitly clear another player's group ownership for newly copied markers; keep the recipient's ownership and tracked marker GUID. Tolerate duplicate GUIDs during download application.
- Add protobuf serialization round-trip tests, including restoration of a previously tracked marker and normalization of leaked instances.
- Set both mod and network versions to 2.0.17.

## Upgrade safety
1. Stop the server and take a verified backup of the world save, ModData, ModConfig and client Maps directory. For SQLite, back up while the associated process is stopped, including any WAL/SHM sidecars.
2. Replace the old KCT archive, do not install the official and unofficial versions together. Keep the original data and configuration directories. This fork intentionally retains the original asset/data domain and migrates legacy table databases when opened. The existing migration code is unchanged in this candidate.
3. Update both clients and server to the same build. Start a copy of the world, not production.
4. If a previous failed world save lost markers, the patch cannot reconstruct data that was never saved. Check the backup and table database; retry copying from the table on the test world before considering any destructive recovery. Do not wipe waypoint files.

## Release gates
- Build against the installed Vintage Story 1.22.7 binaries using .NET 10; run the full NUnit suite.
- With a standard table, copy a waypoint from Alice to Bob, inspect the marker, close/open map and minimap, reconnect Bob, save/restart server, and reconnect again. Confirm that marker IDs/ownership remain stable and protobuf errors are absent.
- Copy pre-existing shared markers, edits and deletions; test duplicate GUIDs, pinned and group ownership behavior, and client edits during worker preparation.
- With an advanced table, transfer a large map twice, verifying SQLite persistence, no retransfer of known IDs, both players' maps/minimaps, and responsiveness during another player's transfer.
- Repeat advanced transfer with vanilla 1.22.7 (no Optimum), then with Optimum 0.3.22. Pan/zoom, open/close map and minimize/restore during download; reconnect and verify saved terrain. Check for atlas index exceptions. Test both normal and cancelled transfers. No claim that Optimum itself is at fault.
- Test a backup copy of an original 2.0.4 world; verify old placed tables, existing waypoints and shared terrain are intact without deleting data.
- Gather full server/client logs for any failure; the Mod DB reports do not establish whether the atlas issue is completely resolved.
