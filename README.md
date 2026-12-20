# tiny-media-manager for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for tiny-media-manager 5.3.6,
packaged unmodified from the official upstream Docker image.
Official site: https://www.tinymediamanager.org/
Help / documentation: https://www.tinymediamanager.org/docs/docker
Source repository: https://github.com/fe2131-art/tos-tiny-media-manager
Publisher: fe2131-art

## Package contents

The submitted package (`tinymediamanager-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `tinymediamanager-fe2131art.lang`, `tinymediamanager-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-tiny-media-manager#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-tiny-media-manager (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry. The launcher checks for a new version at startup (it found none in the boot check). Scraping is its core function and happens only when you run it: title queries and artwork requests go to TMDB (free version) or TVDB and other scrapers (PRO version). Subtitles and Trakt need the PRO version. On first start it also tries to fetch or update its bundled external tools (ffmpeg, ffprobe, yt-dlp, deno). noVNC, websockify and nginx serve local files only. The web UI is plain HTTP (no TLS) — keep port 19660 on a trusted LAN only and never expose it to the internet. It runs as a non-root user (1000:1000) with an inline entrypoint wrapper instead of the stock startup.sh, which needs root. The VNC password is generated once into vnc-password.txt (600) in the app data folder; the VNC port 5900 is not published. The free version covers base features plus the TMDB scraper; PRO (12 EUR/yr) adds other scrapers, subtitles and Trakt and is not required. This package is not affiliated with or endorsed by the tinyMediaManager project.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry. The launcher checks for a new version at startup (it found none in the boot check). Scraping is its core function and happens only when you run it: title queries and artwork requests go to TMDB (free version) or TVDB and other scrapers (PRO version). Subtitles and Trakt need the PRO version. On first start it also tries to fetch or update its bundled external tools (ffmpeg, ffprobe, yt-dlp, deno). noVNC, websockify and nginx serve local files only. The web UI is plain HTTP (no TLS) — keep port 19660 on a trusted LAN only and never expose it to the internet. It runs as a non-root user (1000:1000) with an inline entrypoint wrapper instead of the stock startup.sh, which needs root. The VNC password is generated once into vnc-password.txt (600) in the app data folder; the VNC port 5900 is not published. The free version covers base features plus the TMDB scraper; PRO (12 EUR/yr) adds other scrapers, subtitles and Trakt and is not required. This package is not affiliated with or endorsed by the tinyMediaManager project.
