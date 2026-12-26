# Bank of Anthos: reference post-quantum cryptographic audit

A CycloneDX 1.6 Cryptography Bill of Materials (CBOM), secret values masked, for Google Cloud's open-source
[`bank-of-anthos`](https://github.com/GoogleCloudPlatform/bank-of-anthos) microservice banking stack,
with the pack generated from it: the Cryptographic Blast-Radius Report, the PQC Remediation Strategy, an
executive brief, an attestation, the schema validation report, and the remediation backlog and occurrence list as CSV. Published by [Aldgate Cipher](https://aldgatecipher.co.uk) as an example of what our
audit delivers. The same figures are on the
[Sample Audit](https://aldgatecipher.co.uk/sample-audit/) page, with an interactive explorer that
follows each asset from the system map to the cited line, its CBOM entry and the fix.

This is an open-source reference audit. It is not a client engagement, and nothing here is a
vulnerability disclosure: `bank-of-anthos` is a demonstration application.

## What was audited

| | |
|---|---|
| Target | [`GoogleCloudPlatform/bank-of-anthos`](https://github.com/GoogleCloudPlatform/bank-of-anthos) |
| Commit | [`db35fea9fd090150e2398106aadb475576f80d94`](https://github.com/GoogleCloudPlatform/bank-of-anthos/tree/db35fea9fd090150e2398106aadb475576f80d94) |
| Stack | Four Java 17 Spring Boot services, the Python `frontend`, `contacts` and `userservice`, on Kubernetes with Terraform |
| Method | Read-only static scan. The target was never built, run or modified. Findings come from AST-level Semgrep rules and infrastructure inspection, so each one is repeatable and traces to a file and line |
| Key material | Never recorded. Keys are identified by the SHA-256 of their public half |

## Files

| File | Contents |
|---|---|
| [`bank-of-anthos-cbom.json`](bank-of-anthos-cbom.json) | The CycloneDX 1.6 CBOM (186 KB) |
| [`reports/bank-of-anthos-blast-radius-report.pdf`](reports/bank-of-anthos-blast-radius-report.pdf) | Cryptographic Blast-Radius Report (21 pages): where cryptography is shared, what one change reaches, and the reason recorded for each verdict |
| [`reports/bank-of-anthos-remediation-strategy.pdf`](reports/bank-of-anthos-remediation-strategy.pdf) | PQC Remediation Strategy & Migration Roadmap (27 pages): the queues, the sequenced roadmap, the System Disposition Register and the supplier annex |
| [`reports/bank-of-anthos-executive-brief.pdf`](reports/bank-of-anthos-executive-brief.pdf) | PQC Executive Brief (2 pages): the post-quantum position, the first 90 days and the decisions for the system owner |
| [`reports/bank-of-anthos-attestation.pdf`](reports/bank-of-anthos-attestation.pdf) | Assessment Attestation (2 pages): scope, provenance, coverage and handling of source code, with the SHA-256 of each deliverable |
| [`reports/bank-of-anthos-backlog.csv`](reports/bank-of-anthos-backlog.csv) | The remediation backlog: one row per action and per asset, with its verification command and acceptance criteria |
| [`reports/bank-of-anthos-backlog-import.csv`](reports/bank-of-anthos-backlog-import.csv) | The same backlog, ready for Jira's CSV import |
| [`reports/bank-of-anthos-backlog-import-azure-devops.csv`](reports/bank-of-anthos-backlog-import-azure-devops.csv) | The same backlog, ready for the Azure Boards CSV import |
| [`reports/bank-of-anthos-occurrences.csv`](reports/bank-of-anthos-occurrences.csv) | Every occurrence: finding ID, asset, queue, file and line |
| [`reports/bank-of-anthos-schema-validation.txt`](reports/bank-of-anthos-schema-validation.txt) | The checks made on the CBOM file, the CycloneDX 1.6 schema among them |
| [`validation-report.txt`](validation-report.txt) | The lines of the build's validation output that concern the published CBOM |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | SHA-256 checksums of the CBOM and the nine files under `reports/` |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International |

Every document is generated from the CBOM by code: every figure, commit and finding ID in them is read
from the inventory, and each PDF cites the CBOM by its SHA-256. Supplier statement-of-intent drafts are
produced for client engagements and are not part of this public reference set. The files are
byte-identical to the downloads on the Sample Audit page:

```
1f9cb67c24c3a80cd45825f1d0f0b08956dfeac34d37f5b5a53f364588fdf5ed  bank-of-anthos-cbom.json
e1e2d161fe5eda646a43814d1718bb5aa4c86d8307595f7c122592b58cb17a3e  reports/bank-of-anthos-attestation.pdf
030624774085e07c58a181e63dd862e85c25b8abd82fdfdbebee054c1cf4b478  reports/bank-of-anthos-backlog-import-azure-devops.csv
443cc771c2289cd324f7349b691b183297cd57ca94dc3f4ea826907701049bc8  reports/bank-of-anthos-backlog-import.csv
b935c1bf6531f920ef2ddb577da057bd9a7702d5e3f915bed5386cdb6f3ffcfc  reports/bank-of-anthos-backlog.csv
691c7a5e84bfae57ca8b2c88f81af83d9c81b25fbba161940899773f948dc36a  reports/bank-of-anthos-blast-radius-report.pdf
62e436a7fc8ba46a22bc1ac21ea9fab5ad0d30769db40baaf6d60451f2061e66  reports/bank-of-anthos-executive-brief.pdf
3aa02e5d91c571e27e85ea26344e8923a5c3bad40fda32a3983cdb16543f16bd  reports/bank-of-anthos-occurrences.csv
0c75c89bd149dbc9aef7c97c1213b778131907d10b06de6ee322ab882049bdef  reports/bank-of-anthos-remediation-strategy.pdf
c28e55f3a0ba173f3ec23f17f8abcfd3dee5988e2e6048d7736038c7addd1e17  reports/bank-of-anthos-schema-validation.txt
```

## Key metrics

| Stage | Count |
|---|---|
| Findings discovered | 175 |
| Set aside by scope rules (5 in test or example code, 9 in documentation) | 14 |
| Production findings (76 in production code and configuration, 85 in deployment overlays) | 161 |
| Production findings on cryptographic assets | 111 |
| Production findings on container base images | 18 |
| Production findings on a Java runtime that a script installs | 1 |
| Production findings that are not a cryptographic asset (30 static credentials, 1 token decode that verifies nothing) | 31 |
| Verified automatically by a high-confidence rule | 131 |
| Confirmed by a recorded verdict; the reason for each is in Appendix A of the Blast-Radius Report | 30 |
| Awaiting review | 0 |

| CBOM content | Count |
|---|---|
| Components | 49 |
| Cryptographic assets (6 algorithms, 24 protocols, 3 certificates, 1 key) | 34 |
| Algorithm of that key, counted with the key | 1 |
| Services | 7 |
| Repository | 1 |
| Container base images | 5 |
| Java runtime | 1 |
| Dependency entries | 50 |
| CycloneDX 1.6 schema errors | 0 |

Every cryptographic asset carries file and line evidence and the ID of the finding it came from.
RS256 is modelled twice, as `sign` and as `verify`, so the dependency graph shows which service
issues tokens and which services only check them.

## Cryptographic assets by queue

| Queue | Assets | Findings | Where | Quantum exposure |
|---|---|---|---|---|
| Queue 1: confidentiality in transit | 21 | 35 | A load-balancer SSL policy with a TLS 1.0 floor, four TLS ingresses, plain HTTP between services (1) and at load balancers, ingresses and the Istio gateway (7), PostgreSQL connections (4) and servers (4) that do not require TLS | Harvest now, decrypt later. Recorded traffic is exposed from the day it is captured |
| Queue 2: signing, PKI and key management | 8 | 68 | RS256 hard-coded at 8 call sites (1 signing, 7 verifying), one RSA-4096 signing key committed 3 times, with 51 findings where it is stored, mounted or loaded, three X.509 certificates, and one RSA-2048 key and one signing command in a certificate setup script | Forgery once a quantum computer exists. Nothing recorded today is at risk, so these come second |
| Queue 3: no migration needed | 2 | 3 | bcrypt password hashing, and SHA-256 | None. Not broken by Shor's algorithm |
| Delegated to a runtime sidecar | 2 | 4 | PostgreSQL connections to a loopback address, where the Cloud SQL Auth Proxy, running as a sidecar, takes over | Not visible in source. TLS is terminated by the sidecar, so these are not counted as quantum-safe |
| Outside the queues until checked | 1 | 1 | A connection to a loopback address whose peer only a runtime check can name | Not known from source |

That is 34 assets and 111 of the 161 production findings. The other 50 are the 18 on container base
images, the one on a Java runtime and the 31 that are not a cryptographic asset.

## Highlighted findings

| Finding | Evidence in the target | Why it matters |
|---|---|---|
| The edge still accepts TLS 1.0 | `iac/tf-multienv-cicd-anthos-autopilot/env-production.tf:220-221` sets `profile = "COMPATIBLE"` and `min_tls_version = "TLS_1_0"`. `src/frontend/k8s/overlays/production/frontend-config.yaml:19` applies the policy | Traffic at the edge can still negotiate TLS 1.0, which has no hybrid key exchange, so it can be recorded today and decrypted later |
| RS256 as a literal in every verifier | `JWTVerifierGenerator.java` in `balancereader`, `ledgerwriter`, `transactionhistory` and `ledgermonolith`, plus the Python verifiers in `contacts` and `frontend`. Signed in `src/accounts/userservice/userservice.py:200` | No `kid` and no JWKS reference was found in the repository, so changing the algorithm means deploying seven services at once |
| One signing key, three copies | `extras/jwt/jwt-secret.yaml:23`, `extras/cloudsql/kubernetes-manifests/jwt-secret.yaml:23` and `iac/acm-multienv-cicd-anthos-autopilot/base/jwt-secret.yaml:23` | The three manifests return the same public-key fingerprint, so the copies are one CBOM asset, shared across seven services: one rotation, and that many places to change |
| Service-to-service calls in plain HTTP | `src/frontend/frontend.py:662-672` | No transport encryption between services to upgrade to hybrid key exchange later |

## A false positive the rules exclude

A text search sees `jwt.decode` next to `RS256` twice in `frontend.py` and reports two RSA
verifications. The first one reads claims with signature checking switched off:

```python
# src/frontend/frontend.py:616
def decode_token(token):
    return jwt.decode(algorithms='RS256',
                      jwt=token,
                      options={"verify_signature": False})
```

No signature primitive runs, so it is not a cryptographic asset. The rule excludes it structurally,
on the parsed call, and a separate informational rule records it. The CBOM lists it among the
findings it leaves out, with the reason, so the count stays auditable.

## Verify it yourself

Check the checksums:

```bash
sha256sum -c SHA256SUMS.txt          # macOS: shasum -a 256 -c SHA256SUMS.txt
```

The SHA-256 of `bank-of-anthos-cbom.json` is also printed in each PDF.

Validate against the CycloneDX 1.6 schema with
[`check-jsonschema`](https://github.com/python-jsonschema/check-jsonschema), which fetches the official
schema from the CycloneDX specification repository:

```bash
pipx run check-jsonschema \
  --schemafile https://raw.githubusercontent.com/CycloneDX/specification/1.6.1/schema/bom-1.6.schema.json \
  bank-of-anthos-cbom.json
```

It reports a valid BOM (checked with check-jsonschema 0.40.0). To validate offline, use
[`cyclonedx-cli`](https://github.com/CycloneDX/cyclonedx-cli), which bundles the schemas:

```bash
cyclonedx validate --input-file bank-of-anthos-cbom.json \
  --input-format json --input-version v1_6 --fail-on-errors
```

## Licence and attribution

The CBOM, the reports, the CSV files, the validation report and this README are © 2026 Aldgate Cipher, licensed
under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

`bank-of-anthos` itself is © Google LLC, licensed under the
[Apache License 2.0](https://github.com/GoogleCloudPlatform/bank-of-anthos/blob/main/LICENSE). The CBOM
and the reports cite its file paths and short configuration values as evidence. Aldgate Cipher is not
affiliated with Google, and this audit is not endorsed by Google.

## Contact

The full write-up is at [aldgatecipher.co.uk/sample-audit](https://aldgatecipher.co.uk/sample-audit/).
More about the practice: [aldgatecipher.co.uk](https://aldgatecipher.co.uk).
For the same inventory of your own repositories: [hello@aldgatecipher.co.uk](mailto:hello@aldgatecipher.co.uk)
