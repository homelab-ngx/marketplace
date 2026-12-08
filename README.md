# marketplace

The default marketplace for [homelab-ngx](https://github.com/homelab-ngx/homelab-ngx). It lists the public `homelab-ngx/stack-*` stacks in `homelab-marketplace.json` so a host can search them by stack or service.

`homelab-marketplace.json` is generated from `sources.json` by `.github/workflows/index.yml`. Edit `sources.json`, not the index.

## How a host uses it

A homelab-ngx host includes `github:homelab-ngx/marketplace` by default and accepts up to 20 marketplaces. It fetches `homelab-marketplace.json` with `nix flake prefetch`, caches the index, and searches it locally so no query leaves the host. Nothing in the repository is evaluated.

A marketplace only lists stacks. Adding a stack from search fetches the stack's own repository at its newest commit and asks you to approve its grants. Removing or changing a marketplace does not touch installed stacks, and stack updates come only from each stack's own repository.

## Adding a stack

Every entry in `sources.json` is a stack source accepted by [scripts/marketplace-index](https://github.com/homelab-ngx/homelab-ngx/blob/main/scripts/marketplace-index):

- `github:owner/repo` or `github:owner/repo/<ref>`
- `git+https://host/path` or `git+https://host/path?ref=<ref>`

`git+ssh://` and `git+file://` sources are refused. Each stack repository must have a version `1.x` `homelab-stack.json` at its root that validates against `https://homelab-ngx.com/schema/stack-1.json`.

The workflow runs on pushes to `sources.json`, daily, and on manual dispatch. It copies each stack's metadata into `homelab-marketplace.json` in `sources.json` order and validates the result against `https://homelab-ngx.com/schema/marketplace-1.json`. If a source fails to clone or validate, the workflow skips it, commits the rest, and fails the run so the skipped source shows in the log.

## Running your own marketplace

Create a git repository with `sources.json` and copy `.github/workflows/index.yml` from this repository. Add it on your host by its source, such as `github:owner/repo`. The host names each marketplace after its source, since the index has no name field.

See [docs/marketplace.md](https://github.com/homelab-ngx/homelab-ngx/blob/main/docs/marketplace.md) for the index format, validation rules, and icon slug rules.

Keep a marketplace repository to its index: `sources.json`, `homelab-marketplace.json`, `.github/workflows/index.yml`, `README.md`, and `LICENSE`. A host fetches the repository with `nix flake prefetch`, which copies the whole tree into its Nix store on every new commit with only a 2-minute fetch timeout and no size cap. Do not commit images, archives, or stack files.

## License

MIT, see [LICENSE](LICENSE).
