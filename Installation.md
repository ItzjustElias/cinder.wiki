# Installation

## Before you start

1. Choose the Cinder file that matches your mod loader. Do not install both loader builds in the same game instance.
2. Check the release notes to confirm that the Cinder build supports your Minecraft version.
3. Install the required loader and dependencies for that build.
4. Close Minecraft before changing files in the `mods` folder.

## Fabric

1. Install Fabric Loader for your Minecraft version.
2. Install Fabric API for the same Minecraft version.
3. Download the Fabric Cinder jar from a trusted project release or listing.
4. Put the jar in your Minecraft instance's `mods` folder.
5. Launch the Fabric profile.

To open Cinder's in-game settings screen on Fabric, install Mod Menu and YetAnotherConfigLib (YACL), using versions compatible with your Minecraft version. Without the optional settings-screen dependencies, edit `config/cinder.json` directly.

## Quilt

Cinder does not have a separate Quilt jar. Use the Fabric jar only if your Quilt Loader version supports the target Minecraft version and Fabric mod compatibility.

1. Install Quilt Loader for your Minecraft version.
2. Install Fabric API for that version. Quilt Standard Libraries are not required by Cinder.
3. Put the Fabric Cinder jar in the instance's `mods` folder.
4. Launch the Quilt profile and check that Cinder loads successfully.

Quilt support for newer Minecraft versions may lag behind other loaders. Confirm that Quilt Loader is available for your game version before installing.

## NeoForge

1. Install NeoForge for your Minecraft version.
2. Download the NeoForge Cinder jar for that version.
3. Put the jar in your Minecraft instance's `mods` folder.
4. Launch the NeoForge profile.

YACL is optional. When it is installed and compatible, Cinder registers an in-game configuration screen in the Mods screen. Otherwise, edit `config/cinder.json` directly.

## Find the `mods` folder

For the default Minecraft launcher installation, the folder is usually:

- Windows: `%AppData%\.minecraft\mods`
- macOS: `~/Library/Application Support/minecraft/mods`
- Linux: `~/.minecraft/mods`

Third-party launchers often use a separate game directory for each instance. Use the folder belonging to the instance you launch.

## Verify the installation

Start the game and check the Mods list or game log for Cinder. If the game reports a missing dependency or incompatible Minecraft version, install the matching dependency or choose a Cinder release for that game version. See [[Troubleshooting]] for more help.
