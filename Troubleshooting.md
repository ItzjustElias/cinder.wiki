# Troubleshooting

## Cinder does not appear in the Mods list

- Confirm that the jar is in the `mods` folder for the instance you actually launch.
- Use the Fabric jar on Fabric or a compatible Quilt setup, and the NeoForge jar on NeoForge.
- Do not put both Cinder loader builds in one instance.
- Confirm that the Cinder release supports your Minecraft version.
- On Fabric, install Fabric API. On Quilt, install Fabric API as well.
- Check the game log for dependency or version errors.

## The game reports an incompatible or missing dependency

Install the required dependency for your loader and Minecraft version. Fabric requires Fabric Loader and Fabric API. NeoForge requires NeoForge. Quilt requires a compatible Quilt Loader and Fabric API. Mod Menu and YACL are optional and are only needed for the in-game configuration screen.

## I cannot find Cinder's settings screen

- On Fabric and Quilt, install compatible versions of Mod Menu and YACL.
- On NeoForge, install a compatible version of YACL, then open Cinder from the Mods screen.
- If you do not want those optional mods, edit `config/cinder.json` manually.

## Particles disappear when I do not expect them to

Open the configuration screen or `config/cinder.json` and try disabling frustum culling, occlusion culling, density throttling, or reducing the particle distance. Check `particleTypeOverrides` for a low spawn chance or `particleTypeNeverCull` for types that should bypass normal culling.

Frustum culling is automatically inactive outside first-person view. Freecam or camera/zoom mods can change the camera position or view direction Cinder uses; disable frustum and occlusion culling temporarily to see whether that resolves the issue.

## I still see particles behind walls

Occlusion culling only checks particles farther away than the configured minimum distance and is limited by `maxOcclusionRaycastsPerTick`. When that per-tick budget is exhausted, unchecked particles are allowed through. This is intentional: it avoids suppressing particles that were never checked.

## The settings file is missing or malformed

Cinder creates the file at `config/cinder.json` on startup. If the JSON is malformed, close Minecraft and fix or rename the file, then restart the game. Cinder logs a warning if it cannot read or save the configuration.

## Report a bug

Open a [GitHub issue](https://github.com/ItzjustElias/cinder/issues/new/choose) and include:

- Minecraft version and Cinder version
- Loader and loader version
- Other installed mods that may be related
- Steps to reproduce the problem
- What you expected and what happened
- A relevant excerpt from the game log or crash report

Do not post account credentials, access tokens, or other private information.
