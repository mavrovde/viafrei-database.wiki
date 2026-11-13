# Releases and Images

Images are published to **`ghcr.io/mavrovde/viafrei-database`** for confirmed releases only. There is never an image for a branch, a pull request, a commit on `main` or a release candidate.

## Versions

The version is the semantic version of this database service, from `package.json`:

- a **minor** adds migrations or a capability;
- a **patch** fixes one;
- a migration that changes what an existing reader sees is called out in the release notes.

`viafrei-db version` prints `viafrei-database <version> schema-head <N>`, where N is the newest schema version the image carries (the baseline's or a migration's).

## The confirmed-release rule

A release starts when an administrator pushes an annotated tag `vX.Y.Z`. The release workflow (`.github/workflows/release.yml`) then runs four jobs, and **a failure at any step leaves no tag on any image**. All releases share one concurrency group, so two releases never run at the same time.

```mermaid
flowchart TB
  tag["Annotated tag vX.Y.Z pushed"] --> g1{"Final vX.Y.Z,<br/>no suffix?"}
  g1 -- no --> stop0["Ends green,<br/>nothing published"]
  g1 -- yes --> g2{"Annotated, equals package.json,<br/>commit on main?"}
  g2 -- no --> fail["Release fails"]
  g2 -- yes --> g3{"CI and Security concluded success<br/>on that commit, from a push to main?"}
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
```

| Job | Checks and steps |
|---|---|
| **Release gate** | The tag matches `vX.Y.Z` exactly (an `rc` or any other tag ends here, green, having published nothing); it is annotated; it equals `package.json`; its commit is on `main`; the newest runs of the CI and Security workflows on that commit concluded `success` and came from a push to `main` of this repository (`scripts/ci-gate.ts`; a run still in progress is a refusal, not a wait); the tag's commit is the commit this run was started for (a tag moved in between is refused); the tree carries a schema version |
| **Build, check, sign, attest, publish** | Checks out the exact commit the gate checked. Builds once for the check and runs `version` against the tag and the tree's head; asks the registry that `:X.Y.Z` does not exist (`scripts/ghcr-not-released.sh`); builds both platforms with OCI labels `version`, `revision`, `source` and pushes **by digest only**; signs with cosign (keyless); attests build provenance and an SPDX SBOM |
| **Verify the published image** | Works from the exact commit the gate checked. Pulls the digest; `cosign verify` against the release workflow on a version tag **and** the gate's commit (`--certificate-github-workflow-sha`); verifies the build provenance attestation **and** the SBOM attestation against the identity of `release.yml`; runs the image smoke test against the digest |
| **Tag the verified digest** | Works from the exact commit the gate checked. Asks the registry again that `:X.Y.Z` is still free, then points the tags at the digest and reads each one back |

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

Only repository administrators may create, move or delete a `v*` tag (a tag ruleset), so nobody else can start a release.

## Tags

| Tag | Points at |
|---|---|
| `X.Y.Z` | That release. Never moved, never re-pushed |
| `X.Y` | The newest patch of that minor |
| `latest` | The newest release |

`X.Y` and `latest` follow the highest `vX.Y.Z` **git tag**, counted when the release runs. A tag whose release failed still counts, so a later, lower patch never moves `latest` past it.

**Pin by digest** in anything you deploy. Tags are for finding a digest.

## Fix forward

A failed release is fixed with a **new patch tag**. A version tag is never reused, moved or deleted, and a published `:X.Y.Z` is never rebuilt. If `vX.Y.Z` failed, the next attempt is `vX.Y.(Z+1)` with the fix on `main`.

## Verifying an image

Verify the signature before you run an image. The identity accepts the release workflow on a version tag only, so an image signed from a branch or by any other workflow does not verify.

```bash
cosign verify ghcr.io/mavrovde/viafrei-database@sha256:<digest> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/mavrovde/viafrei-database/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$'

gh attestation verify oci://ghcr.io/mavrovde/viafrei-database@sha256:<digest> \
  --repo mavrovde/viafrei-database \
  --signer-workflow mavrovde/viafrei-database/.github/workflows/release.yml

cosign verify-attestation ghcr.io/mavrovde/viafrei-database@sha256:<digest> \
  --type spdxjson \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp '^https://github\.com/mavrovde/viafrei-database/\.github/workflows/release\.yml@refs/tags/v[0-9]+\.[0-9]+\.[0-9]+$' \
  > /dev/null
```

The release workflow additionally binds the attestation to the gate's commit (`--certificate-github-workflow-sha`).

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
| `gh attestation verify` with `--signer-workflow` | A build provenance attestation for the digest, made by this repository's release workflow |
| `cosign verify-attestation --type spdxjson` | The SBOM attestation was signed by the release workflow on a version tag |
| The `compare` call | The signing commit is on `main` |
| `docker run --rm IMAGE version` | The version and schema head the image carries |

## Further reading

- [Sigstore documentation](https://docs.sigstore.dev/), for `cosign verify`
- [`gh attestation verify`](https://cli.github.com/manual/gh_attestation_verify) in the GitHub CLI manual
