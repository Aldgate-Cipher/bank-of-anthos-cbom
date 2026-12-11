# Bank of Anthos: reference post-quantum cryptographic audit

A CycloneDX 1.6 Cryptography Bill of Materials (CBOM), secret values masked, for Google Cloud's open-source
[`bank-of-anthos`](https://github.com/GoogleCloudPlatform/bank-of-anthos) microservice banking stack,
with the pack generated from it: the Cryptographic Blast-Radius Report, the PQC Remediation Strategy, an
executive brief, an attestation, and the remediation backlog and occurrence list as CSV. Published by [Aldgate Cipher](https://aldgatecipher.co.uk) as an example of our Tier 1
Cryptographic Discovery Audit deliverable. The same figures are on the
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
| [`bank-of-anthos-cbom.json`](bank-of-anthos-cbom.json) | The CycloneDX 1.6 CBOM (117 KB) |
| [`reports/bank-of-anthos-blast-radius-report.pdf`](reports/bank-of-anthos-blast-radius-report.pdf) | Cryptographic Blast-Radius Report (11 pages): where cryptography is shared, what one change reaches, and the reason recorded for each reviewer verdict |
| [`reports/bank-of-anthos-remediation-strategy.pdf`](reports/bank-of-anthos-remediation-strategy.pdf) | PQC Remediation Strategy & Migration Roadmap (18 pages): the queues, the sequenced roadmap, the System Disposition Register and the supplier annex |
| [`reports/bank-of-anthos-executive-brief.pdf`](reports/bank-of-anthos-executive-brief.pdf) | PQC Executive Brief (2 pages): the post-quantum position, the first 90 days and the decisions for the system owner |
| [`reports/bank-of-anthos-attestation.pdf`](reports/bank-of-anthos-attestation.pdf) | Assessment Attestation (2 pages): scope, provenance, coverage and handling of source code, with the SHA-256 of each deliverable |
| [`reports/bank-of-anthos-backlog.csv`](reports/bank-of-anthos-backlog.csv) | The remediation backlog: one row per action and per asset, with its verification command and acceptance criteria |
| [`reports/bank-of-anthos-occurrences.csv`](reports/bank-of-anthos-occurrences.csv) | Every occurrence: finding ID, asset, queue, file and line |
| [`validation-report.txt`](validation-report.txt) | The lines of the build's validation output that concern the published CBOM |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | SHA-256 checksums of the CBOM and the six files under `reports/` |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International |

Every document is generated from the CBOM by code: every figure, commit and finding ID in them is read
from the inventory, and each PDF cites the CBOM by its SHA-256. Supplier statement-of-intent drafts are
produced for client engagements and are not part of this public reference set. The files are
byte-identical to the downloads on the Sample Audit page:

```
55641eb1d982ff8c7b73bc5d6350baf8887501d690768e7eeb8c72dc8c6974ee  bank-of-anthos-cbom.json
98c80e6b43f716e5d3d5559d9ed173c1862f9cf719cc57bf0b2d92d3c9821a74  reports/bank-of-anthos-attestation.pdf
eebf153dedf47cc52c97da98fa9b69cbe419c072097f702ace1f237742daf9e7  reports/bank-of-anthos-backlog.csv
b627e571f3d483ec43a469dccc2681aabfcd8218c22a570ed0cf8947f9f20042  reports/bank-of-anthos-blast-radius-report.pdf
8119a064a8bc03dcbd3612839bd68b6fa5395b4b2c3c768da6b2cfbf72cd2655  reports/bank-of-anthos-executive-brief.pdf
c58ce01c1507e746eab8935ca93aa31a408a4d82fc3fddb4482b2dc7ee1980d8  reports/bank-of-anthos-occurrences.csv
8c8273744cc86da7f8686eb74dc1e9d4890db036ad48fc39e234645d92c87e3a  reports/bank-of-anthos-remediation-strategy.pdf
```

## Key metrics

| Stage | Count |
|---|---|
| Findings discovered | 120 |
| Set aside by scope rules (5 in test or example code, 5 in documentation) | 10 |
| Production findings (58 in production code and configuration, 52 in deployment overlays) | 110 |
| Production findings on cryptographic assets | 96 |
| Production findings on container base images | 10 |
| Production findings that are not a cryptographic asset (3 static credentials, 1 token decode that verifies nothing) | 4 |
| Verified automatically by a high-confidence rule | 83 |
| Confirmed by a reviewer's verdict; the reason for each is in Appendix A of the Blast-Radius Report | 27 |
| Awaiting review | 0 |

| CBOM content | Count |
|---|---|
| Components | 32 |
| Cryptographic assets (5 algorithms, 12 protocols, 3 certificates, 1 key) | 21 |
| Services | 7 |
| Repository | 1 |
| Container base images | 3 |
| Dependency entries | 33 |
| CycloneDX 1.6 schema errors | 0 |

Every cryptographic asset carries file and line evidence and the ID of the finding it came from.
RS256 is modelled twice, as `sign` and as `verify`, so the dependency graph shows which service
issues tokens and which services only check them.

## Cryptographic assets by queue

| Queue | Assets | Findings | Where | Quantum exposure |
|---|---|---|---|---|
| Queue 1: confidentiality in transit | 9 | 23 | A load-balancer SSL policy with a TLS 1.0 floor, two TLS ingresses, plain HTTP between services and at the Istio gateway (2), PostgreSQL connections that do not require TLS (4) | Harvest now, decrypt later. Recorded traffic is exposed from the day it is captured |
| Queue 2: signing, PKI and key management | 8 | 66 | RS256 hard-coded at 8 call sites (1 signing, 7 verifying), one RSA-4096 signing key committed 3 times, with 46 findings where it is stored, mounted or loaded, two further RSA key uses, three X.509 certificates | Forgery once a quantum computer exists. Nothing recorded today is at risk, so these come second |
| Queue 3: already quantum-safe | 1 | 2 | bcrypt password hashing | None. Not broken by Shor's algorithm |
| Delegated to a runtime sidecar | 3 | 5 | PostgreSQL connections to a loopback address, where a sidecar proxy such as the Cloud SQL Auth Proxy takes over | Not visible in source. TLS is terminated by the sidecar, so these are not counted as quantum-safe |

That is 21 assets and 96 of the 110 production findings. The other 14 are the 10 on container base
images and the 4 that are not a cryptographic asset.

## Highlighted findings

| Finding | Evidence in the target | Why it matters |
|---|---|---|
| The edge still accepts TLS 1.0 | `iac/tf-multienv-cicd-anthos-autopilot/env-production.tf:220-221` sets `profile = "COMPATIBLE"` and `min_tls_version = "TLS_1_0"`. `src/frontend/k8s/overlays/production/frontend-config.yaml:19` applies the policy | Traffic at the edge can still negotiate TLS 1.0, which has no hybrid key exchange, so it can be recorded today and decrypted later |
| RS256 as a literal in every verifier | `JWTVerifierGenerator.java` in `balancereader`, `ledgerwriter`, `transactionhistory` and `ledgermonolith`, plus the Python verifiers in `contacts` and `frontend`. Signed in `src/accounts/userservice/userservice.py:200` | There is no `kid` and no JWKS, so changing the algorithm means deploying seven services at once |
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
