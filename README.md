# Lode Community Plugins

This is the public index behind **Settings → Community plugins → Browse community** in [Lode Desktop](https://github.com/lode-notes/lode). Browse in the app to search by name, author, or description, see screenshots when provided, and install a pinned release. Each author maintains their own repository and GitHub releases. [Official Lode plugins](https://github.com/lode-notes/official-plugins) have a separate catalog.

## Submit a plugin

1. Start from Lode's [plugin starter](https://github.com/lode-notes/lode/tree/main/templates/github-plugin). Check that your plugin runs in a disposable Lode project and document what it does and what access it needs.
2. Publish your `.lode-plugin` package as an asset on a public GitHub Release in a repository you control. Keep that asset immutable. You can submit a listing even if the package's source isn't public.
3. Open a pull request to this repository adding your generated `catalog-entry.json` object to the `plugins` array in `catalog.json`. For an update, replace your existing entry and keep the same plugin ID and repository. Include the release link and summarize changes in the PR.
4. Maintainers check the ID, publisher, release, and checksum before merging. A listing is not an endorsement or a code audit; install and grant project access only to publishers you trust.

The listing's `id`, `version`, and `apiVersion` must match the package manifest. The `repository`, `tag`, `asset`, and `sha256` pin its exact download. An optional `image` must be named `gallery.png`, `gallery.jpg`, `gallery.jpeg`, or `gallery.webp` and be present at the root of the release tag.

## Report a listing

Open a GitHub issue here for broken or misleading listings. Maintainers can unlist a plugin or add an affected package checksum to `blocked`. The app applies catalog changes when it next refreshes.
