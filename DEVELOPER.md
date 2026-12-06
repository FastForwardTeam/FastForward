# Developer guide

This guide covers the local extension build. See [CONTRIBUTING.md](CONTRIBUTING.md) for the pull-request process and [docs/CODE_STYLE.md](docs/CODE_STYLE.md) for code style.

## Requirements

- Node.js LTS and npm. CI currently uses the latest LTS release with `actions/setup-node`.
- A Chromium-based browser or Firefox for manual extension testing.

Install the locked dependencies from the repository root:

```sh
npm ci
```

## Project layout

| Path | Purpose |
| --- | --- |
| `src/bypasses/` | Bypass definitions; the build discovers and bundles these into the injection script. |
| `src/js/` | Background, content, popup, and other extension JavaScript. |
| `src/html/` | Extension pages and popup/options markup. |
| `src/_locales/` | Translation messages. |
| `src/helpers/` | Shared helper code. |
| `platform_spec/` | Browser-specific manifest files. |
| `scripts/` | Build, localization, and maintenance scripts. |
| `docs/` | User and contributor documentation. |

## Build the extension

Run the build script from the repository root:

```sh
# Chromium, without a version suffix
node scripts/build.js chromium nover

# Firefox, without a version suffix
node scripts/build.js firefox nover

# Both browsers
node scripts/build.js all nover
```

The unpacked extension is written to `build/FastForward.chromium/` or `build/FastForward.firefox/`, and installable archives are written to `build/dist/`. Use `ver` instead of `nover` only when building with `src/version.txt` as the package version.

Local builds do not require a `.env` file or API keys. Release, store deployment, and Crowdin credentials are handled by their separate CI workflows.

## Load and debug the unpacked extension

For Chromium, open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked**, and select `build/FastForward.chromium/`. Use the **service worker** link on the extension card to inspect background code; page DevTools shows content-script logs for the active tab.

For Firefox, open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on**, and select `build/FastForward.firefox/manifest.json`. Use the extension's **Inspect** button for its debugger.

After changing source files, rebuild and reload the extension. Test the affected bypass or UI behavior in a normal tab before submitting browser-dependent changes.

## Lint and tests

Run ESLint from the root:

```sh
npm run lint
```

There is no unit-test script in `package.json`. For code changes, build both browser targets and manually verify the changed behavior in Chromium and Firefox where possible. Documentation-only changes do not require browser runtime testing, but links and referenced commands should be checked.

## Pull requests

Keep each PR focused, write descriptive commit messages, and follow [.github/pull_request_template.md](.github/pull_request_template.md). Link the issue you are addressing and note which browsers and checks you actually tested.
