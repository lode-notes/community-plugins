# Lode Community Plugins

This is the catalog for third-party [Lode](https://github.com/lode-notes/lode) plugins. Each author publishes their plugin from their own repository.

The [community catalog](catalog.json) is empty. There are no listings in **Settings → Community plugins → Browse community** yet. Lode-maintained plugins have a [separate catalog](https://github.com/lode-notes/official-plugins).

## Build and test a plugin

1. Copy the [TypeScript starter](https://github.com/lode-notes/lode/tree/main/templates/github-plugin) to its own repository. Use Node.js 22.13 or later and run `npm ci`.
2. Give the plugin a stable `publisher.plugin-name` ID and set `"apiVersion": 15` in `manifest.json`. Declare its commands, panels, or other contributions and request the permissions they use.
3. Match those hooks in the default export from `src/index.ts` using `CommunityPluginModuleV15`. For trusted WebView hooks, declare `app:trusted` and export `activate` from `src/webview.ts` using `TrustedPluginContextV15`. See the [development guide](https://github.com/lode-notes/lode/blob/main/templates/github-plugin/DEVELOPMENT.md).
4. Run `npm run check` and `npm test`. In a disposable project, open **Settings → Community plugins → Install from file**, choose the `.lode-plugin` in `dist/`, and grant the permissions for that project. Try the feature with grants enabled and denied. Test every platform you advertise.

Current Lode releases use Plugin API v15. If you maintain an older plugin, publish a v15 package under the same plugin ID and publisher repository so existing installs can update. Users approve project access for the upgraded package.

## Submit a plugin

1. Document what the plugin does, which platforms it supports, and which grants it needs. For updates, bump the package version before rebuilding.
2. Publish your `.lode-plugin` package as an asset on a public GitHub Release in a repository you control. Keep that asset immutable. You can submit a listing even if the package's source isn't public.
3. Open a pull request to this repository adding your generated `catalog-entry.json` object to the `plugins` array in `catalog.json`. For an update, replace your existing entry and keep the same plugin ID and repository. Include the release link and summarize changes in the PR.
4. Maintainers check the ID, publisher, release, and checksum before merging. A listing is not an endorsement or a code audit; install and grant project access only to publishers you trust.

The listing's `id`, `version`, and `apiVersion` must match the package manifest. The `repository`, `tag`, `asset`, and `sha256` pin its exact download. An optional `image` must be named `gallery.png`, `gallery.jpg`, `gallery.jpeg`, or `gallery.webp` and be present at the root of the release tag.

Declare tested phone support with `"mobile"` in the manifest’s `platforms` array. See the [Plugin API compatibility matrix](https://docs.lodenotes.com/settings/plugin-compatibility/) for host and platform requirements. Porting an existing plugin? See the [Obsidian migration guide](https://docs.lodenotes.com/settings/migrate-obsidian-plugin/).

## Report a listing

Open a GitHub issue here for broken or misleading listings. Maintainers can unlist a plugin or add an affected package checksum to `blocked`. The app applies catalog changes when it next refreshes.
