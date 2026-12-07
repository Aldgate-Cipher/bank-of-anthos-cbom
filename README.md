# Bank of Anthos: reference post-quantum cryptographic audit

An unredacted CycloneDX 1.6 Cryptography Bill of Materials (CBOM) for Google Cloud's open-source
[`bank-of-anthos`](https://github.com/GoogleCloudPlatform/bank-of-anthos) microservice banking stack,
published by [Aldgate Cipher](https://aldgatecipher.co.uk) as an example of our Tier 1 Cryptographic
Discovery Audit deliverable. The triage and the remediation roadmap that go with it are on the
[Sample Audit](https://aldgatecipher.co.uk/sample-audit/) page.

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
| [`bank-of-anthos-cbom.json`](bank-of-anthos-cbom.json) | The CycloneDX 1.6 CBOM (73 KB) |
| [`validation-report.txt`](validation-report.txt) | Output of the schema and integrity check run when the CBOM was built |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | SHA-256 checksum of the CBOM |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International |

The CBOM is byte-identical to the download on the Sample Audit page:

```
2c5585ef5ca34099f119440743f8a50603bbe2508e069b99b080e7acff7494cb  bank-of-anthos-cbom.json
```

## Key metrics

| Stage | Count |
|---|---|
| Raw scanner hits | 137 |
| Findings after de-duplication (23 duplicate hits removed) | 114 |
| Findings in production code paths, each cited line read | 57 |
| Findings in optional deployment overlays, tests and documentation, tagged by scope and kept out of the production counts | 57 |

| CBOM content | Count |
|---|---|
| Components | 25 |
| Cryptographic assets (5 algorithms, 6 protocols, 3 certificates, 1 key) | 15 |
| Applications | 7 |
| Container base images | 3 |
| Dependency entries | 26 |
| CycloneDX 1.6 schema errors | 0 |

Every cryptographic asset carries file and line evidence and the ID of the finding it came from.
RS256 is modelled twice, as `sign` and as `verify`, so the dependency graph shows which service
issues tokens and which services only check them.

## Production findings by queue

| Queue | Findings | Where | Quantum exposure |
|---|---|---|---|
| Confidentiality in transit | 13 | Plain HTTP between services (6), PostgreSQL connections that do not require TLS (4), edge TLS policy and certificates with a TLS 1.0 floor (3) | Harvest now, decrypt later. Recorded traffic is exposed from the day it is captured |
| Signing and key management | 30 | RS256 hard-coded at 8 call sites in 7 services, one RSA-4096 key committed 3 times, 22 key loading and distribution points | Forgery once a quantum computer exists. Not harvestable: login tokens are short-lived |
| Already quantum-safe | 14 | bcrypt password hashing, container base images, one unverified token decode, one loopback database connection | None. Not broken by Shor's algorithm |

## Highlighted findings

| Finding | Evidence in the target | Why it matters |
|---|---|---|
| The edge still accepts TLS 1.0 | `iac/tf-multienv-cicd-anthos-autopilot/env-production.tf:220-221` sets `profile = "COMPATIBLE"` and `min_tls_version = "TLS_1_0"`. `src/frontend/k8s/overlays/production/frontend-config.yaml:19` applies the policy | Found by Terraform inspection, then tied to the Kubernetes `FrontendConfig` that applies it |
| RS256 as a literal in every verifier | `JWTVerifierGenerator.java` in `balancereader`, `ledgerwriter`, `transactionhistory` and `ledgermonolith`, plus the Python verifiers in `contacts` and `frontend`. Signed in `src/accounts/userservice/userservice.py:200` | There is no `kid` and no JWKS, so changing the algorithm means deploying seven services at once |
| One signing key, three copies | `extras/jwt/jwt-secret.yaml:23`, `extras/cloudsql/kubernetes-manifests/jwt-secret.yaml:23` and `iac/acm-multienv-cicd-anthos-autopilot/base/jwt-secret.yaml:23` | The three manifests return the same public-key fingerprint, so six findings became one CBOM asset |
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
on the parsed call, and a separate informational rule records it. It was one of six wrong answers
caught and fixed during verification, including a file the scanner had silently skipped.

## Verify it yourself

Check the checksum:

```bash
sha256sum -c SHA256SUMS.txt          # macOS: shasum -a 256 -c SHA256SUMS.txt
```

Validate against the CycloneDX 1.6 schema, offline, with
[`cyclonedx-cli`](https://github.com/CycloneDX/cyclonedx-cli), which bundles the schemas:

```bash
cyclonedx validate --input-file bank-of-anthos-cbom.json \
  --input-format json --input-version v1_6 --fail-on-errors
```

Or with [`check-jsonschema`](https://github.com/python-jsonschema/check-jsonschema), which fetches
the official schema from the CycloneDX specification repository:

```bash
pipx run check-jsonschema \
  --schemafile https://raw.githubusercontent.com/CycloneDX/specification/1.6.1/schema/bom-1.6.schema.json \
  bank-of-anthos-cbom.json
```

Both report a valid BOM (checked with cyclonedx-cli 0.33.1 and check-jsonschema 0.36.2).

## Licence and attribution

The CBOM, the validation report and this README are © 2026 Aldgate Cipher, licensed under
[Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

`bank-of-anthos` itself is © Google LLC, licensed under the
[Apache License 2.0](https://github.com/GoogleCloudPlatform/bank-of-anthos/blob/main/LICENSE). The CBOM
cites its file paths and short configuration values as evidence. Aldgate Cipher is not affiliated with
Google, and this audit is not endorsed by Google.

## Contact

The full write-up is at [aldgatecipher.co.uk/sample-audit](https://aldgatecipher.co.uk/sample-audit/).
For the same inventory of your own repositories: [hello@aldgatecipher.co.uk](mailto:hello@aldgatecipher.co.uk)
