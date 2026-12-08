# homelab-ngx Marketplace

Stacks for [homelab-ngx](https://github.com/homelab-ngx/homelab-ngx) let you run self-hosted apps on your homelab-ngx instance, such as a [photo library](https://github.com/homelab-ngx/stack-immich), a [media server](https://github.com/homelab-ngx/stack-plex-jellyfin), a [password manager](https://github.com/homelab-ngx/stack-vaultwarden) or a [file server](https://github.com/homelab-ngx/stack-samba).

This marketplace is included in every homelab-ngx instance. You can search, install and configure these stacks from **Add a stack** in the dashboard. Each stack lives in its own repository, so installing one fetches that repository and asks you to approve the access it needs.

## Stacks provided by this repository

<!-- stacks:start -->
<!-- Generated from homelab-marketplace.json. Edit sources.json, not these lines. -->

- **[actual](https://github.com/homelab-ngx/stack-actual)**

  Actual Budget sync server and web app for envelope budgeting.

- **[arr](https://github.com/homelab-ngx/stack-arr)**

  The arr apps for TV, movies and music, with indexers, subtitles, requests and Usenet. Includes Sonarr, Radarr, Lidarr, Prowlarr, Seerr, Maintainerr, Bazarr and SABnzbd.

- **[audiobookshelf](https://github.com/homelab-ngx/stack-audiobookshelf)**

  Audiobookshelf server for audiobooks and podcasts.

- **[authelia](https://github.com/homelab-ngx/stack-authelia)**

  Authelia authentication server configured as an OpenID Connect provider.

- **[calibre-web](https://github.com/homelab-ngx/stack-calibre-web)**

  Calibre-Web-Automated ebook library and its book downloader.

- **[dashy](https://github.com/homelab-ngx/stack-dashy)**

  Dashy personal dashboard for links, status checks and widgets.

- **[frigate](https://github.com/homelab-ngx/stack-frigate)**

  Frigate network video recorder with local object detection for IP cameras.

- **[ha-bridge](https://github.com/homelab-ngx/stack-ha-bridge)**

  MQTT bridge exposing host metrics, backups and stack controls to Home Assistant.

- **[heimdall](https://github.com/homelab-ngx/stack-heimdall)**

  Heimdall application dashboard and start page.

- **[homarr](https://github.com/homelab-ngx/stack-homarr)**

  Homarr dashboard with boards, app links and service integrations.

- **[homepage](https://github.com/homelab-ngx/stack-homepage)**

  Homepage start page and application dashboard with service widgets.

- **[immich](https://github.com/homelab-ngx/stack-immich)**

  Immich self-hosted photo and video library with machine learning.

- **[mealie](https://github.com/homelab-ngx/stack-mealie)**

  Mealie self-hosted recipe manager and meal planner.

- **[navidrome](https://github.com/homelab-ngx/stack-navidrome)**

  Navidrome music server and deemix downloader for a shared library.

- **[pinchflat](https://github.com/homelab-ngx/stack-pinchflat)**

  Pinchflat YouTube media manager for downloading channels and playlists.

- **[players](https://github.com/homelab-ngx/stack-plex-jellyfin)**

  Plex and Jellyfin media servers, WatchState play-state sync and Tautulli Plex monitoring.

- **[pocket-id](https://github.com/homelab-ngx/stack-pocket-id)**

  Pocket ID OpenID Connect provider using passkeys.

- **[samba](https://github.com/homelab-ngx/stack-samba)**

  Samba SMB file server with LAN discovery for Windows and macOS.

- **[stirling-pdf](https://github.com/homelab-ngx/stack-stirling-pdf)**

  Stirling-PDF web app for editing, converting and OCRing PDF files.

- **[syslog](https://github.com/homelab-ngx/stack-syslog)**

  Syslog receiver that stores network device logs in the stack journal.

- **[torrent](https://github.com/homelab-ngx/stack-torrent)**

  BitTorrent clients (qBittorrent, Transmission and Deluge) behind a WireGuard VPN. Also includes qui.

- **[uptime-kuma](https://github.com/homelab-ngx/stack-uptime-kuma)**

  Uptime Kuma uptime monitor for websites, ports and hosts.

- **[vaultwarden](https://github.com/homelab-ngx/stack-vaultwarden)**

  Vaultwarden password manager server compatible with Bitwarden clients.

<!-- stacks:end -->

## Screenshots

![Searching stacks on the Add a stack page in the homelab-ngx dashboard](images/add-stack-search.png)

![Managing marketplaces in the homelab-ngx dashboard](images/marketplaces-dialog.png)

## Adding a stack

To add a stack to this marketplace, open a pull request adding its repository to [`sources.json`](sources.json). The index and the list above update automatically after merge.

## License

MIT, see [LICENSE](LICENSE).
