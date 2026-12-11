# Official Atelier plugin

This repository belongs to the alexandrie-dev organization. The package manifest
hoh-package.json and ready runtime files live at the repository root. Keep the
plugin ID stable and commit the ready runtime files before catalog publication.

On this machine, all development, review, builds, tests and release preparation
run locally. Do not use SSH, remote agents, remote CI or copy project files to
other machines for execution. Use local-build-queue run -- COMMAND for commands
that compile. Give this checkout its own build directory and Cargo target.

Use the nvrxq GitHub identity when publishing. New releases go to this
repository; the official catalog lives in alexandrie-dev/ah-plugins, in
marketplace-v2.json on the marketplace branch. The catalog pins a full commit
SHA and the SHA-256 of the committed manifest, plus permissions and previous
manifest digests. Never change the bytes of a published version.
