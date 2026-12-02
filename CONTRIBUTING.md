# Contributing

Notes for people working on this extension. This file is not packaged, so it does not appear on the marketplace pages.

## Develop

```sh
npm ci
npm test            # compile and run the unit tests (node:test)
npm run package     # dist/tooljet-<version>.vsix, then checks its contents
```

Press F5 in VS Code with this folder open to run an Extension Development Host. To try a link there:
`open 'vscode://tooljet.tooljet/open?instance=http%3A%2F%2Flocalhost%3A3055&app=<app id>'`.

## Release

Bump `version` in `package.json`, add a `CHANGELOG.md` entry, merge, then push a tag `v<version>`
(`git tag v0.2.0 && git push origin v0.2.0`). The [Release workflow](.github/workflows/release.yml) builds the
`.vsix` and publishes it to the Visual Studio Marketplace and Open VSX, and attaches it to the GitHub release. Don't
build or upload a `.vsix` by hand.

## What the ToolJet "Open locally" panel should link to

The page's own origin as `instance`, the API origin the panel already shows in its `tooljet auth login --url` line
(`instanceOrigin()` in `OpenLocally.jsx`) as `api` when it differs, and the folder name it derives from the app name:

```js
const link = (scheme) => {
  const params = new URLSearchParams({ instance: window.location.origin, app: appId });
  if (instanceOrigin() !== window.location.origin) params.set('api', instanceOrigin());
  params.set('folder', folder);
  return `${scheme}://tooljet.tooljet/open?${params}`;
};
// scheme: 'vscode' | 'cursor' | 'windsurf'
```

Add `version` only when the developer should land on a specific version rather than the editing one. Never add a
token or code.
