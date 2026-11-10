# Frequently Asked Questions

## Is Cinder client-side?

Yes. Cinder is a client-side mod and optimizes particle work in the client.

## Which Minecraft versions are supported?

Version compatibility can change between releases. Check the Cinder release notes and the download listing for the exact Minecraft version and loader supported by the jar.

## Does Cinder have a Quilt build?

No separate Quilt jar is published. Quilt users can use the Fabric jar when their Quilt Loader version supports the target Minecraft version and Fabric mod compatibility. See [[Supported Loaders]].

## Do I need Mod Menu or YACL?

No. They are optional integrations for an in-game settings screen. Without them, edit `config/cinder.json` manually.

## Does Cinder work with Sodium or Lithium?

The project README describes Cinder as compatible with Sodium and Lithium. Make sure all mods support the same Minecraft version and loader. Report any reproducible conflict with version details and logs.

## Why are some particles still visible behind walls?

Occlusion checks have a per-tick limit. If the limit is reached, particles that were not checked are allowed through. This prevents the mod from mistakenly removing unchecked particles.

## Can I control individual particle types?

Yes. Add registry IDs and spawn chances to `particleTypeOverrides` in `config/cinder.json`. Use values from `0.0` (none) to `1.0` (all pass this per-type filter). See [[Configuration]] for examples and the `particleTypeNeverCull` option.

## Where can I report a bug or request a feature?

Use the [GitHub issue tracker](https://github.com/ItzjustElias/cinder/issues) and include your Minecraft, loader, Cinder, and relevant mod versions.
