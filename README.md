# homelab-ngx Marketplace

Stacks for [homelab-ngx](https://github.com/homelab-ngx/homelab-ngx) let you run self-hosted apps on your homelab-ngx instance, such as a [photo library](https://github.com/homelab-ngx/stack-immich), a [media server](https://github.com/homelab-ngx/stack-plex-jellyfin), a [password manager](https://github.com/homelab-ngx/stack-vaultwarden) or a [file server](https://github.com/homelab-ngx/stack-samba).

This marketplace is included in every homelab-ngx instance. You can search, install and configure these stacks from **Add a stack** in the dashboard. Each stack lives in its own repository, so installing one fetches that repository and asks you to approve the access it needs.

## Stacks in this marketplace

[`marketplace.json`](marketplace.json) lists the stacks, one repository each. A host reads each stack's own `homelab-stack.json` for its apps, descriptions and icons, so this repository holds no copy of them.

## Screenshots

![Searching stacks on the Add a stack page in the homelab-ngx dashboard](images/add-stack-search.png)

![Managing marketplaces in the homelab-ngx dashboard](images/marketplaces-dialog.png)

## Adding a stack

To add a stack to this marketplace, open a pull request that adds its repository to [`marketplace.json`](marketplace.json). The repository must be public and have a `homelab-stack.json` at its root. Hosts pick the change up at their next daily refresh. The format is described in [docs/marketplace.md](https://github.com/homelab-ngx/homelab-ngx/blob/main/docs/marketplace.md).

## License

MIT, see [LICENSE](LICENSE).
