# Summer App submission and review

Summer Apps are public, supported features. Desktop app backends run in a shared
Node-enabled Electron utility process, with the current user's operating-system
privileges. This is not an OS sandbox: approved apps can affect one another and
access local files. The main process owns native grants and verifies managed
packages before their entries are imported. See the
[utility host](summer-app-utility-host.md) for that boundary. The Summer Developer
Team reviews packages before listing them in the bundled Store registry.

## Official intake

Send a review request through one of these owner-approved channels:

- Discord: <https://discord.gg/MjCjcqPhX3>
- Email: `talshalti1@gmail.com`

Do not send passwords, tokens, private user data, signing keys, or unredacted
logs. There is currently no review-time guarantee or formal appeal workflow.

## What to submit

Submit the package as the same ASAR artifact users will receive. Also provide a
public source repository containing:

- the source code for the submitted version;
- complete build and packaging instructions;
- documentation for the app's behavior, supported operating systems, and
  known limitations.

Use Electron's ASAR tooling to create the package:

```powershell
npx @electron/asar pack app-directory app.asar
```

The submitted ASAR is reviewed and received as-is. A reviewed Store entry pins
the exact package's SHA-256. The separate signed website flow below signs
release metadata and retains the original ASAR bytes without repacking them.

### Signed website installation

The desktop browser can install an optional external Summer App from a
browser-trusted HTTPS publisher. Trust is compiled into
`shared/trustedSummerAppPublishers.json`: it binds publisher identity, exact
website origins, allowed app IDs and Ed25519 public keys. Website-supplied keys
and manifests cannot expand that authority. The initial publisher is Hike Tech
Ltd, limited to `decentralized-git-host` on `https://summerbrowser.com` and
`https://www.summerbrowser.com`.

A website provides an absolute manifest URL on its own HTTPS origin through
the [website API](window-summi-api.md). The browser fetches both metadata and
package without ambient credentials. Every redirect must remain on that exact
origin; HTTP, other ports or hosts, URL credentials and fragments are rejected.
Metadata is capped at 16 KiB and the physical ASAR at 100 MiB. Summer checks the
publisher signature and validity period, exact package size and SHA-256, packed
root `sap.json`, packed main entry, full manifest equality and current desktop
platform before showing native installation confirmation. The verified
publisher, package identity and declared permissions come from that checked
metadata. Confirmation installs the app disabled; enabling remains a separate
browser action.

Release metadata has this envelope:

```json
{"schemaVersion":1,"keyId":"summer-apps-1","payload":"BASE64URL_JSON","signature":"BASE64URL_ED25519"}
```

`payload` is the unpadded canonical base64url encoding of exact UTF-8 JSON bytes.
The Ed25519 signature covers those decoded bytes. The JSON recursively sorts
object keys, retains array order, has no insignificant whitespace and contains
exactly `schemaVersion`, `publisherId`, `manifest`, `downloadUrl`, `sha256`,
`size`, `issuedAt` and `expiresAt`. `manifest` contains the complete `sap.json`;
`sha256` is lowercase hexadecimal and `size` is the physical archive length in
bytes. Times are integer Unix seconds. New installations require unexpired
metadata with at most 30 days between issue and expiry, allowing the issue time
at most five minutes of clock skew. The manifest must declare explicit platform
booleans and use a strict SemVer app version.

The browser retains the exact signed payload and signature with installation
provenance. Main and the utility host recheck current publisher trust, the
physical ASAR digest and complete manifest before importing an installed app.
Metadata expiry prevents new installation; it does not disable an already
installed app while offline. Removing a publisher key or authorization from the
browser's trust catalog blocks subsequent activation. Signed provenance does
not grant built-in status or prove that privileged code is safe.

Updates require the same publisher, requesting origin and app identity with a
higher SemVer precedence. A repeated identical version and digest preserves the
current installation after retained-byte verification. Downgrades, changed bytes
at the same version and changes from local, GitHub or Store installation sources
are rejected. There is no automatic app update service.
The previous signed provenance is reverified before comparing versions, so
tampered metadata cannot lower the installed version. A revoked prior signing
key also blocks website upgrades; recovery needs an explicit migration rather
than silently replacing or removing the existing installation.

Publisher signing uses a dedicated Ed25519 key in the current user's OS
credential vault. Provision or inspect only its public identity with
`node scripts/summer-app-signing-key.mjs init` or `public`; never copy private
key material into source, manifests or logs. Build the optional app and prepare
its metadata with:

```powershell
npm --prefix packages/decentralized-git-host run package
node scripts/sign-summer-app-release.mjs --asar packages/decentralized-git-host/artifacts/decentralized-git-host.asar --output .tmp/git-host-publication --origin https://summerbrowser.com --days 7
```

The signer checks its OS key against the browser-owned public pin and writes
`latest.manifest.json` beside the exact hash-named `.asar`. Preparation does not
publish a website, upload files or release a new browser. Keep publication and
live installation verification as explicit subsequent delivery steps.

### Developer-only GitHub installation

Desktop builds with Developer tools enabled can prepare an app from a public
GitHub repository, latest-release URL, or exact release-tag URL. Summer never
clones or builds repository source. It asks GitHub for the selected published
release, requires exactly one uploaded `.asar` asset, caps the download at
100 MiB, checks its declared size, and verifies GitHub's SHA-256 asset digest
when GitHub supplies one. It then validates the root `sap.json`, current desktop
platform, and declared main entry before showing the install confirmation.

This is a developer convenience, not a review or trust guarantee. The GitHub
repository, TLS download, and asset digest do not prove that the package matches
its public source or that its privileged code is safe. The main process enforces
the Developer tools gate independently of the renderer, and a confirmed package
is installed disabled. Enable it separately only after reviewing the source and
release. GitHub release provenance is retained with the installed record; Summer
does not currently poll GitHub or update the app automatically.

## Current app contract

The current installer requires `name`, `id`, `main`, `version`, and a non-empty
`type` array. The intended future direction is that only `name` should be
required, but changing identity fields safely requires an explicit migration
because app IDs currently anchor routes, settings, secrets, widgets, and
replacement behavior.

`name` is also the required compatibility fallback for the app's display name.
An app may provide translated names with `localizations`, keyed by BCP 47
language tags:

```json
{
  "name": "Review Example",
  "localizations": {
    "he": {"name": "דוגמת סקירה"},
    "ar": {"name": "مثال للمراجعة"}
  }
}
```

Summer resolves the exact active locale, then its base language, then `name`.
Older hosts that do not use `localizations` continue to show `name`, so it must
remain meaningful and must not be removed. Localized names affect display only:
do not translate or change `id`, which remains the stable authority for routes,
settings, permissions, stored data, updates, and uninstall. Reviewers should
check each submitted translation and may ask for unreviewed or misleading
entries to be removed.

Manifest roles describe how Summer should host and present an app, and
communicate that role to the user. They are not permission boundaries. Most
legacy manifest permissions remain disclosures because installed app modules
run in Summer's privileged main process. The API bridge is an exception:
`permissions.apis` is enforced before `context.loadAPI()` resolves a provider.

`version` is the user-visible app release. Each declaration under `apis` has an
independent `major.minor` contract version returned to consumers. The legacy
top-level `apiVersion` field remains metadata and is not negotiated. Breaking
API changes require a new ID or major version and an explicit compatibility
plan; Summer's general target remains roughly three months before a deprecated
public contract is removed.

Every new app must set all six `platforms` booleans in `sap.json`: `windows`,
`ios`, `macos`, `linux`, `android`, and `any`. A missing declaration supports
Windows, macOS, and Linux only for compatibility with older packages. A host
requires its matching value to be exactly `true`, unless `any` is `true`; `any`
enables every named host.
The declaration is a claim, not proof of compatibility, so the documentation
and review request must name the operating systems and host versions actually
tested. Navigation inside an app is the app's responsibility.

### Minimal reviewed source shape

```text
review-example/
|-- sap.json
`-- main.mjs
```

```json
{
  "name": "Review Example",
  "localizations": {
    "he": {"name": "דוגמת סקירה"},
    "ar": {"name": "مثال للمراجعة"}
  },
  "id": "review-example",
  "main": "./main.mjs",
  "version": "0.1.0",
  "description": "A minimal offline page for source-level testing.",
  "platforms": {
    "windows": true,
    "ios": false,
    "macos": true,
    "linux": true,
    "android": false,
    "any": false
  },
  "type": ["SummerApp"],
  "tags": ["summer:apps"],
  "keywords": ["example", "offline"]
}
```

```js
export function activate() {}

export function deactivate() {}

export async function serve(request) {
  const url = new URL(request.url);
  if (url.pathname !== "/") return new Response("Not found", {status: 404});
  return new Response(
    "<!doctype html><meta charset=\"utf-8\"><title>Review Example</title><h1>Review Example</h1>",
    {headers: {"content-type": "text/html; charset=utf-8"}},
  );
}
```

## Eligibility and review

Packages are eligible unless they are harmful or unlawful. The review is
performed by the Summer Developer Team and is proportional to the app's
complexity and the developer's experience. Review evidence normally includes
the source code, reproducible build instructions, documentation, and reasonable
behavior checks.

The review asks:

1. Does the submitted ASAR correspond to the provided source and build steps?
2. Does the app do what its documentation says?
3. Does it comply with applicable law?
4. Does it avoid harmful, deceptive, or abusive behavior?
5. Are its platform limits and privileged capabilities disclosed clearly?

`verified` means the Summer Developer Team reviewed the app. Installed copies
receive this label only when their browser-owned Store provenance matches the
current reviewed registry package and the retained archive digest has been
checked. A same-ID developer or GitHub package does not inherit the label.
Built-in identity comes from the canonical bundled package, never a manifest's
`builtin` claim. `featured` means
the team genuinely recommends it for the particular Summer user who will see
the recommendation. Neither flag creates a sandbox or guarantees that an app is
free of defects.

## Registry and lifecycle

`public/appregistry.json` is the Store discovery catalog bundled with Summer.
Its top-level version is bookkeeping for maintainers. Remote package entries
require an `expectedSha256` field containing the 64 hexadecimal characters of
the exact ASAR reviewed by the Summer Developer Team. Obtain this digest from
the reviewed artifact, not from a new download at installation time. An entry
without a reviewed digest remains discoverable but cannot be installed; the
native error dialog explains that the reviewed package is unavailable. The
current remote listings remain unpinned pending that review evidence.

Use `games` or `utilities` as the registry `category` for those listings. The
Apps Store displays their translated labels in app details and presents other
category values as supplied.

The browser accepts only an app ID from Store UI, resolves its URL, version and
digest from the bundled registry, and asks for native confirmation before a
bounded, credential-free HTTPS download. It rejects digest, manifest ID,
version and main-entry mismatches, rechecks the requester after asynchronous
work, and installs the archive disabled. Enabling third-party code requires a
separate native warning. Bundled offline installs keep their existing path.
Managed Store and GitHub ASAR bytes are checked again immediately before main
module loading; GitHub digest provenance does not imply Summer review.

- `updateUrl` is metadata; Summer does not yet provide an automatic third-party
  app updater.
- Replacing a managed package must preserve its installation source and, for
  GitHub releases, its repository. Store packages also bind the reviewed ID and
  version. Settings and protected secrets are preserved, but Store and GitHub
  installs remain disabled after replacement. Canonical bundled packages can
  still replace a conflicting package. Retained managed archives use their
  installed digest for execution; a later registry change is not automatic
  remote revocation.
- Removing an entry from a future Store catalog does not remotely uninstall an
  already installed copy.
- User uninstall removes the local app record, settings, and loaded app.

If an app becomes harmful or seriously broken, the immediate response is to
investigate and fix the underlying problem, publish a corrective update when
possible, and remove it from the Store when appropriate. Summer does not
currently have automatic remote revocation or denylist enforcement.

## Platform notes

- Windows is distributed through the Microsoft Store.
- macOS support is currently in the workshop stage and targets the Mac App
  Store. The target is feature parity except for Widevine at first, subject to
  change as the Store work develops.
- Linux support is planned.
- No public portable builds are currently offered.

These statements describe direction, not a guarantee that an app has been
tested on every platform.

## Review preparation worksheet

```markdown
# Summer App review preparation

- Source repository, commit, and local build steps:
- App ID, version, roles, and exact Summer build tested:
- Runtime files and privileged capabilities actually used:
- Network destinations and data handled, or none:
- License and third-party assets/dependencies:
- Sanitized screenshots and known limitations:
- Install, activation, routing, failure, cleanup, and uninstall results:
- Reviewer questions and follow-up:
```

Questions about the process can be sent through the same Discord or email
channels listed above.
