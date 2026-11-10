# Supported Loaders

Cinder is a client-side mod. Use a release that matches both your Minecraft version and mod loader.

| Loader | Cinder file | Required dependencies | Configuration screen |
| --- | --- | --- | --- |
| Fabric | Fabric build | Fabric Loader and Fabric API | Mod Menu and YACL |
| Quilt | Fabric build, when compatible | Quilt Loader and Fabric API | Mod Menu and YACL, when compatible |
| NeoForge | NeoForge build | NeoForge | YACL |

The settings-screen dependencies are optional. If they are missing, Cinder can still be configured through `config/cinder.json`.

## Quilt details

Cinder does not publish a separate Quilt build. It uses the Fabric jar because it relies on Fabric Loader metadata and Fabric API, which Quilt can support through its Fabric compatibility. Quilt Standard Libraries are not required by Cinder.

Compatibility depends on Quilt Loader supporting the Minecraft version in question. Check loader availability and the release notes before installing the Fabric jar on Quilt.

## Other mods

Cinder targets particle spawning, culling, and selected particle behavior. Its README describes compatibility with Sodium and Lithium; as with any mod combination, use versions that support the same Minecraft version and loader. If you see a reproducible conflict, report it with the relevant mod versions and game log.
