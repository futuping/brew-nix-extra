# brew-nix-extra

Reusable overlays and nix-darwin modules for Homebrew casks that need
package-specific normalization or lifecycle behavior beyond a normal
application bundle.

Add the flake input. Follow the consumer's existing inputs when they are
available so package metadata and generator revisions stay aligned:

```nix
inputs.brew-nix-extra = {
  url = "github:futuping/brew-nix-extra";
  inputs.brew-nix.follows = "brew-nix";
  inputs.brew-api-extra.follows = "brew-api-extra";
};
```

## Google Chrome

The official Homebrew cask intentionally publishes the mutable Stable DMG with
`sha256: no_check`. The Google Chrome overlay preserves brew-nix's official
cask metadata, app artifact, and installation logic while replacing only the
version and source with an automatically maintained fixed hash. It also
normalizes the extracted application's signature after brew-nix materializes
the APFS DMG in the Nix store.

Import the module once, then select Chrome like an ordinary cask:

```nix
modules = [
  inputs.brew-nix-extra.darwinModules.google-chrome
];

environment.systemPackages = with pkgs.brewCasks; [
  google-chrome
];
```

The scheduled updater checks the official Homebrew cask and Google's fully
rolled-out Apple Silicon Stable release on Linux. Matching HTTP validators
finish the check without a download. If the validators change, Linux compares
the official DMG's SHA-256 with the published pin. Different bytes, a forced
verification, or a due schedule heartbeat request a macOS runner. The macOS
updater mounts any candidate it will publish and verifies its Google Team ID,
bundle ID, version, and Developer ID signature.

If strict verification reports the Finder metadata error described in
[Apple QA1940](https://developer.apple.com/library/archive/qa/qa1940/_index.html),
the updater copies the app to a temporary directory, removes only
`com.apple.FinderInfo` and `com.apple.ResourceFork`, then repeats strict
verification of the original signature and all Google identity checks.
Other signature failures still stop the update. The read-only DMG and its
published SHA-256 remain unchanged; the updater never re-signs the app.

## UU Remote

The versioned UU Remote CDN URL can return HTTP 403 because NetEase requires
a temporary download signature. This overlay keeps the official cask's URL
and adds NetEase's download endpoint as a fallback; the endpoint redirects to
a freshly signed URL. The cask's version, filename and SHA-256 remain unchanged.
If the endpoint serves a newer release, the hash check rejects it until the
consumer updates its official cask metadata.

```nix
modules = [
  inputs.brew-nix-extra.darwinModules.uuremote
];

environment.systemPackages = with pkgs.brewCasks; [
  uuremote
];
```

The module only exposes the corrected package. It does not select the app or
change system services. Standalone checks use the locked official `brew-api`
catalog and force the generated package through the real module.

## Maintainer commands

Use the repository's locked Nix environment for validation and updates:

```sh
nix develop --no-update-lock-file .#maintainer
nix run --no-update-lock-file .#maintainer-check
nix run --no-update-lock-file .#probe-google-chrome
# Run from the writable repository root on Apple Silicon macOS:
nix run --no-update-lock-file .#update-google-chrome -- --check
```

The check runs Nix formatting, updater unit tests, workflow parsing and
standalone flake evaluation. Python 3.13 and its dependencies come from the
repository lock; user Python packages are excluded. The Chrome updater keeps
its existing daily schedule and source-verification behavior.

The Chrome updater can retry twice on a fresh GitHub runner when no runner was
allocated because of documented capacity constraints, or when Nix installation
fails with the observed `cat: /etc/zshrc: Attribute not found` error before any
updater step runs. A separate Linux workflow checks the failed attempt and its
annotations or logs before requesting a retry. It only accepts this repository's
scheduled or manually dispatched updater on `main`, with at most three total
attempts. Application verification failures and unknown errors remain failures;
retries cannot guarantee runner availability.

Inspect a retry decision without changing GitHub state:

```sh
GITHUB_TOKEN="$(gh auth token)" nix run --no-update-lock-file .#retry-chrome-ci -- \
  --repository futuping/brew-nix-extra --run-id RUN_ID --attempt ATTEMPT
```

Only `--apply` requests a rerun, after rechecking that the same failed attempt is
still current. The workflow executes the trusted `main` branch and never runs
code or artifacts from the triggering checkout.

## Lock consistency

The flake validates that every cask exported from the shared third-party
overlay exists in its own locked `brew-api-extra` catalog. This is a
compatibility check rather than a freshness check: an older catalog is valid
as long as it contains every required cask. Pushes and pull requests run the
standalone check without consumer input overrides:

```sh
nix flake check --all-systems --no-build --no-update-lock-file
```

When adding another catalog-backed cask, add its token to
`overlays/brew-api-extra-cask-tokens.nix`; the shared overlay and lock check
both consume that registry.

The standalone checks apply the actual shared Darwin module and overlay,
force every registered cask's default and available Intel asset variants, compare
the version, source URL, hash and bundle name with the locked catalog, and verify
that existing casks remain in the namespace. The flake's own nixpkgs input
provides these evaluation checks. Nixpkgs 26.11 has dropped x86_64-darwin, so
the Intel variation is evaluated under the Apple Silicon package set; this
checks metadata selection, not a native Intel build.

## Rayburst

`rayburst` is the renamed Motrix Next application. The shared third-party
module exposes it as `pkgs.brewCasks.rayburst`; select only the bare token in
the consumer's cask list. The catalog explicitly pins the requested
4.0.0-beta.2 release while the upstream tap still describes beta.1. Future
beta adoption requires a reviewed registry edit. The original `motrix-next`
entry and focused module remain available for existing consumers.

```nix
modules = [
  inputs.brew-nix-extra.darwinModules.third-party-casks
];

environment.systemPackages = with pkgs.brewCasks; [
  rayburst
];
```

Rayburst uses `Rayburst.app` and a new bundle identifier. It does not import
Motrix Next settings, tasks or history. This module adds package availability;
it does not delete old user data or register browser native-messaging hosts.

## Search

The shared third-party module exposes the author's `driceroland/tap/search`
cask as `pkgs.brewCasks.search`. Select `search` in the consumer's ordinary
cask list. The upstream application requires Apple Silicon and macOS 14 or
later; it does not publish an Intel variant. Version, URL, checksum and these
platform requirements come from the locked `brew-api-extra` catalog.

## Motrix Next

The Motrix Next overlay consumes its metadata from `brew-api-extra`, normalizes
the upstream ad-hoc signature for the complete application bundle, and exposes
the result as `pkgs.brewCasks.motrix-next`.

Import the module once to append the overlay, then manage Motrix Next in the
ordinary system package list:

```nix
modules = [
  inputs.brew-nix-extra.darwinModules.motrix-next
];

environment.systemPackages = with pkgs.brewCasks; [
  motrix-next
];
```

## Shared third-party casks

When a configuration uses catalog-backed casks such as Motrix Next, import the
shared overlay once. It consumes the packages from `brew-api-extra`, preserves
Motrix's signature normalization, and exposes each package as an ordinary
brew-nix cask.

```nix
modules = [
  inputs.brew-nix-extra.darwinModules.third-party-casks
];

environment.systemPackages = with pkgs.brewCasks; [
  motrix-next
];
```

## WeType

The WeType module keeps package metadata in the official Homebrew cask through
brew-nix, then deploys the input method to its required writable system
location at `/Library/Input Methods/WeType.app`.

Import brew-nix before the WeType module:

```nix
modules = [
  inputs.brew-nix.darwinModules.default
  inputs.brew-nix-extra.darwinModules.wetype
];
```

Then enable the input method:

```nix
programs.wetype.enable = true;
```

The module expects `brew-nix.enable = true;` so that
`pkgs.brewCasks.wetype` is available. It installs, upgrades, and removes only
the WeType copy tracked by its ownership marker. After the first installation,
add WeType once in System Settings.
