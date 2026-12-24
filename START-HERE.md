# Start here

This is FlyingViet's Slay the Spire 2 iPhone port (commit 255259d) with a few changes. It has no game files in it.

## Before buying the game

1. On the Mac, install Xcode 26 or newer from the App Store and open it once so it finishes setting up.
2. In Terminal, go to this folder and run:

   ```sh
   ./build.sh --prep
   ```

   It downloads the tools, compiles the engine and builds an empty test app. The first run is the slow one. If it
   ends with "Prep done", this Mac can build the real thing.

## After buying the game

1. Install it with Steam on the Mac. Stay on the normal version, not the beta.
2. Run:

   ```sh
   ./build.sh --unsigned
   ```

   If it can't find the game, add `--game "/path/to/Slay the Spire 2"`.
3. Install `build/SlayTheSpire2.ipa` with Sideloadly.

## Good to know

- Use the same Apple ID in Sideloadly every time, and install over the old app. Deleting the app deletes its saves.
- A free Apple ID install stops opening after 7 days. Installing the same `.ipa` again fixes that, no rebuild needed,
  so keep the file.
- Signing in to Steam inside the app is optional. It's only for syncing saves with a computer.
- Don't share the app or the `.ipa`. The game is inside it.
- If Steam updates the game, the app on the phone keeps working. Only rebuild once the port supports the new version.

## What's different from the original

- `--prep`: checks the tools and builds the engine without the game.
- Automatic script updates from the port's author are off. `--ota` turns them on.
- v0.111.1 counts as a supported version, because the fix for it is already in this code.
- `.github/workflows/prep.yml` runs the prep check on a GitHub Mac.
