# PolicyLabs Actions

This repository contains reusable GitHub Actions for the 🔴🟡🟢 AMPEL supply
chain policy engine: verifying artifacts against security policies, downloading
files that have to pass one, checking subjects against compliance frameworks,
evaluating a repository against the OSPS Baseline and installing AMPEL into
the runner environment.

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
| `embed-evidence` | No | `false` | Record in the results the attestations that were evaluated, so that the results attestation carries its evidence |
| `push` | No | `""` | Repositories to push the results attestation to, as AMPEL's `--push` takes them: `github:owner/repo` is the GitHub attestation store of a repository |
| `github-token` | No | The workflow's token | Token for the repositories on GitHub that attestations are read from and pushed to |
| `attestation` | No | `""` | Comma separated list of additional attestations to ingest |
| `signer` | No | `""` | Comma separated list of expected signer identity slugs |
| `key` | No | `""` | Path to a key file to use for verification |
| `keydata` | No | `""` | Raw key material to use for verification |
| `fail` | No | `true` | Fail the workflow if the policy fails |
| `ampel-version` | No | The installer's default | AMPEL version to install and run the verification with |
| `ampel-source-ref` | No | `""` | Build AMPEL from source at this branch, tag or full commit hash instead of installing a release. No other input makes the action build AMPEL |
| `ampel-source-repository` | No | `policylabs/ampel` | GitHub repository to build AMPEL from when `ampel-source-ref` is set |
| `install-ampel` | No | `true` | Install AMPEL before running it. Set to `false` when an earlier step of the job installed the AMPEL to run: it is taken from the PATH, and `ampel-version` and the `ampel-source-*` inputs are not read |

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

**Verification that pushes its results to the attestation store:**

`push` takes the repositories to push the signed results attestation to, named
as AMPEL's collectors are. AMPEL does the pushing, to any repository that can
store attestations: the GitHub attestation store, the notes of a commit, a
release and an OCI registry among them. The step fails when the AMPEL
installed cannot push yet: pushing needs a release with `--push`, or an AMPEL
built from source with `ampel-source-ref`.

The attestation store of GitHub only takes statements whose subject has one
digest. AMPEL records two for a file, its sha256 and its sha512, so to push
there give the subject as a digest (`sha256:...`, or `sha1:` and a commit)
and not as a path.

```yaml
permissions:
  contents: read
  id-token: write     # To sign the results
  attestations: write # To push them
steps:
  - uses: policylabs/actions/ampel/verify@<sha> # <version>
    with:
      policy: '.ampel/policy.yaml'
      subject: sha1:${{ github.sha }}
      collector: 'github'
      push: github:${{ github.repository }}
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

### ampel/compliance

The `ampel/compliance` action checks a subject against a compliance framework
and attests the report. It is the step after `ampel/verify`: verify evaluates
policies and attests their results, and this action reads those results and
tells, for every control of the framework, whether it was evaluated on the
subject and how it ended.

#### Usage

```yaml
- uses: policylabs/actions/ampel/compliance@<sha> # <version>
  with:
    subject: sha1:${{ github.sha }}
    framework: https://example.com/framework.yaml
    attestation: ampel.intoto.json   # the results ampel/verify attested
```

The report is written to `compliance.intoto.json`, signed keyless with the
identity of the workflow, which needs the `id-token: write` permission. The
table of the check goes to the log and the step summary, and the step fails
when the subject does not meet the framework.

With `push`, the report is also pushed to attestation repositories, named
as AMPEL's collectors are. `github:owner/repo` is the GitHub attestation store
of a repository, where the dashboard at
[reports.policylabs.dev](https://reports.policylabs.dev) finds the report of a
commit. It takes signed attestations and the job needs the
`attestations: write` permission; the action gives the address of the report
in the step summary and the `report-url` output:

```yaml
permissions:
  contents: read
  id-token: write     # To sign the report
  attestations: write # To push it
steps:
  - uses: policylabs/actions/ampel/compliance@<sha> # <version>
    with:
      subject: sha1:${{ github.sha }}
      framework: https://example.com/framework.yaml
      attestation: ampel.intoto.json
      push: github:${{ github.repository }}
```

AMPEL does the pushing, to any repository that can store attestations: the
notes of a commit, a release and an OCI registry among them. The report is
pushed whether the subject meets the framework or not.

A framework published as a directory of files, as the
[OSPS Baseline](https://github.com/ossf/security-baseline) is, has to be on
the runner: check it out, point `framework` at the directory with its catalog
files and give the address it is published at in `framework-uri`, so that the
report says where to find it:

```yaml
- uses: policylabs/actions/ampel/compliance@<sha> # <version>
  with:
    subject: sha1:${{ github.sha }}
    framework: framework/
    framework-uri: https://raw.githubusercontent.com/ossf/security-baseline/v2026.08.28/baseline/
    framework-id: OSPS
    profile: maturity-1
    attestation: ampel.intoto.json
```

#### Inputs

List inputs take one value per line; all but `exclude` also take commas.

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `subject` | Yes | - | Subject to check: a hash (algo:value) or the path to a file |
| `framework` | Yes | - | Location of the definition of the framework: a URL, or the path of a file or a directory, with a gemara catalog, an OSCAL catalog or an OSCAL profile |
| `framework-uri` | No | `""` | Canonical URI of the framework, recorded in the report when the definition is read from a file or a directory |
| `framework-id` | No | `""` | Identifiers the policies name the framework by, when their results do not declare its definition |
| `profile` | No | `""` | Profile or level of the framework to check, instead of all of it |
| `attestation` | No | `""` | Results attestations to read. Unsigned ones are read unless `signer` is set |
| `collector` | No | `""` | Attestation collectors to fetch the results of the subject from. Only signed results are read from them |
| `signer` | No | `""` | Signer identities to accept results from |
| `key` | No | `""` | Paths of public key files to verify the results with |
| `exclude` | No | `""` | Controls or items to leave out of the check and why, one per line: `ID[,ID...][:REASON]` |
| `allow-not-evaluated` | No | `false` | Let the check pass with controls that have no results |
| `attest` | No | `true` | Write an attestation of the check |
| `attest-format` | No | `report` | Format of the attestation: `report` is the full report, `vsa` and `svr` are summaries |
| `results-path` | No | `compliance.intoto.json` | Path to write the attestation of the check to |
| `sign` | No | `true` | Sign the attestation, keyless with the identity of the workflow |
| `push` | No | `""` | Repositories to push the attestation to, as AMPEL's `--push` takes them: `github:owner/repo` is the GitHub attestation store of a repository |
| `github-token` | No | The workflow's token | Token for the repositories on GitHub the attestation is pushed to |
| `summary` | No | `true` | Write the table of the check to the workflow step summary |
| `fail` | No | `true` | Fail the workflow when the subject does not meet the framework |
| `ampel-version` | No | The installer's default | AMPEL version to install and run the check with |
| `ampel-source-ref` | No | `""` | Build AMPEL from source at this branch, tag or full commit hash instead of installing a release |
| `ampel-source-repository` | No | `policylabs/ampel` | GitHub repository to build AMPEL from when `ampel-source-ref` is set |
| `install-ampel` | No | `true` | Install AMPEL before running it. Set to `false` when an earlier step of the job installed the AMPEL to run: it is taken from the PATH, and `ampel-version` and the `ampel-source-*` inputs are not read |

Compliance reports are not in an AMPEL release yet: until they are, set
`ampel-source-ref`.

#### Outputs

| Output | Description |
| --- | --- |
| `attestation` | Path of the attestation of the check, empty when it was not attested |
| `report-url` | Address of the report in the dashboard, when the report was pushed to the attestation store of a repository and its subject is a sha1, sha256 or sha512 digest |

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
| `context-file` | No | `""` | Path to a YAML file of context values for the policy, one `name: value` per line. A value in `context` stands over the same one in the file |
| `signers` | No | `""` | Identities trusted to sign the attestations, one signer spec per line |

#### Outputs

| Output | Description |
| --- | --- |
| `path` | Path of the verified file |
| `sha256` | SHA-256 digest of the verified file |

### osps-baseline

The `osps-baseline` action tells how the repository that calls it stands
against the [OSPS Baseline](https://baseline.openssf.org). It works in three
steps:

1. It gathers signed evidence about the repository (SBOM, committed policy
   files, GitHub settings, Scorecard, tests, vulnerabilities and VEX) and
   packs it into one `attestations.jsonl`.
2. It evaluates the evidence with 🔴🟡🟢 AMPEL against an OSPS Baseline
   policy, together with what its `collectors` have for the commit: unless
   told otherwise, the attestation store of the repository. The results are attested with the evidence they were
   drawn from.
3. It checks those results against the Baseline as it is published, which
   gives the compliance report: for every control of a level of the Baseline,
   whether it was evaluated and how it ended.

The results and the report are signed and pushed to the attestation store of
the repository, where the dashboard at
[reports.policylabs.dev](https://reports.policylabs.dev) finds the report of a
commit: the action links to it in the job summary. The evidence, the results
and the report are also uploaded as workflow artifacts.

#### Usage

Use it as the only step of a job, in a workflow triggered on push. The action
checks out the repository itself:

```yaml
jobs:
  compliance:
    runs-on: ubuntu-latest
    permissions:
      id-token: write     # To sign the attestations keyless
      attestations: write # To push the results and the report to the attestation store
      contents: read
    steps:
      - uses: policylabs/actions/osps-baseline@<sha> # <version>
```

The attestations are signed keyless with the identity of the calling workflow.

When a policy has to trust one signer for the evidence of every repository,
call the reusable workflow instead. It runs the action in a job of its own,
which the caller cannot add steps to, and the attestations are signed with
the identity of that workflow. It takes the same inputs:

```yaml
jobs:
  compliance:
    permissions:
      id-token: write
      attestations: write
      contents: read
    uses: policylabs/actions/.github/workflows/osps-baseline.yaml@<sha> # <version>
```

The job passes unless `fail-on-policy` is set. The evaluation of the policy
never fails it, so that there is always a report; what decides is whether the
repository meets the level of the Baseline that was checked.

#### Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `policy` | No | The OSPS Baseline policy set | AMPEL policy or policy set to evaluate the evidence against |
| `branch` | No | The default branch | Branch to evaluate |
| `collectors` | No | `github:` and the repository | Where to read evidence from besides what the action gathers, named as AMPEL's collectors are, one per line or comma separated. Set to an empty string to evaluate the evidence of the action alone |
| `evaluate-after` | No | `150` | Seconds from the start of the action before the evidence is evaluated. Set to `0` to evaluate as soon as it is gathered: see [waiting for other attesters](#waiting-for-other-attesters) |
| `baseline-version` | No | `v2026.08.28` | Version of the OSPS Baseline to check compliance with, a tag of `ossf/security-baseline` |
| `level` | No | `maturity-1` | Level of the Baseline to check: `maturity-1`, `maturity-2` or `maturity-3` |
| `push` | No | `true` | Push the results and the compliance report to the attestation store of the repository. Without it the job does not need `attestations: write` |
| `fail-on-policy` | No | `false` | Fail the job when the repository does not meet the level of the Baseline checked |
| `context` | No | `""` | Values for the policies that take them, one `name: value` per line: see [values for the policies](#values-for-the-policies) |
| `context-file` | No | `.github/osps-baseline.yaml` | Path in the repository to a YAML file with values for the policies. The default is read when the repository has it; another has to exist |
| `sbom-codebases` | No | `""` | Codebases of the repository to put in the SBOM, by their IDs as `unpack ls` names them (`golang:.`, `npm:frontend`), one per line. When empty, every codebase unpack finds |
| `sbom-ignore` | No | `""` | Path patterns to leave out of the SBOM, one per line, as those of test fixtures that look like codebases (`testdata`). Nothing under them is read: neither codebases nor files |
| `ampel-source-ref` | No | A commit of AMPEL's `main` | Commit of AMPEL to build and run. What the action needs is not in an AMPEL release yet; set to an empty string to install the release instead |


#### Values for the policies

Some policies of the Baseline take values from the repository they evaluate.
The one that looks for files named as secrets, for example, takes the paths
of those that are not: the keys and certificates the tests use.

Give them in a file of the repository, `.github/osps-baseline.yaml` unless
`context-file` names another, one `name: value` per line:

```yaml
# The test fixtures hold no secret
secrets_allowed_files: testdata/** **/fixtures/*.key
```

or in the workflow, in `context`, in the same form:

```yaml
    uses: policylabs/actions/.github/workflows/osps-baseline.yaml@<sha> # <version>
    with:
      context: |
        secrets_allowed_files: testdata/** **/fixtures/*.key
```

With both, a value in the workflow stands over the same one in the file. The
names are those of the context values of the policies, which their
documentation lists. A value the policy set fixes cannot be changed here.

The values a policy ran with are recorded in the results, so the report
shows what a repository left out.

#### Waiting for other attesters

Other workflows of the repository may attest the commit too, and the push
that starts this one starts them. The action does not know which they are
and waits for none by name. It holds the evaluation until `evaluate-after`
seconds from its own start: the time it takes to set up and to gather its
own evidence counts, so it only waits for what is left of them, and not at
all when its own work took longer.

What they attested is then read from the attestation store of the
repository, by the commit: an attester has to push there, about the commit,
for its evidence to be evaluated. Reading the store of a private repository
needs the `attestations: read` permission, which `attestations: write`
includes.

A project that keeps attestations elsewhere names where in `collectors`,
as AMPEL's collectors are named: the notes of a commit, a release and an
OCI registry are among what it reads. The list replaces the default, so
the store is named again to keep it, here with that of another repository.
The evidence of the action is always evaluated:

```yaml
      - uses: policylabs/actions/osps-baseline@<sha> # <version>
        with:
          collectors: |
            github:${{ github.repository }}
            github:example-org/attestations
```

#### Outputs

| Output | Description |
| --- | --- |
| `report-url` | Address of the compliance report in the dashboard, when it was pushed |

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
