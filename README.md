<h1 align=center>CloudTAK Sample Plugin</h1>

<p align=center>Hello World plugin for <a href="https://github.com/dfpc-coe/CloudTAK">CloudTAK</a></p>

A minimal plugin to copy from. It adds a `Sample` entry to the main menu, a
page behind it and an icon with a dropdown in the bottom bar.

Plugins are built with [`@tak-ps/plugin`](https://github.com/dfpc-coe/plugin-base)
into a `.tar.gz` bundle that an administrator uploads to a CloudTAK server.
Web, iOS and Android clients then download and load it at runtime: nothing is
compiled into CloudTAK itself.

## Layout

| File | Purpose |
| --- | --- |
| `index.ts` | The plugin class: `install`, `enable` and `disable` |
| `lib/` | Vue components and the logo |
| `vite.config.ts` | Plugin name, logo and other manifest options |

## Build

```sh
npm install
npm run build
```

This writes `dist/cloudtak-plugin-sample-<version>.tar.gz`, holding
`manifest.json` and a single-file `index.js`.

## Install on a server

Either upload the bundle under **Admin > Plugins** and enable it, or from the
command line:

```sh
export CLOUDTAK_URL=https://map.example.com
export CLOUDTAK_TOKEN=<API token of a System Administrator>

npm run upload
```

A server refuses a version it already holds, so bump `version` in
`package.json` before uploading a change. Users then load the plugin under
**Settings > Plugins**.

## Writing your own

- Change `name` in `vite.config.ts`. The server creates or updates a plugin by
  this name, so it must be unique on the server.
- `enable()` adds everything the plugin shows and `disable()` must remove all
  of it again.
- `vue`, `vue-router`, `@tak-ps/vue-tabler` and `maplibre-gl` come from the
  CloudTAK client and are not bundled. Anything else you import is.
- Set `cloudtak` in `vite.config.ts` to a semver range, e.g. `>=14.7.0`, when
  the plugin needs a minimum CloudTAK version.

## Development

```sh
npm run check    # Type check
npm run lint
```
