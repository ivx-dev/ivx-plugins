# ivx-plugins

The car's plugin marketplace: the listing of IVX plugins and the tools that check it.

An IVX plugin is a package of its own for the car: a Qt view built per machine, a presenter and domain logic as a WASM module on Nina's plugin contract, her rules where the plugin has any, and the names of the system parts it needs. Its manifest is `plugin.yaml` in the car's form. The design is in `ivx-dev/ivx-docs`, `design/IVX-HMI/IVX_HMI_Architecture_v0.2.md` §19 and §19.1.

A plugin's source lives in its own repository. This repository names each plugin by commit and lists every file of its package with size and SHA-256.

**No signatures yet.** A package is identified by its hashes, and the listing is read from a pinned commit. That protects against a wrong or damaged file, not against whoever can write this repository. Until listings are signed, installing from here is for development images only (the bench, the emulator).

The listing's format, the package's layout and the installer are being settled; nothing here is installable yet.

Licence: Apache-2.0.
