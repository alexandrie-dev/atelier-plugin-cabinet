# Official Atelier plugin

This repository belongs to the alexandrie-dev organization. The package manifest
hoh-package.json and ready runtime files live at the repository root. Keep the
plugin ID stable and commit the ready runtime files before catalog publication.

On this machine, all development, review, builds, tests and release preparation
run locally. Do not use SSH, remote agents, remote CI or copy project files to
other machines for execution. Use local-build-queue run -- COMMAND for commands
that compile. Give this checkout its own build directory and Cargo target.

Use the nvrxq GitHub identity when publishing. New releases go to this
repository. Official discovery enumerates alexandrie-dev repositories with the
atelier-plugin topic and reads marketplace.json on each default branch. The
publication pins a full commit SHA, the manifest SHA-256, permissions and prior
digests. Use scripts/publish-plugin.py from an Atelier checkout to prepare this
repository's marketplace.json after committing and testing runtime files. Commit
and push the publication, then add the topic. No central catalog edit or Atelier
rebuild is needed for publishing new plugins. Never change published bytes.
