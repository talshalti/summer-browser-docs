# `window.summi` website API

Summer exposes `window.summi` to the top-level document of ordinary HTTP and
HTTPS pages in normal mapped browser tabs. The API is not exposed to iframes,
`data:` pages, Summer internal pages, or other URL schemes. Standalone HTTP(S)
popups currently receive the session preload but are not mapped Summer tabs, so
their calls are rejected; treat popup use as unsupported.

Most methods are an implemented, per-request consent surface. Git peer access
additionally uses Summer's persisted website permissions as described below;
other methods have no remembered Allow, Block, or revoke state. Registration
calls do not prompt. Open and cross-tab requests
normally prompt, with the same-tab shortcuts described below.

## Availability and profile scope

| Context | Result |
| --- | --- |
| Top-level HTTPS page in a normal Summer tab | API exposed and calls accepted |
| Top-level HTTP page in a normal Summer tab | API exposed for legacy methods; `loadAPI()` is rejected |
| Any iframe, including same-origin | API absent and main-process calls rejected |
| `summer:`, `sap:`, `file:`, `data:`, `about:`, or another scheme | API absent |
| Standalone top-level popup | Property may be injected, but calls are rejected; unsupported |
| Normal persistent profile | Registrations are kept in this browser process only |
| Separate `--instance-id` profile | Separate process-memory registry; no cross-instance discovery |
| Private or guest mode | No separate supported private/guest tab mode exists today |
| Another browser | API normally absent; keep a standard website fallback |

Feature-detect the global and every method used. Use HTTPS for real
integrations even though the current runtime also exposes the API on HTTP pages.

```js
const api = window.summi;
if (!api || typeof api.requestOpenWebsite !== "function") {
  // Keep the website's normal link or in-page behavior.
}
```

## Public contract

The authoritative declaration is [`types/summi.d.ts`](../types/summi.d.ts).
Summer does not yet publish a separate type package.

```ts
interface SummiWebsiteApi {
  loadAPI(apiId: "extensions"): Promise<SummiExtensionsApi | null>;
  loadAPI(apiId: "captainword"): Promise<SummiCaptainWordApi | null>;
  loadAPI(apiId: "apps"): Promise<SummiAppsApi | null>;
  loadAPI<ApiType extends object = object>(apiId: string): Promise<ApiType | null>;
  resumeAPI<ApiType extends object = object>(apiId: "summer-mesh-git-v1"): Promise<ApiType | null>;
  requestOpenEmail(email: string): Promise<boolean>;
  requestOpenService(serviceName: string): Promise<SummiActiveServiceHandle | null>;
  requestOpenWebsite(url: string): Promise<boolean>;
  registerActiveService(definition: {
    name: string;
    methods: Record<string, (...args: any[]) => any>;
  }): Promise<boolean>;
  registerEmailHandler(email: string): Promise<boolean>;
}

interface SummiExtensionsApi {
  readonly id: "extensions";
  readonly name: "Extensions";
  readonly version: "1.0.0";
  readonly provider: Readonly<{id: "summer-browser"; name: "Summer Browser"}>;
  readonly methods: readonly ["suggestExtension"];
  suggestExtension(extensionId: string): Promise<boolean>;
  call(method: "suggestExtension", extensionId: string): Promise<boolean>;
}

interface SummiCaptainWordApi {
  readonly id: "captainword";
  readonly name: "Captain Word";
  readonly version: "1.0.0";
  readonly provider: Readonly<{id: "summer-browser"; name: "Summer Browser"}>;
  readonly methods: readonly ["requestPersistence"];
  requestPersistence(request: {
    id: string;
    items: Array<{
      type: "direct" | "search";
      triggers: string[];
      image?: string;
      url: string;
    }>;
  }): Promise<"created" | "updated" | "unchanged" | null>;
}

interface SummiActiveServiceHandle {
  readonly name: string;
  readonly methods: Readonly<Record<string, (...args: unknown[]) => Promise<unknown>>>;
  call(method: string, ...args: unknown[]): Promise<unknown>;
}
```

Normal policy refusals use coarse `false` or `null` results. IPC failures,
expired service connections, provider exceptions, timeouts, and serialization
failures may reject, so production callers still need `try`/`catch`.

## Consent behavior

- `registerActiveService` and `registerEmailHandler` register a service without granting browser action authority.
- Ordinary `loadAPI` calls require transient user activation. Git uses its normal
  remembered website permission without a page-specific connection action.
  Installed Summer App APIs prompt
  before returning a short-lived package-backed proxy. The browser-provided
  `extensions` and `captainword` APIs skip that preliminary prompt because their
  methods show the browser-owned review flow and require fresh activation too.
- `requestOpenWebsite` prompts for every valid request.
- `requestOpenEmail` normally prompts before switching or opening. It returns
  `true` without a prompt if the requesting tab is already the exact live custom
  handler or matches the inferred provider hostname.
- `requestOpenService` normally prompts before switching and issuing a handle.
  A tab requesting its own registered service receives a handle without a
  prompt.
- One prompt may be pending per requesting WebContents/tab. Two tabs from the
  same origin can each prompt, while a second request in one tab is refused.
- A notification closes after five idle seconds. Pointer, keyboard, wheel, or
  click activity refreshes that timer.
- Approval for a service handle covers every method advertised by that handle;
  calls do not prompt again during the handle's lifetime.

Website prompts show requester and target hostnames. Service prompts show the
requester and registered-service hostnames. Email prompts show the full
requested address plus a provider label or custom-handler hostname. No prompt
shows a complete destination URL, authenticated page or account identity, or
method-level grant. Hostnames omit scheme, port, path, and query, so HTTP and
HTTPS pages or alternate ports on the same hostname look identical.
A visible prompt is not currently cancelled or rebound when its requester
navigates or closes, so prompt text is not proof that the original page remains
live when the user acts.

## Email routing

### Request an inbox

```js
export async function openInbox(email) {
  const api = window.summi;
  if (!api) return {supported: false, opened: false};

  try {
    return {supported: true, opened: await api.requestOpenEmail(email)};
  } catch {
    return {supported: true, opened: false};
  }
}
```

Summer maps known domains to their webmail hosts, including Gmail, Outlook,
Yahoo Mail, iCloud Mail, Proton Mail, Fastmail, Zoho Mail, AOL Mail, Yandex
Mail, GMX Mail, and Mail.com. Unknown domains fall back to
`https://mail.<domain>/`.

An existing provider tab is matched by hostname, not by signed-in account, and
only inside the same privacy session. Summer can focus the provider tab's owning
window rather than creating a duplicate in the requester's window. A `true`
result means Summer was already at a matching tab or completed an approved
switch/open action; it does not prove that the requested account is signed in or
that the destination finished loading.

Browser-owned `mailto:` handling reuses saved autofill email only in normal
windows. Summer asks which profile to use when multiple distinct addresses
exist, and closing that chooser cancels the action. Gmail and Outlook currently
have reviewed compose handlers that receive the complete normalized `mailto:`
URI. Other known providers, unknown domains, invalid or missing profile data,
and private windows use the operating-system mail handler. Browser-owned
`mailto:` handling never trusts a custom Summi email registration.

On Windows, a packaged Summer installation also registers as an available
`mailto:` handler. The user must still select it in Windows Default Apps. An
externally activated mail link uses the same saved Gmail or Outlook compose
route. If that route is unavailable, Summer shows a bounded notice and never
delegates the URI back to itself.

### Register a custom inbox

```ts
export async function registerThisInbox(email: string): Promise<boolean> {
  const api = window.summi;
  if (!api) return false;

  try {
    return await api.registerEmailHandler(email);
  } catch {
    return false;
  }
}

void registerThisInbox("support@company.example");
```

Custom handlers are available only for unknown providers. They match one exact
address case-insensitively, not an entire domain. A later eligible tab can
silently replace the same address registration. Register after every document
load and keep a normal email link as the fallback.

## Website requests

```js
export async function openHelpWebsite() {
  const api = window.summi;
  if (!api) return {supported: false, opened: false};

  try {
    const opened = await api.requestOpenWebsite("https://example.com/help");
    return {supported: true, opened};
  } catch {
    return {supported: true, opened: false};
  }
}
```

The destination must be a 1â€“4096 character absolute HTTP or HTTPS URL without
an embedded username or password. Plain hostnames, script URLs, and Summer
internal schemes are rejected. A `true` result means the approved tab-opening
action ran, not that the page loaded successfully.

## Browser-provided Extensions API

An extension publisher can ask Summer to show the same browser-owned install
recommendation used on Chrome Web Store pages and curated official sites:

```js
installButton.addEventListener("click", async () => {
  const extensions = await window.summi?.loadAPI("extensions");
  const shown = await extensions?.suggestExtension(
    "jldhpllghnbhlbpcmnajkpdmadaolakh"
  );
  if (shown === false) {
    // Keep the normal Chrome Web Store link available.
  }
});
```

Both `loadAPI("extensions")` and `suggestExtension()` require current transient
user activation in a top-level HTTPS page. The ID must be one exact lowercase
32-letter Chrome extension ID (`a` through `p`). `true` means the recommendation
visibly opened; `false` covers invalid input, stale/private/background callers,
an unavailable manager, an installed extension, rate or snooze policy, another
prompt, and notification failure. It does not mean the user chose to install.

The website supplies only the extension ID. Notification names come from
Summer's browser-owned catalog when known; arbitrary website text, icons, URLs,
and install packages are never accepted. The immutable proxy carries no install
authority, and every call is revalidated in the main process. **Review &
install** still mints the short-lived single-use manager token, downloads the
signed Web Store package through the existing path, opens the normal requested-
access review, and requires a second explicit confirmation. **Not now**, the
30-day snooze, the profile opt-out, proactive-tip budgets, private-window
exclusion, and already-installed suppression are shared with automatic
recommendations.

## Browser-provided Captain Word API

An HTTPS website can offer static address-bar routes that remain useful after
the website's tab is closed. Call the API from a visible user action:

```js
addToSummerButton.addEventListener("click", async () => {
  const captainWord = await window.summi?.loadAPI("captainword");
  const result = await captainWord?.requestPersistence({
    id: "youtube",
    items: [
      {
        type: "direct",
        triggers: ["youtube", "yt"],
        url: "youtube.com"
      },
      {
        type: "search",
        triggers: ["youtube", "yt"],
        url: "https://www.youtube.com/results?search_query=%%"
      },
      {
        type: "direct",
        triggers: ["youtube shorts", "yt shorts"],
        url: "https://www.youtube.com/shorts/"
      }
    ]
  });
  if (!result) {
    // Keep the website's ordinary navigation and search controls available.
  }
});
```

The spellings are `loadAPI` and `requestPersistence`. `loadAPI("captainword")`
returns a frozen browser-created proxy without prompting. The persistence call
requires fresh transient activation and opens a browser-owned review containing
the browser-derived requester hostname plus every trigger and destination. A
changed registration is reviewed again; an identical registration returns
`"unchanged"` without another prompt. `"created"` or `"updated"` means the
reviewed snapshot was saved. `null` covers invalid data, refusal, stale or
private callers, an unavailable canonical Captain Word package, quota or
storage failure, and a changed page while the review was open.

Registrations are owned by the exact HTTPS origin plus the normalized `id`.
Another origin cannot replace them. Each request accepts 1–16 items and each
item accepts 1–8 bounded triggers. A direct URL may be an HTTPS URL or a bare
host that Summer upgrades to HTTPS. A search URL must be HTTPS and contain
exactly one `%%`, which receives the percent-encoded text after the trigger.
Destinations must match the requesting hostname; only an optional leading
`www.` is treated as equivalent. Credentials, other schemes, unknown fields,
duplicate type/trigger pairs, and unrelated destinations are rejected.

Omit `image` to let Captain Word resolve and cache the destination's normal
artwork. To prevent a persisted entry from becoming a tracking request after
the source site closes, website-supplied images are limited to bounded base64
PNG, JPEG, or WebP data URLs; live remote image URLs are rejected.

Exact direct triggers win before searches, and the longest trigger wins. Thus
`youtube shorts` opens Shorts rather than searching YouTube for `shorts`.
Partial direct matches can display completion cards but never take over Enter.
The saved item is ordinary static data: Captain Word never calls the source
website, receives its cookies, or runs website JavaScript. Users can review the
source, triggers, and destinations in Captain Word's panel in Summer Settings,
then remove the website extension there. Removal revokes every registered ID
owned by that exact origin. Right-clicking one of its suggestions and choosing
**Remove** provides the same origin-wide revocation path.

## Summer App APIs

For API IDs other than the browser-provided `extensions` and `captainword` APIs,
`loadAPI(apiId)`
resolves one exact API declared by an enabled installed Summer App. It returns
`null` when the ID is invalid, missing, disabled, ambiguous, incompatible, not
website-enabled, refused, or not registered during provider activation. Summer
never enumerates APIs or installs a missing provider.

```js
button.addEventListener("click", async () => {
  const ai = await window.summi?.loadAPI("summer-ai-adapter");
  const result = await ai?.generate("Explain this in one paragraph.");
  if (result) output.textContent = result.text;
});
```

Only top-level HTTPS pages in normal mapped tabs may load an API. The preload
requires current transient user activation except for the browser-authorized
Git website permission described below. Consent identifies the requesting
hostname, API, and providing Summer App. The provider declaration must include
the `website` audience.

The returned object is a frozen browser-created RPC proxy containing direct
method aliases, `call(method, ...args)`, the API ID and version, and provider
identity. It contains no provider JavaScript, module reference, Electron object,
IPC channel, credentials, or browser authority. Ordinary handles expire after five
minutes and are bound to the requester tab and origin. The authenticated bundled
Mesh Git API uses the document lifetime described below. Calls use bounded cloned
JSON values and fail after navigation, provider replacement, disablement,
uninstall, timeout, overload, or cancellation.

The complete package declaration, provider, app-consumer, validation, and
lifecycle contract is documented in
[`summer-app-apis.md`](summer-app-apis.md).

## Signed website app installation

An approved publisher website can use Summer's browser-owned `apps` API:

```ts
installButton.addEventListener("click", async () => {
  const apps = await window.summi?.loadAPI("apps");
  if (!apps || apps.provider.id !== "summer-browser") return;
  const result = await apps.requestInstall(`${location.origin}/api/apps/git-host/manifest`);
  if (result.status === "installed") {
    // The user enables the app separately in Summer's Apps settings.
  }
});
```

Both loading the API and requesting installation require transient user
activation on a top-level HTTPS page. Main independently requires the mapped,
active normal tab, owning window, requesting frame and current document. Only
origins and app identities in Summer's bundled publisher catalog are eligible.
The page supplies one same-origin HTTPS manifest URL, never a public key,
filesystem path, command or manifest object.

Summer verifies the browser-pinned Ed25519 signature, canonical release payload,
validity period, bounded package size, physical SHA-256, complete packed app
manifest and current platform. Only then does its native confirmation show the
verified publisher, website, version and permissions. Successful installation
leaves the app disabled. Navigating, closing the page or switching tabs cancels
the request and closes pending confirmation. See
[Summer App submission](summer-app-submission.md) for the release envelope and
publisher signing workflow.

`requestInstall()` returns `installed`, `already-installed`, `cancelled`,
`denied`, `unavailable` or `failed` in a `status` field. Failed results use a
coarse `conflict` or `verification-failed` code. An existing developer, Store or
GitHub installation is never silently converted. Do not retry refused requests
without another explicit user action.

### Read the installed GitM Host version

On `https://summerbrowser.com`, an active regular tab can call
`apps.getGitMHostVersion()` after the user clicks a control. Feature-detect the
method on older Summer versions. The method reads the browser's local
registration for GitM Host, including disabled installations. Results are
`{status: "installed", version}`, `{status: "not-installed"}` or
`{status: "unavailable"}`. The lookup accepts no arguments and performs no
network request or installation. The version describes the local registration
and carries no publisher verification.

## Git over Mesh

`loadAPI("summer-mesh-git-v1")` requests a narrow API from Summer's exact bundled
Mesh app. The requesting top-level HTTPS page must be active in a regular tab.
Git alone may request this normal website permission automatically, without a
page-specific Connect button or transient user activation. Mesh must already be
active with network consent; this API never enables Mesh or grants that consent.
Recipients do not install the separate Git Host app.

The browser-owned permission prompt asks **Allow this website to contact peers
about Git on your behalf?**, showing the exact HTTPS origin, full current public
Mesh identity, and the scope of Git operations permitted by each host. The
approved handle belongs to that tab/document, origin, selected Mesh profile,
public identity and runtime generation. Navigating, including reloading,
cancels that handle immediately. The **Git peer access** website permission
remembers approval separately, for the exact HTTPS origin and approved Mesh
profile/identity, in Summer's browser-owned permission store. There is no
five-minute timeout. Switching tabs does not revoke it. Requests made while the owning
tab/window is inactive are rejected without discarding the grant, and are never
automatically retried. Existing host and branch permissions apply to every call.

Permission remains saved across refreshes and browser restarts until it is
changed in Summer's website permission settings. The website obtains its API
automatically on load and when returning to the active tab. There is no website
Connect/Reconnect/Disconnect workflow. Ask can display Summer's browser-owned
permission prompt at most once in a document; canceling, hash navigation, focus
changes and a later Settings revocation cannot cause repeated prompts in that
same document. A fresh document may ask again when permission is Ask. Deny
prevents access and prompting; Give reuses the approved origin/identity.

Only the exact bundled Mesh Git proxy additionally exposes the frozen,
browser-created `connection` control:

```ts
git.connection.lifetime; // "document"
await git.connection.disconnect(); // Reset this website's permission and abort its calls.
```

For compatibility, the native disconnect control resets the origin's Git permission to Ask
(preserving an existing Deny),
clears its remembered identity binding and revokes its active handles across
tabs, aborting calls. An iframe, private context or another origin cannot revoke
that website's permission. Settings changes to Ask/Deny, removing the permission,
or global Deny also revoke active access. Global Give alone does not grant use
of a cryptographic identity: the first approval for that identity is still needed.
Ordinary Settings Give without a remembered identity likewise needs that approval.

After refresh, a website can acquire a fresh document-bound handle without a
prompt or user gesture using only the narrow Git resume API:

```ts
const git = await window.summi?.resumeAPI?.("summer-mesh-git-v1");
if (git) {
  const {identity} = await git.context();
  // Restore read navigation, never automatically resubmit a mutation.
}
```

Resume returns null unless that exact origin has Give for the same currently
selected Mesh profile/identity. It cannot prompt, turn on Mesh, grant network
consent, use a background/private/unmapped tab, or load an arbitrary app API.
Mesh identity/runtime changes, consent withdrawal and provider shutdown still
revoke live handles. A saved website grant can resume only after trusted Mesh
is active again with the approved identity. No grant or handle is held in website
cookies or local storage. Old document handles never become valid again.

Older builds omit `resumeAPI` and may also omit the disconnect control or retain
the former five-minute timeout; websites must feature-detect these capabilities.
Other named Summer App APIs keep their existing proxy members and five-minute
limit, including providers with a method named `connection`.

```js
connectButton.addEventListener("click", async () => {
  const git = await window.summi?.loadAPI("summer-mesh-git-v1");
  if (!git) return;
  const {identity} = await git.context();
  // Display identity before offering the separate Request access action.
  const preview = await git.preview({invitationUrl});
  // A subsequent explicit request action can call:
  // git.requestAccess({invitationUrl, expectedCurrentMesh: identity, name: "Dana"})
});
```

The methods are:

| Method | Arguments | Result |
| --- | --- | --- |
| `context()` | None | `{identity}`; the current public Mesh identity |
| `preview()` | `{invitationUrl}` | `{identity, hostAddress, name, state}` |
| `requestAccess()` | `{invitationUrl, expectedCurrentMesh, name?}` | Same state result; sends the confirmed current identity, never an arbitrary claimed identity |
| `readRepository()` | `{hostAddress, shareId, repositoryId?, operation, ref?, path?, query?, limit?, offset?}` | The bounded repository read result described below |
| `publicRepositories()` | `{hostAddress, shareId}` | `{repositories: [{id, name, branchCount, head?, cloneUrl, public: true}]}` from the host's separate public directory catalog |
| `readPublicRepository()` | Same read input, requiring repository ID and operation `refs`, `commits`, `tree`, `blob` or `files` | The ordinary bounded read result, with public-directory eligibility checked by the host in that same request |
| `pullRequests()` | `{hostAddress, shareId, repositoryId, publicOnly?, operation, ...operationFields}` | Bounded peer-hosted PR list, detail or comparison; available in API version 1.1 |
| `issues()` | `{hostAddress, shareId, repositoryId, publicOnly?, operation, ...operationFields}` | Bounded peer-hosted issue list/detail and revision-bound mutations; available in API version 1.2 |
| `branches()` | `{hostAddress, shareId, repositoryId, publicOnly?, operation, ...operationFields}` | Bounded branch catalog and OID-checked deletion; available in API version 1.3 |
| `repositorySettings()` | `{hostAddress, shareId, repositoryId, operation, ...operationFields}` | Private, capability-scoped repository settings; available in API version 1.4 |

Invitation URLs use `sap://mesh/git-invite/<current-period-host-identity>/<token>`.
States are `open`, `pending`, `declined`, `paused`, or `approved`. An approved
result additionally contains `{shareId, repositoryId, cloneUrl}`. Names are
bounded plain text; render every remote string as text, never HTML.

Repository operations are `repositories`, `refs`, `commits`, `tree`, `blob`, and `files` (API 1.6).
The catalog accepts only host address, share ID and operation; other operations
require a repository ID. Reads accept applicable literal `ref`, repository-relative
`path`, `limit` (1–100), and `offset` (0–100000). Native host validation remains
authoritative. Result shapes match the [host JSON API](decentralized-git-host.md#api-for-the-separate-website):

- Catalog: `{repositories: [{id, name, branchCount, head?, cloneUrl}]}`.
- Refs: `{refs: [{name, objectId, type, kind}]}`, with branch/tag kinds.
- Commits: `{commits: [{id, parents, author, date, subject}], offset, limit}`.
- Tree: `{entries: [{name, path, type, id, mode, size?, previewable?}], ref, path}`. Only the first regular README in a directory page may carry the optional boolean; native classification adds at most one bounded 96 KiB blob read and returns no contents.
- Blob: `{text, size, mode, ref, path}`; at most 96 KiB of UTF-8 text, with regular-file mode.
- Files: `{ref, files: [{path, id, mode}], offset, limit, total, truncated}`. Requires an explicit commit OID in `ref`, rejects `path`, and accepts only an optional trimmed case-insensitive `query` substring (80 characters/320 UTF-8 bytes). Only regular-file paths are returned, never contents or links. See the [scan limits](decentralized-git-host.md#repository-reads): `total` is a lower bound when `truncated` is true.

API 1.6 catalog rows may also contain `access`, `pushBranches` and
`capabilities: {fileSearch, fileHistory}`. These are optional for compatibility;
public discovery always reports Read when access metadata is present. File
history uses `commits` with a literal `path`; matching authoritative `{ref, path}`
must be returned, so an older host that ignores the path is not accepted as file
history. Empty-path whole-repository log behavior stays unchanged. Search requires
a pinned commit, and a caller can pin other content/history reads to the same OID.

The provider validates and copies only these fields from host responses and
generates clone URLs itself. Invalid input, host rejection, unavailable
connectivity, stale consent or malformed responses reject with coarse errors.
The facade exposes no raw HTTP, arbitrary service/path forwarding, sockets,
filesystem access, local repository administration or Git push operation.

Each remote website request carries its browser-created origin. The host owner
must approve that exact HTTPS origin in Git Host Settings for reads, issues, pull requests
and invitation requests; repository publication/ACL and actual authenticated Mesh
peer identity are still authoritative. This API uses BAR inside bundled Mesh,
so website JavaScript does not fetch localhost or receive a general Mesh API.
The tool clone URL is for an ordinary Git client while Summer is running.

`publicRepositories` accepts only a current canonical 90-day host identity and
opaque share ID. It uses a fixed public endpoint and rejects rows without the
exact public marker; it never derives public listings from repositories merely
readable through the caller's private grants. Directory publication belongs to
the local host app's separate app-only signing API, not this website permission.
See [public directory listing proofs](git-public-directory-protocol.md) for the
reference-only directory, expiry, withdrawal and ownership contract.
Public-directory browsing must use `readPublicRepository` for every content read.
It uses fixed `/api/v1/public-repositories/{id}/{operation}` paths and never
falls back to `readRepository`. A prior catalog response is not authority for a
later read: the host may have paused, unlisted or made the repository private
between requests, even when the peer separately retains private read access.

### Peer-hosted issues

Feature-detect `git.issues`. The native Git consent explains issue management;
host-side identity, origin and repository grants remain authoritative. The
website keeps issue content, identities and drafts in client memory, using no
server action, upload endpoint, telemetry, URL parameters or persistent cache.
`publicOnly: true` is required for every operation opened from the directory;
public eligibility is checked again by the host and never falls back to private
access. Payloads travel only through Summer's fixed authenticated peer service.

```js
const result = await git.issues({hostAddress, shareId, repositoryId,
  operation: "list", state: "open", query: "sharing", label: "Bug", limit: 25, offset: 0});
const detail = await git.issues({hostAddress, shareId, repositoryId,
  operation: "get", id: result.issues[0].id});
// Run mutations only in response to explicit user actions.
await git.issues({hostAddress, shareId, repositoryId, operation: "comment",
  id: detail.issue.id, revision: detail.issue.revision, body: "Reproduced on my peer."});
```

Operations are `list`, `get`, `create`, `comment`, `edit`, `state`, and `labels`.
List returns `{issues, offset, limit, total, permissions: {canCreate}}`. Other
operations return `{issue, permissions: {canComment, canEdit, canClose, canReopen,
canLabel}}`. Summaries contain ID, repository ID, title, authenticated author,
timestamps, revision, state and labels; detail adds description and comments.
All mutations except creation require a current revision. Labels are writer-only;
an explicitly approved reader can create/comment and manage their own issues.
Public read alone grants no mutation permission. See the
[host issue contract](decentralized-git-host.md#issues-app-040) for request fields,
limits, filtering and permission rules. PR and issue boundaries share pure
validation helpers and fixed transport construction; neither exposes arbitrary
HTTP paths, services, claimed actors or host storage internals.

### Peer-hosted pull requests

Feature-detect `git.pullRequests` before offering PR actions. All payloads travel
through the browser's fixed Git service to the selected hosting peer. They must
not be sent to a website server, server action, telemetry service or persistent
browser storage. Keep the host/repository selection, PR data and drafts in
client-component memory. Use `publicOnly: true` for every operation opened from
the public directory; this selects a separate path with current public/listed
policy checks and no private fallback.

Operations are `list`, `get`, `diff`, `create`, `comment`, `review`, `state`, and
`merge`. Branch names are exact short names such as `main` or `feature/docs`, not
`refs/heads/main` or arbitrary revision expressions. The browser constructs all
methods, paths, headers and JSON bodies; a caller cannot supply a claimed author
or an HTTP endpoint. The host attributes writes to the authenticated Mesh peer.

```js
const page = await git.pullRequests({hostAddress, shareId, repositoryId,
  operation: "list", state: "open", limit: 25, offset: 0});
const detail = await git.pullRequests({hostAddress, shareId, repositoryId,
  operation: "get", id: page.pullRequests[0].id});
// Creation, comments, review, state changes and merge require explicit UI actions.
// A merge uses a fresh diff's exact source/target OIDs plus detail.pullRequest.revision.
```

List results are `{pullRequests, offset, limit, total, permissions:{canCreate}}`.
Summaries contain identity-bound authors, branch/OID pairs, timestamps, revision
and state. Detail and mutation results are `{pullRequest, permissions}`; the PR
adds `description`, `comments` and `reviews`, and merged records add `mergeOid`.
Detail permissions are `canComment`, `canReview`, `canClose`, `canReopen`, and
`canMerge`. Diff results contain `{comparison:{sourceOid,targetOid,mergeBaseOid,
diff,truncated}}`. Only declared fields cross the facade. Native receipt paths,
local paths, internal merge intents, tokens and credentials are withheld.

Mutation fields, policy, limits and failure/retry behavior are documented in
[host pull requests](decentralized-git-host.md#pull-requests-app-030). Fixed error
messages distinguish stale data, conflicts, permission denial, limits and
uncertain results; arbitrary host errors are never passed to website code.
Since API 1.3 / host app 0.5.0, `pullRequests` also supports `operation: "reviewers"`
with `{id, revision, reviewers: string[]}`. Only target-branch writers or the
verified host can manage assignments. Only assigned reviewers may submit decisive
reviews. Detail adds `reviewers`/`reviewerRevision` on the PR, optional
`assignmentRevision` on reviews, and top-level `reviewerCandidates` (up to 33,
visible only to authorized assignment managers) and `mergeRequirements`.
Permissions additionally expose `canAssignReviewers` and `canMergeTarget`;
`canMerge` is true only when both target write authority and current protection
requirements pass. Required review covers all assigned reviewers, at least one.
The host's Mesh identity follows the same rules. Unprotected branches retain
advisory review behavior.

`mergeRequirements` includes rule booleans, required/current approval counts,
current source/target OIDs or null, assigned reviewer statuses, a Unix-seconds
`expiresAt`, and closed blocker codes. Websites must display this host result
rather than derive eligibility from historical comments or reviews. Fetch fresh
detail and diff before confirmation, require their OIDs to match, and submit the
current revision plus both OIDs. Missing/expired protection metadata cannot imply
merge readiness. See [branch protection](decentralized-git-host.md#protected-branches-and-assigned-reviewers-app-050)
for exact rules, identity lifetime, revocation and native write barriers.

`repositorySettings()` (API 1.4+) accepts the same private repository scope with
`operation: "get"`, returning `{repositoryId, revision, permissions, groups}` and
capability-scoped sections. `permissions` contains `manageAccess`, `manageSharing`
and `manageProtection`; `groups` contains only this actor's matching group names.
`sharing` contains `published`, `publicRead`, `directoryListed`; `grants` contains
up to 32 `{identity, access, name?, branches?, settingsManaged}` entries;
`protection` contains `{rules, available, invalid}` with up to 32 exact rules.
Sections without the corresponding permission are withheld.

API 1.5 additionally returns `accessGroups` (up to eight ordinary Git access groups)
and `accessGroupsInvalid` for Manage access callers. Each group contains
`{id, name, access, branches?, members}` and only existing approved identities may
be members. Grant rows retain direct baseline values and add `effectiveAccess`,
`effectiveBranches?` and `groupIds`, describing the additive result of direct and
group grants. Effective branch unions remain bounded to 32. These fields are
absent on older hosts; absence must not be interpreted as a validated empty group
configuration. Host-appointed administrator groups remain separate and readonly
to the website.

Settings mutation operations require `revision` plus these closed fields:

| Operation | Fields |
| --- | --- |
| `sharing` | `published`, `publicRead`, `directoryListed` booleans |
| `grant` | `identity`, `access: "read" \| "write"`, optional `name`, optional exact `branches` for Write |
| `grant-remove` | `identity` |
| `access-group` (1.5) | optional `groupId`, `name`, `access`, optional exact Write `branches`, `members` |
| `access-group-remove` (1.5) | `groupId` |
| `protection` | `branch`, `requirePullRequest`, `requireReviews`, `preventDeletion` booleans |
| `protection-remove` | `branch` |

Mutations return the current authorized settings snapshot. Requests cannot target
public repositories through the public-only route, assign settings permissions,
modify administrator groups, choose native paths or alter global website origins. Only the host
appoints settings managers. A delegate cannot remove a settings manager's Git grant
or change a verified host alias. Updating a manager's Git read/write grant preserves
its host-owned settings assignments. Stale or uncertain writes require an explicit refresh.
See [delegated settings](decentralized-git-host.md#delegated-repository-settings-app-060).

`branches({operation:"list", ...scope, limit?, offset?})` returns
`{branches:[{name, objectId, default, protection, canDelete, deleteBlockers}],
offset, limit, hasMore}`. Names are exact short branch names; `protection` is null
or the three rule booleans. Deletion uses an explicit user confirmation:

```js
await git.branches({hostAddress, shareId, repositoryId, operation: "delete",
  branch: selected.name, expectedOid: selected.objectId});
// Result: {deleted:true, branch, objectId}. Refresh refs after success/failure.
```

The native host rejects default-branch deletion, protected deletion, revoked or
out-of-scope write authority, aliases and stale OIDs. No caller-supplied bypass,
actor or command is accepted. Rule editing stays in the host app's trusted
settings; the website API cannot disable protection. Use `publicOnly:true`
consistently for directory-opened repositories, including deletion requests.

## Active services

### Register a provider

```js
function validCustomerId(value) {
  return typeof value === "string" && /^[A-Za-z0-9_-]{1,64}$/.test(value);
}

export async function registerSupportService() {
  const api = window.summi;
  if (!api) return false;

  return api.registerActiveService({
    name: "Example Support",
    methods: {
      openConversation(customerId) {
        if (!validCustomerId(customerId)) {
          throw new TypeError("Invalid customer ID");
        }
        return {opened: true, customerId};
      }
    }
  });
}
```

A service name is NFKC-normalized, trimmed, whitespace-collapsed, and looked up
case-insensitively. It contains 1â€“64 characters, starts with a Unicode letter or
number, and otherwise permits letters, numbers, spaces, dots, underscores, and
hyphens. It is a process-wide, last-writer-wins labelâ€”not an owned, verified, or
authenticated namespace. A later eligible tab can replace it without
registration consent.

Each definition must contain 1â€“32 unique function-valued methods. Method names
are case-sensitive and must match `[A-Za-z_$][A-Za-z0-9_$]{0,63}`;
`__proto__`, `constructor`, and `prototype` are rejected. A tab may hold at
most 16 combined service and custom-email registrations.

### Request and call a service

```ts
export async function openSupportConversation(customerId: string): Promise<unknown | null> {
  const api = window.summi;
  if (!api) return null;

  try {
    const service = await api.requestOpenService("Example Support");
    if (!service) return null;
    return await service.call("openConversation", customerId);
  } catch {
    return null;
  }
}
```

`handle.call(method, ...args)` is the stable dynamic call surface.
`handle.methods.<name>(...args)` is a browser-generated convenience alias for a
method advertised at approval time. The alias name belongs to the provider's
contract; it is not an additional stable Summer API method.

A handle:

- is bound to one requesting tab and one exact registration;
- expires after an absolute five minutes; calls do not renew it;
- is invalidated by either tab closing, service replacement/re-registration,
  or a newer handle from the same requester to the same service;
- lets Summer await at most eight responses at once;
- stops awaiting each response after ten seconds; and
- accepts only structured-cloneable arguments and results.

Those limits do not cancel provider JavaScript. A timed-out callback can keep
running while newer calls are accepted, so eight is not a hard provider
concurrency or call-rate limit. The API also defines no smaller payload-size
limit beyond what structured cloning and the process can handle. Providers must
enforce their own payload-size and rate limits and make state-changing methods
idempotent or deduplicate request IDs. Callers must not blindly retry a timed-out
mutation because the first callback may still complete.

Active-service callbacks are document-local, but main registrations are
origin-and-tab records. Register after every page load. A same-origin reload can
leave a stale descriptor discoverable, and a failed callback does not delete
it. Leaving and returning to the origin before a liveness lookup can also keep a
record. Closing the provider tab is the only direct way to make its name
unavailable; navigation alone is not reliable. Replacement invalidates old
handles but keeps the service name available through the replacement. None of
timeout, expiry, requester-tab close, or replacement cancels a provider callback
already running; those conditions reject or disable calls only when observed,
and a call begun before expiry or replacement can still finish. Closing the
provider tab destroys its execution context. There is no explicit `unregister`,
`disconnect`, or manual permission-revocation method.

## Security and privacy

- Consent is not authentication. A registered website callback receives only
  caller-controlled positional argumentsâ€”no caller origin, page identity,
  service-routing metadata, or user identity.
- One approval covers the handle's complete advertised method set. Expose
  narrow methods and require an in-service confirmation for sensitive or
  account-changing actions.
- Validate every argument again in the provider and return only bounded
  structured data.
- Do not send passwords, tokens, cookies, private messages, or other secrets
  through service calls. A provider's thrown error message is returned to the
  caller after truncation, so error text must not contain sensitive data.
- Service names and exact custom-email addresses can be silently replaced and
  must not be treated as identity or ownership.
- Never assume iframe availability or a user gesture. Initiate prompts from a
  visible user action and keep least-privilege fallback behavior.

## Failure results

| Result | Meaning and response |
| --- | --- |
| `window.summi` is `undefined` | Ineligible document, another browser, or an older Summer build; use the standard fallback |
| Boolean method returns `false` | Invalid/unsupported input, registration limit, known-provider rejection, dismissed or concurrent prompt, suppressed extension recommendation, notification failure, or failed action; do not retry in a loop |
| `requestOpenService` returns `null` | No live service or no approved connection; keep the page usable without it |
| Promise rejects | IPC failure, expired/invalid connection, replacement, provider error, overload, timeout, or serialization failure; catch and use a bounded fallback |
| Old handle begins rejecting | Five-minute expiry, tab close/navigation, newer handle, re-registration, or provider failure; request a fresh handle only from a new user action |

## Compatibility

`window.summi` was introduced in Summer 1.15.0 and remains experimental. It has no API
version field, version negotiation, external type package, formal deprecation
window, background/service-worker API, iframe API, caller-origin argument,
owned service namespace, or explicit unregister API.

Feature-detect the global and every method, treat `false` and `null` as normal
refusals, catch rejected promises, never persist handles, and test against the
exact Summer version the website supports.
