# pygeoapi for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pygeoapi 0.24.0,
packaged unmodified from the official upstream Docker image.
Official site: https://pygeoapi.io
Help / documentation: https://pygeoapi.io
Publisher: fe2131-art

## Package contents

The submitted package (`pygeoapi-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `pygeoapi-fe2131art.lang`, `pygeoapi-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the seeded configuration makes no external connections and sends no data off the NAS (the upstream demo external WFS collections are not seeded). Only data providers the administrator configures in pygeoapi-config.yml (for example WFS, PostgreSQL, Elasticsearch or S3 sources) are contacted, and the HTML map view loads map tiles from tile.openstreetmap.org in the visitor's browser. No analytics or telemetry. Note: pygeoapi has no built-in authentication, so anyone who can reach the port can read published collections and execute configured processes; keep it on a trusted LAN only. Root-start exemption: the container starts as root only so the wrapper can seed the sample configuration and chown the TOS data folder to the image user ubuntu (1000:1000); it then drops to ubuntu via su before execing the upstream entrypoint, so pygeoapi itself never runs as root. Root only affects file ownership inside the mounted data folder

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the seeded configuration makes no external connections and sends no data off the NAS (the upstream demo external WFS collections are not seeded). Only data providers the administrator configures in pygeoapi-config.yml (for example WFS, PostgreSQL, Elasticsearch or S3 sources) are contacted, and the HTML map view loads map tiles from tile.openstreetmap.org in the visitor's browser. No analytics or telemetry. Note: pygeoapi has no built-in authentication, so anyone who can reach the port can read published collections and execute configured processes; keep it on a trusted LAN only.
