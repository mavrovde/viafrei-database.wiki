# Releases and Images

Images are published to **`ghcr.io/mavrovde/viafrei-database`** for confirmed releases only. There is never an image for a branch, a pull request, a commit on `main` or a release candidate.

## Versions

The version is the semantic version of this database service, from `package.json`:

- a **minor** adds migrations or a capability;
- a **patch** fixes one;
- a migration that changes what an existing reader sees is called out in the release notes.

`viafrei-db version` prints `viafrei-database <version> schema-head <N>`, where N is the newest schema version the image carries (the baseline's or a migration's).

## How a release happens

Versions come from the commit messages on `main` (Conventional Commits, see [[Contributing a Migration|Contributing-a-Migration]]). release-please reads them and keeps a **release pull request** open that bumps the version in `package.json` and `package-lock.json` and writes the `CHANGELOG.md` section. Merging that pull request releases:

```mermaid
flowchart TB
  merge["Release pull request merged into main"] --> ok1{"CI and Security succeeded<br/>on that commit?"}
  ok1 -- "not yet" --> waitrun["Nothing yet, the other<br/>completion runs it again"]
  ok1 -- yes --> draft["release-please writes a<br/>DRAFT release, no tag"]
  draft --> tagjob["Tag job: CI and Security checked again,<br/>annotated tag vX.Y.Z created,<br/>an existing tag is refused"]
  tagjob --> dispatch["gh workflow run release.yml<br/>--ref vX.Y.Z"]
  dispatch --> rel["release.yml on the tag:<br/>gate, build, push by digest,<br/>sign, attest, verify, tag the image"]
  rel --> page["The draft release is published<br/>with the digest and the verify commands"]
```

The workflow that does the first steps is `.github/workflows/release-please.yml`. It runs when CI or Security completes on a push to `main`, and goes on only when **both** have succeeded on that commit (`scripts/ci-gate.ts`). Its jobs:

| Job | What it does |
|---|---|
| **CI and Security passed on main** | Lets only a run that finds both workflows succeeded on the commit go on. The first of the two completions ends green having done nothing |
| **Release pull request** | release-please opens or updates the release pull request; once it is merged, writes a draft release (a draft makes no tag) |
| **Approve CI and Security on the release pull request** | GitHub holds the release pull request's CI and Security runs as "action_required", because the workflow's own token opened the pull request; this job approves them (`scripts/approve-release-runs.sh`) |
| **Annotated tag** | Checks the tag is a plain `vX.Y.Z` and the commit a 40-hex sha, checks CI and Security on the release commit again, creates the **annotated** tag (an existing tag is refused, never moved), starts `release.yml` on the tag and waits until that run has started |

A tag created with the workflow's built-in token starts no push workflow, but that token may start a `workflow_dispatch`. So the tag job starts the release with `gh workflow run release.yml --ref vX.Y.Z`.

## The release always runs on a tag

`.github/workflows/release.yml` always runs **on a tag**. It can be started three ways, and each is held to the same gate:

1. **release-please's dispatch** after it created the tag (the normal path);
2. **a pushed tag**: a maintainer pushes an annotated `vX.Y.Z` by hand;
3. **a manual dispatch on the tag** (`gh workflow run release.yml --ref vX.Y.Z`), to retry a release.

On a tag, the run's ref is `refs/tags/vX.Y.Z` and its commit is the tag's commit, whatever started it. So the signing identity is always "`release.yml` on a version tag".

All releases share one concurrency group, `release`. A running release is never cancelled. A run still pending behind it can be replaced by a newer pending run, which cancels it before it has done anything, so start one release at a time.

**A failure before the tag job leaves no tag on any image.** If only the release page fails, the image is tagged and the page stays a draft (see [When a release stops](#when-a-release-stops)).

```mermaid
flowchart TB
  start["release.yml started on a tag"] --> g0{"Run is on refs/tags/vX.Y.Z?"}
  g0 -- no --> fail["Release fails"]
  g0 -- yes --> g1{"Final vX.Y.Z,<br/>no suffix?"}
  g1 -- "no, tag push" --> stop0["Ends green,<br/>nothing published"]
  g1 -- "no, dispatch" --> fail
  g1 -- yes --> g2{"Annotated, equals package.json,<br/>commit on main and the run's own?"}
  g2 -- no --> fail
  g2 -- yes --> g3{"CI and Security concluded success<br/>on that commit, from a push to main?<br/>No published release page yet?"}
  g3 -- no --> fail
  g3 -- yes --> b1["Build for the check, linux/amd64"]
  b1 --> c1{"Image reports the tag's version<br/>and the tree's schema head?"}
  c1 -- no --> fail
  c1 -- yes --> c2{":X.Y.Z not in the registry yet?"}
  c2 -- no --> fail
  c2 -- yes --> push["Build linux/amd64 + linux/arm64<br/>push BY DIGEST, no tag"]
  push --> sign["cosign sign, keyless<br/>build provenance attestation<br/>SPDX SBOM attestation"]
  sign --> verify["Pull by digest<br/>cosign verify, provenance and SBOM<br/>attestations against release.yml<br/>smoke /healthz and /ready"]
  verify -- fails --> fail
  verify -- passes --> again{":X.Y.Z still free?"}
  again -- no --> fail
  again -- yes --> tags["Point :X.Y.Z at the digest,<br/>and :X.Y, :latest (when highest),<br/>read each back"]
  tags --> rp["Publish the release page<br/>with the digest and verify commands"]
```

| Job | Checks and steps |
|---|---|
| **Release gate** | The run is on `refs/tags/<the tag>` (a dispatch on a branch is refused). The tag matches `vX.Y.Z` exactly: on a tag push an `rc` or any other tag ends here, green, having published nothing; a dispatch on one is an error. It is annotated; it equals `package.json`; its commit is on `main` and is the commit this run was started for (a tag moved in between is refused). The newest runs of the CI and Security workflows on that commit concluded `success` and came from a push to `main` of this repository (`scripts/ci-gate.ts`; a run still in progress is a refusal, not a wait). The tag has no published release page yet (a draft is expected) |
| **Build, check, sign, attest, publish** | Checks out the exact commit the gate checked. Builds once for the check and runs `version` against the tag and the tree's head; asks the registry that `:X.Y.Z` does not exist (`scripts/ghcr-not-released.sh`); builds both platforms with OCI labels `version`, `revision`, `source` and pushes **by digest only**; signs with cosign (keyless); attests build provenance and an SPDX SBOM |
| **Verify the published image** | Works from the exact commit the gate checked. Pulls the digest; `cosign verify` against the release workflow on a version tag **and** the gate's commit (`--certificate-github-workflow-sha`); `gh attestation verify` for the build provenance with `--signer-workflow` (this workflow), `--source-ref` (the run's tag) and `--source-digest` (the gate's commit); `cosign verify-attestation --type spdxjson` for the SBOM, bound to the gate's commit; runs the image smoke test against the digest |
| **Tag the verified digest** | Works from the exact commit the gate checked. Asks the registry again that `:X.Y.Z` is still free, then points the tags at the digest and reads each one back |
| **Publish the release page** | Takes the tag's draft release (release-please's, or a new one for a hand-made tag), adds the image digest, the tags it got and the three verify commands to its notes, and publishes it |

### Is `:X.Y.Z` still unreleased?

`scripts/ghcr-not-released.sh` asks this before the build and again before the tags are set. Only a clear "not released" lets the release go on; every unclear answer refuses.

| The registry answers | Result |
|---|---|
| The manifest exists | Refused: already released |
| "not found" or "manifest unknown" | Not released, go on |
| "denied" or "unauthorized" | The packages API decides, for this package under this owner (below) |
| Anything else | Refused: cannot tell |

GHCR answers "denied" both for a package that does not exist yet (the first release) and for one the token may not read. So the script then asks the packages API for the package path:

| Packages API answers | Result |
|---|---|
| `404`, no such package | The first release: not released, go on |
| `200`, the package exists | Refused: cannot tell |
| `403`, the token may not read it | Refused |
| `401`, `5xx` or no answer | Refused |

### Who can make a version tag

Two tag rulesets protect the version tags:

- **Creating** a plain `vX.Y.Z` tag needs write access to the repository. The tag alone publishes nothing until the gate has passed.
- **Moving or deleting** a `v*` tag is for repository administrators only.
- **No one** may create a `v*` tag with a suffix (`v*-*`, `v*+*`).

## Tags

| Tag | Points at |
|---|---|
| `X.Y.Z` | That release. Never moved, never re-pushed |
| `X.Y` | The newest patch of that minor |
| `latest` | The newest release |

`X.Y` and `latest` follow the highest `vX.Y.Z` **git tag**, counted when the release runs. A tag whose release failed still counts, so a later, lower patch never moves `latest` past it.

**Pin by digest** in anything you deploy. Tags are for finding a digest.

## When a release stops

A version tag is never reused, moved or deleted, and a published `:X.Y.Z` is never rebuilt. Which recovery applies depends on how far the release got:

| Where it stopped | What to do |
|---|---|
| **Nothing published yet**: no `:X.Y.Z` image tag; the gate, the build, the push or the verification failed for a reason outside the tagged commit, such as a registry or runner outage | Start the release again on its tag: `gh workflow run release.yml --ref vX.Y.Z`. The gate runs again in full |
| **The image is tagged but the release page is not published**: the release-page job failed | Re-run only the failed job of that run: `gh run rerun <run-id> --failed`. A new run would be refused, because `:X.Y.Z` exists and a release is never re-tagged |
| **The release-please run could not find the release run**: its tag job failed waiting, or the release run was cancelled while it was pending | If no release run on the tag ran to the end, start it on the tag as in the first case |
| **The fault is in the tagged commit itself**: the version, the schema head or a check of the image is wrong | None of the above. Fix it on `main` and release a new patch. The failed tag still counts for `:latest` and `:X.Y` |

## Verifying an image

Verify the signature before you run an image. Each release page carries the digest and these commands with the real tag and commit filled in; `<commit>` is the commit the release was built from. The identity accepts the release workflow on a version tag only, so an image signed from a branch or by any other workflow does not verify, whichever of the three ways started the release.

```bash
cosign verify ghcr.io/mavrovde/viafrei-database@sha256:<digest> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/mavrovde/viafrei-database/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$' \
  --certificate-github-workflow-sha <commit>

gh attestation verify oci://ghcr.io/mavrovde/viafrei-database@sha256:<digest> \
  --repo mavrovde/viafrei-database \
  --signer-workflow mavrovde/viafrei-database/.github/workflows/release.yml \
  --source-ref refs/tags/vX.Y.Z --source-digest <commit>

cosign verify-attestation ghcr.io/mavrovde/viafrei-database@sha256:<digest> \
  --type spdxjson \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/mavrovde/viafrei-database/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$' \
  --certificate-github-workflow-sha <commit> \
  > /dev/null
```

A tag runs the workflow file **of the commit it points at**, so also check that the commit that signed the image is on `main`:

```bash
sha=$(cosign verify ghcr.io/mavrovde/viafrei-database@sha256:<digest> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/mavrovde/viafrei-database/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$' \
  --output json | jq -r '.[0].optional.githubWorkflowSha')
gh api "repos/mavrovde/viafrei-database/compare/main...$sha" --jq .status   # must print identical or behind
```

Anything other than `identical` or `behind` (for example `ahead`, `diverged` or an error) means the image was not built from `main`'s history. Do not run it.

What each check proves:

| Check | Proves |
|---|---|
| `cosign verify` with the identity above | Signed by this repository's release workflow, on a version tag |
| `gh attestation verify` with `--signer-workflow`, `--source-ref` and `--source-digest` | A build provenance attestation for the digest, made by this repository's release workflow from that tag and commit |
| `cosign verify-attestation --type spdxjson` | The SBOM attestation was signed by the release workflow on a version tag |
| The `compare` call | The signing commit is on `main` |
| `docker run --rm IMAGE version` | The version and schema head the image carries |

## Further reading

- [Sigstore documentation](https://docs.sigstore.dev/), for `cosign verify`
- [`gh attestation verify`](https://cli.github.com/manual/gh_attestation_verify) in the GitHub CLI manual
