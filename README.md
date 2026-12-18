# PolicyLabs Actions

This repository contains reusable GitHub Actions for the 🔴🟡🟢 AMPEL supply
chain policy engine: verifying artifacts against security policies, downloading
files that have to pass one, evaluating a repository against the OSPS Baseline
and installing AMPEL into the runner environment.

These actions moved here from `carabiner-dev/actions`.

> [!NOTE]
> The composite actions here compose one another through GitHub's `$/`
> same-repository syntax, so every internal step resolves to the same commit
> the caller pinned. The `$/` syntax is not available in GitHub Enterprise
> Server, and on github.com it requires an Actions runner on version 2.336.0
> or newer.

## Actions

### ampel/verify

The `ampel/verify` action verifies a subject (file or hash) against a security
policy using the 🔴🟡🟢 AMPEL supply chain policy engine. This action evaluates
whether a given artifact meets your defined security requirements by analyzing
its attestations against a policy.

#### Usage

```yaml
- uses: policylabs/actions/ampel/verify@2f56fd66c5ef961f72bca3dbacbbfbd9acc717ee # v1.3.2
  with:
    policy: 'path/to/policy.yaml'   # URI or path to policy code
    subject: 'path/to/artifact'     # or digest, eg sha256:98349875bf3e09...
    collector: 'github'             # Collectors used to retrieve attestations
```

#### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `policy` | Yes | - | Path to the security policy file to evaluate against |
| `subject` | Yes | - | Path to a file or hash (algo:value) to use as verification subject |
| `collector` | Yes | - | Collector to load to read attestations (e.g., 'jsonl', 'github', 'coci', etc) |
| `attest` | No | `true` | Attest the policy evaluation results |
| `attest-format` | No | `ampel` | Format of the results attestation |
| `results-path` | No | `ampel.intoto.json` | Path to store the results attestation |
| `push-attestation` | No | `false` | Pushes the attestation to the GitHub attestations store |
| `attestation` | No | `""` | Comma separated list of additional attestations to ingest |
| `signer` | No | `""` | Comma separated list of expected signer identity slugs |
| `key` | No | `""` | Path to a key file to use for verification |
| `keydata` | No | `""` | Raw key material to use for verification |
| `fail` | No | `true` | Fail the workflow if the policy fails |

#### Examples

**Basic verification:**

```yaml
- uses: policylabs/actions/ampel/verify@2f56fd66c5ef961f72bca3dbacbbfbd9acc717ee # v1.3.2
  with:
    policy: '.ampel/policy.yaml'
    subject: 'path/to/binary'
    collector: 'github'
```

**Verification with custom attestations:**

```yaml
- uses: policylabs/actions/ampel/verify@2f56fd66c5ef961f72bca3dbacbbfbd9acc717ee # v1.3.2
  with:
    policy: '.ampel/policy.yaml'
    subject: 'sha256:abc123...'
    collector: 'oci'
    attestation: 'sbom.json,provenance.json'
    signer: 'github-actions,my-org'
```

**Verification with attestation push:**

```yaml
- uses: policylabs/actions/ampel/verify@2f56fd66c5ef961f72bca3dbacbbfbd9acc717ee # v1.3.2
  with:
    policy: '.ampel/policy.yaml'
    subject: 'path/to/artifact'
    collector: 'github'
    attest: 'true'
    push-attestation: 'true'
    results-path: 'verification-results.json'
```

**Verification without failing the workflow:**

```yaml
- uses: policylabs/actions/ampel/verify@2f56fd66c5ef961f72bca3dbacbbfbd9acc717ee # v1.3.2
  with:
    policy: '.ampel/policy.yaml'
    subject: 'path/to/artifact'
    collector: 'github'
    fail: 'false'
```

### download-and-verify

The `download-and-verify` action downloads a file and only lets it through if
it passes a policy. The file is fetched to a temporary location, the
attestations about it are read from the collectors and evaluated against the
policy with 🔴🟡🟢 AMPEL, and the file is moved to its destination when the
policy passes. When it does not, the action fails and the file is removed.

#### Usage

```yaml
- uses: policylabs/actions/download-and-verify@<sha> # <version>
  with:
    url: https://github.com/example/tool/releases/download/v1.0.0/tool-linux-amd64
    path: bin/tool
    executable: 'true'
    collector: https://github.com/example/tool/releases/download/v1.0.0/attestations.jsonl
    policy: git+https://github.com/example/policies@<commit>#release.json
    signers: |
      sigstore::https://token.actions.githubusercontent.com::https://github.com/example/tool/.github/workflows/release.yaml@refs/tags/v1.0.0
```

The verifier is the pinned, checksummed AMPEL build that the
`install/ampel-bootstrap` action installs, so it does not depend on anything
this action verifies.

#### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `url` | Yes | - | URL of the file to download (https) |
| `path` | No | The file name in the URL | Where to put the file once it is verified. A leading `$HOME` or `~` stands for the home directory |
| `executable` | No | `false` | Make the file executable |
| `collector` | Yes | - | AMPEL collectors to read the attestations about the file from, one per line |
| `policy` | Yes | - | AMPEL policy or policy set to verify the file with |
| `context` | No | `""` | Context values for the policy, one `KEY:VALUE` per line |
| `signers` | No | `""` | Identities trusted to sign the attestations, one signer spec per line |

#### Outputs

| Output | Description |
| --- | --- |
| `path` | Path of the verified file |
| `sha256` | SHA-256 digest of the verified file |

### osps-baseline

The `osps-baseline` action evaluates the repository that calls it against an
[OSPS Baseline](https://baseline.openssf.org) policy. It gathers signed
evidence about the repository (SBOM, committed policy files, GitHub settings,
Scorecard, tests, vulnerabilities and VEX), packs it into one
`attestations.jsonl`, uploaded as a workflow artifact, and evaluates it with
🔴🟡🟢 AMPEL.

#### Usage

Use it as the only step of a job, in a workflow triggered on push. The action
checks out the repository itself:

```yaml
jobs:
  compliance:
    runs-on: ubuntu-latest
    permissions:
      id-token: write # To sign the attestations keyless
      contents: read
      actions: read   # Download the SLSA source provenance from another workflow run
    steps:
      - uses: policylabs/actions/osps-baseline@<sha> # <version>
```

The evidence is signed keyless with the identity of the calling workflow.

When a policy has to trust one signer for the evidence of every repository,
call the reusable workflow instead. It runs the action in a job of its own,
which the caller cannot add steps to, and the evidence is signed with the
identity of that workflow. It takes the same inputs:

```yaml
jobs:
  compliance:
    permissions:
      id-token: write
      contents: read
      actions: read
    uses: policylabs/actions/.github/workflows/osps-baseline.yaml@<sha> # <version>
```

#### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `policy` | No | The OSPS Baseline policy set | AMPEL policy or policy set to evaluate the evidence against |
| `branch` | No | The default branch | Branch to evaluate |
| `slsa-source-workflow` | No | `SLSA Source` | Name of the workflow that computes the SLSA source provenance for each push. Set to an empty string to skip fetching it |
| `fail-on-policy` | No | `false` | Fail the job when the policy evaluation does not pass |

### Available Installers

| Action | Description |
| --- | --- |
| `install/ampel` | Installs the 🔴🟡🟢 AMPEL policy engine into the runner environment |

#### Building AMPEL from source

`install/ampel` installs a release and verifies its SLSA provenance. To run
code that is not released yet, give it a `source-ref` and it builds AMPEL from
that branch, tag or full commit hash instead:

```yaml
- uses: policylabs/actions/install/ampel@<sha> # <version>
  with:
    source-ref: main
```

A source build has no provenance to verify: what is trusted is the repository
and the ref, so pin a commit hash when it matters. The build installs the
latest stable Go on the runner, as AMPEL's releases are built with, and it
stays on the PATH for the steps that follow. Installing a release does not
touch the runner's Go.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `version` | No | The latest release this repository was updated for | AMPEL release to install |
| `install-dir` | No | `$HOME/.carabiner` | Directory to install into; the binary goes in its `bin` |
| `source-ref` | No | `""` | Branch, tag or full commit hash to build AMPEL from, instead of installing a release |
| `source-repository` | No | `policylabs/ampel` | GitHub repository to build from when `source-ref` is set |
