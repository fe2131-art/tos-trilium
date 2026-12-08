# Trilium Notes for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Trilium Notes](https://triliumnotes.org/) — the open-source
hierarchical note-taking application and personal knowledge base:
organize notes in a tree in the web interface, with rich text,
relations and scripting — for TerraMaster NAS devices running
TOS 7.0+.

Single container with embedded SQLite. Packaged from the official
Trilium Notes Docker image on Docker Hub,
`triliumnext/trilium:v0.108.0` (package version is 0.108.0).

## License

Trilium Notes is licensed under the **AGPL-3.0** (see
`upstream-LICENSE.txt`). There is no commercial carve-out in the
shipped image.

## First run

No account or password is packaged. On first use, complete the
setup wizard in the web interface and set a password there. Until
setup is complete, anyone who can reach the port could complete it
first, so set it up promptly and keep it on a trusted LAN.

The TOS data folder holds the embedded SQLite database
(`document.db`: notes, attachments and configuration). Back the
whole TOS data folder up with the rest of the NAS data.

Only the web interface port is published (18129 → 8080).

## Package contents

The submitted package (`trilium-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide: `config.ini`, `trilium-fe2131art.lang`,
`trilium-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- Trilium Notes Docker installation documentation:
  https://docs.triliumnotes.org/user-guide/setup/server/installation/docker
- Trilium Notes website: https://triliumnotes.org/
