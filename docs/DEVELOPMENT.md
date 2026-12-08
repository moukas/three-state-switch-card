# Development

## Local Validation

The project has no runtime dependencies. It only requires Node.js 20 or newer.

```bash
npm test
```

The command:

1. Copies `src` to `dist`
2. Injects the version from `package.json`
3. Runs static and behavioral checks against the built card

For changes to rendering or animation, also run the offline browser regression
in the WSL environment with Selenium, Chromium and ChromeDriver installed:

```bash
python scripts/browser-animation-check.py
```

It checks that repeated state updates and service acknowledgements preserve one
continuous transition, including both orientations and the minimal-card dialog.
It also checks rapid direction changes, focus, listener cleanup, delayed
confirmation, error rollback, dialogs and disabling/re-enabling the controls.
No Home Assistant instance or real device is used.

## Development Cycle

1. Update `src/three-state-switch-card.js`
2. Bump the version in `package.json`
3. Run `npm test`
4. Verify the card in Home Assistant
5. Commit both `src` and `dist`

## Home Assistant Testing

For quick local testing, copy `dist/three-state-switch-card.js` into `/config/www`.
Load the resource with a cache-busting query string:

```text
/local/three-state-switch-card.js?v=0.1.0
```

## Before Publishing

- Set the GitHub description and topics:
  `home-assistant`, `lovelace`, `hacs`, `custom-card`
- Enable GitHub Issues
- Enable GitHub Pages with `Settings -> Pages -> Source: GitHub Actions`
- Review README images and screenshots
- Verify the license and author metadata
- Run the `Validate` GitHub Actions workflow
- Create a proper GitHub Release, not only a tag

## Versioning and Release

The `release.yml` workflow runs on pushed `v*` tags, builds and tests the card,
and attaches `dist/three-state-switch-card.js` to the GitHub Release.

Tags with a hyphen are published as pre-releases. Plain version tags are
published as stable releases.

| Tag | Release type |
| --- | --- |
| `v0.1.8-alpha.1` | Pre-release |
| `v0.1.8-beta.1` | Pre-release |
| `v0.1.8-rc.1` | Pre-release |
| `v0.1.8` | Stable |

For example, after the intended changes have been merged to `master`, create a beta
from a clean working tree:

```bash
git checkout master
git pull --ff-only origin master
npm version 0.1.8-beta.1 --no-git-tag-version
npm test
git add package.json dist/three-state-switch-card.js
git commit -m "Prepare v0.1.8-beta.1"
git push origin master
git tag -a v0.1.8-beta.1 -m "v0.1.8-beta.1"
git push origin v0.1.8-beta.1
```

Check the Release workflow and verify that the published release is marked
as a pre-release and includes the JavaScript asset. In HACS, choose the
pre-release explicitly when downloading a different version of the card.

To promote a tested beta to stable, repeat the same process using version
`0.1.8` and tag `v0.1.8` (without a suffix). Do not move or reuse published tags.
