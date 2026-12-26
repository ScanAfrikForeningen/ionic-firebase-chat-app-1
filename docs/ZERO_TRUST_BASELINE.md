# Zero Trust security baseline — ionic-firebase-chat-app-1

Status: proposed on isolated review branch; NOT a compliance certification or active production enforcement.
References: NIST SP 800-207 (https://csrc.nist.gov/pubs/sp/800/207/final); OWASP API Security Top 10 2023 (https://owasp.org/API-Security/editions/2023/en/0x11-t10/).

## Application-specific scope
Firebase Auth and Firestore/Realtime Database rules; test participant membership and unauthorized message reads/writes in Firebase emulator.

## Mandatory design requirements
- Explicitly enumerate public routes and data. Default-deny all other operations. Public publication need not require login, but protected data must not appear in public responses.
- Verify identity server-side on each protected request: trusted issuer, signature, audience, expiry and revocation/session state. Never trust client-supplied user, tenant, institution, role, device, internal network or forwarded headers.
- Evaluate action, object, property, tenant/membership, resource state and risk. Authorize the object independently of the route; use least privilege and step-up MFA for high-impact human actions. Service accounts have distinct identities and narrow scopes; do not reuse credentials between ingestion, publishing, billing and administration.
- Use short-lived credentials, rotation, TLS, secure storage and verifiable device posture where appropriate; do not treat an enrolled device as automatic authorization.
- Keep policy decision/enforcement server-side; enforce database RLS and storage policies using verified identities. Service-role credentials bypass RLS: keep server-only and apply explicit checks before privileged queries.
- Validate schema, size and permitted properties; impose rate, concurrency, cost and timeout limits. Prevent SSRF via allowlists and safe DNS/redirect handling; validate and authenticate third-party responses and webhooks with replay protection.
- Minimize errors and response fields. Record authorization decision, actor reference, resource reference, timestamp, request correlation and reason without secrets, tokens or unnecessary personal data. Restrict and protect logs.
- Require explicit approval for financial, editorial, broadcast, publication and regulated-product actions as relevant. AI tools operate under scoped service identity, never inherited human administrator rights.
- Maintain current endpoint and integration inventory; patch dependencies, scan secrets, isolate staging and require reviewed changes, rollback and incident response.
- Use the OWASP API 2023 categories API1–API10 as a test mapping: object authorization, authentication, property authorization, resource limits, function authorization, sensitive business flows, SSRF, configuration, inventory, and third-party API use.

## Release acceptance — evidence required (initially OPEN)
- [ ] Enumerate routes, callers, objects, roles, tenants, service credentials and data classifications.
- [ ] Anonymous protected access denied; explicit public routes still operate.
- [ ] Invalid, expired, wrong-audience and revoked tokens denied.
- [ ] Cross-user and cross-tenant access and unauthorized property updates denied.
- [ ] Ordinary users cannot call administrator or workflow approval operations.
- [ ] Ingestion/service credentials cannot approve, publish, pay, or administer.
- [ ] RLS/storage policy tests pass as anonymous, users of different tenants, and authorized operator.
- [ ] Abuse thresholds, SSRF defenses, webhook signature and replay tests pass where relevant.
- [ ] Audit evidence and privacy review complete; credentials absent from client bundles and logs.
- [ ] Existing legitimate clients and public services pass regression; backup, rollback and production approval recorded.

No blanket policy or database grants change is authorized by the existence of this file. Merge after review; activate endpoint controls only after acceptance tests and staging qualification.
