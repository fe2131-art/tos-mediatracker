# mediatracker for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for mediatracker 0.2.11,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/bonukai/MediaTracker
Help / documentation: https://github.com/bonukai/MediaTracker
Source repository: https://github.com/fe2131-art/tos-mediatracker
Publisher: fe2131-art

## Package contents

The submitted package (`mediatracker-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `mediatracker-fe2131art.lang`, `mediatracker-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-mediatracker#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-mediatracker (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: metadata search and the hourly metadata refresh send your search terms and the IDs of tracked titles to TMDB (api.themoviedb.org, posters from image.tmdb.org) for movies and TV, Open Library (openlibrary.org, covers from covers.openlibrary.org) for books and Audible (api.audible.*) for audiobooks; game lookup uses IGDB (api.igdb.com, token from id.twitch.tv) only if the administrator enters their own IGDB keys in Settings; optional Trakt (api.trakt.tv) and Goodreads RSS import and the gotify, ntfy, Pushbullet, Pushover, Pushsafer and Discord notification platforms connect only when you configure them. Root-start exemption: the upstream entrypoint must chown /storage, /assets and /logs and adjust the abc account to PUID/PGID, then drops to user 1000 with su for MediaTracker itself; the image declares no user and would otherwise run as root

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: metadata search and the hourly metadata refresh send your search terms and the IDs of tracked titles to TMDB (api.themoviedb.org, posters from image.tmdb.org) for movies and TV, Open Library (openlibrary.org, covers from covers.openlibrary.org) for books and Audible (api.audible.*) for audiobooks; game lookup uses IGDB (api.igdb.com, token from id.twitch.tv) only if the administrator enters their own IGDB keys in Settings; optional Trakt (api.trakt.tv) and Goodreads RSS import and the gotify, ntfy, Pushbullet, Pushover, Pushsafer and Discord notification platforms connect only when you configure them.
