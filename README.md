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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-trilium#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
