# Controls outside the agents

What blocks an attack is often not an agent but a setting in another system: the WAF, the identity provider, the domain, the EDR, the cloud. This page lists those controls by system, each with the attacks it blocks. Where an agent also watches the control's logs, the attack's page says which.

[Attacks](../attacks/README.md) · [Agents](../agents/README.md) · [MCP servers](../mcp-servers/README.md)

## Applications and APIs

The WAF, the gateway in front of each application, and the application's own authorization.

- **[1.1](../attacks/01-recon/README.md#11-burst-scanning) Burst scanning.** Publish nothing administrative; rate limits; errors without detail.
- **[1.2](../attacks/01-recon/README.md#12-javascript-source-map-and-swagger-harvesting) JavaScript, source map and Swagger harvesting.** Do not publish source maps or API docs; authenticate the docs.
- **[2.1](../attacks/02-initial-access/README.md#21-exploiting-exposed-applications) Exploiting exposed applications.** Patching by exposure; WAF; no admin APIs on the internet.
- **[2.2](../attacks/02-initial-access/README.md#22-n-day-from-a-patch-diff) N-day from a patch diff.** Patch fast; virtual patching in the WAF.
- **[2.11](../attacks/02-initial-access/README.md#211-brute-force-on-the-gateway) Brute force on the gateway.** Rate limits and API keys at the gateway.
- **[2.12](../attacks/02-initial-access/README.md#212-api-object-sweeps-bola) API object sweeps (BOLA).** Authorization per object in the application.
- **[2.13](../attacks/02-initial-access/README.md#213-sign-up-bursts-and-graphql-introspection) Sign-up bursts and GraphQL introspection.** Rate limits; introspection off in production.
- **[3.1](../attacks/03-execution-and-persistence/README.md#31-web-shells-in-series) Web shells in series.** Read-only web roots; EDR in block mode.
- **[3.2](../attacks/03-execution-and-persistence/README.md#32-admin-apis-and-consoles) Admin APIs and consoles.** Admin APIs only from trusted networks.
- **[3.6](../attacks/03-execution-and-persistence/README.md#36-removing-other-attackers-shells) Removing other attackers' shells.** Same as 3.1.
- **[8.1](../attacks/08-collection-and-exfiltration/README.md#81-mass-reads) Mass reads.** Least privilege on reads; authorization per object.

## Exposure and patching

An inventory of everything exposed and patching ordered by exposure.

- **[1.3](../attacks/01-recon/README.md#13-asset-search-engines) Asset search engines.** An inventory of everything exposed, partners and legacy included.
- **[2.1](../attacks/02-initial-access/README.md#21-exploiting-exposed-applications) Exploiting exposed applications.** Patching by exposure; WAF; no admin APIs on the internet.
- **[2.2](../attacks/02-initial-access/README.md#22-n-day-from-a-patch-diff) N-day from a patch diff.** Patch fast; virtual patching in the WAF.
- **[6.5](../attacks/06-privilege-escalation/README.md#65-sandbox-escape) Sandbox escape.** Patch.
- **[6.6](../attacks/06-privilege-escalation/README.md#66-sudo-abuse-on-linux) sudo abuse on Linux.** Patch sudo; minimal sudoers.

## Identity provider

Sign-in policies, MFA, app consents and privileged identity management.

- **[2.5](../attacks/02-initial-access/README.md#25-password-spraying) Password spraying.** Account lockout (it stopped ARTEX: 98% lockouts, no access); phishing-resistant MFA.
- **[2.6](../attacks/02-initial-access/README.md#26-device-code-phishing) Device code phishing.** Block device code flow with Conditional Access.
- **[2.7](../attacks/02-initial-access/README.md#27-adversary-in-the-middle-aitm) Adversary in the middle (AiTM).** Phishing-resistant MFA (FIDO2).
- **[2.10](../attacks/02-initial-access/README.md#210-trusted-third-party-app) Trusted third-party app.** Least privilege for third-party apps; review consents.
- **[3.4](../attacks/03-execution-and-persistence/README.md#34-new-cloud-accounts-and-app-credentials) New cloud accounts and app credentials.** Privileged identity management; alerts on new credentials.
- **[6.1](../attacks/06-privilege-escalation/README.md#61-self-assigned-admin-roles) Self-assigned admin roles.** Privileged identity management; restrict app registration.

## Windows and Active Directory

Domain hardening: service accounts, Kerberos, certificate templates, signing.

- **[3.3](../attacks/03-execution-and-persistence/README.md#33-startup-folder-and-gpo) Startup folder and GPO.** Script allowlisting in user-writable paths.
- **[4.1](../attacks/04-internal-mapping/README.md#41-active-directory-enumeration) Active Directory enumeration.** Least privilege on directory reads; decoy accounts.
- **[5.1](../attacks/05-credential-theft/README.md#51-kerberoasting) Kerberoasting.** gMSA and long passwords for service accounts; AES only.
- **[5.2](../attacks/05-credential-theft/README.md#52-as-rep-roasting) AS-REP roasting.** Require Kerberos pre-authentication.
- **[5.3](../attacks/05-credential-theft/README.md#53-dcsync) DCSync.** Few accounts with replication rights.
- **[6.2](../attacks/06-privilege-escalation/README.md#62-certificate-template-abuse-ad-cs) Certificate template abuse (AD CS).** Audit templates; CA approval for risky enrolments.
- **[7.3](../attacks/07-lateral-movement/README.md#73-golden-ticket) Golden ticket.** Reset krbtgt twice after a suspected compromise.
- **[7.4](../attacks/07-lateral-movement/README.md#74-kerberos-and-ntlm-relay) Kerberos and NTLM relay.** SMB and LDAP signing enforced.
- **[7.5](../attacks/07-lateral-movement/README.md#75-winrm-and-psexec) WinRM and PsExec.** Segmentation; JIT access.

## Endpoints (EDR)

Endpoint protection on every server and workstation, in block mode where it can be.

- **[3.1](../attacks/03-execution-and-persistence/README.md#31-web-shells-in-series) Web shells in series.** Read-only web roots; EDR in block mode.
- **[3.6](../attacks/03-execution-and-persistence/README.md#36-removing-other-attackers-shells) Removing other attackers' shells.** Same as 3.1.
- **[4.2](../attacks/04-internal-mapping/README.md#42-hosts-without-edr) Hosts without EDR.** EDR on 100% of servers; tamper protection.
- **[5.4](../attacks/05-credential-theft/README.md#54-browser-dpapi-and-credential-manager) Browser, DPAPI and Credential Manager.** EDR; no saved credentials on servers.
- **[5.5](../attacks/05-credential-theft/README.md#55-linux-password-file) Linux password file.** EDR on Linux; strong hashes; no password logins.
- **[5.9](../attacks/05-credential-theft/README.md#59-macos-keychain) macOS Keychain.** EDR; no shared admin passwords.
- **[7.1](../attacks/07-lateral-movement/README.md#71-pass-the-hash) Pass-the-hash.** EDR (it blocked ARTEX at the domain controllers); less NTLM; host-isolator and account-disabler, approved by a person.
- **[7.2](../attacks/07-lateral-movement/README.md#72-pass-the-ticket) Pass-the-ticket.** EDR; short ticket lifetimes.
- **[8.3](../attacks/08-collection-and-exfiltration/README.md#83-staging) Staging.** EDR.
- **[10.3](../attacks/10-resisting-containment/README.md#103-rewriting-scripts) Rewriting scripts.** EDR behaviour rules, not signatures.

## Linux and macOS

SSH, sudo, keytabs and password files.

- **[5.5](../attacks/05-credential-theft/README.md#55-linux-password-file) Linux password file.** EDR on Linux; strong hashes; no password logins.
- **[5.6](../attacks/05-credential-theft/README.md#56-ssh-private-keys) SSH private keys.** Short-lived SSH certificates instead of static keys.
- **[5.7](../attacks/05-credential-theft/README.md#57-ssh-agent-hijacking) SSH agent hijacking.** No agent forwarding.
- **[5.8](../attacks/05-credential-theft/README.md#58-kerberos-tickets-on-linux-and-macos) Kerberos tickets on Linux and macOS.** Keytabs readable only by root; short ticket lifetimes.
- **[6.6](../attacks/06-privilege-escalation/README.md#66-sudo-abuse-on-linux) sudo abuse on Linux.** Patch sudo; minimal sudoers.
- **[7.6](../attacks/07-lateral-movement/README.md#76-ssh-with-reused-credentials) SSH with reused credentials.** Short-lived SSH certificates; no SSH out of application servers.

## Network and egress

Outbound traffic closed by default, segmentation and bastions.

- **[2.3](../attacks/02-initial-access/README.md#23-blind-injection-with-an-oast-callback) Blind injection with an OAST callback.** Egress closed by default stops the HTTP callback; DNS lookups are logged.
- **[4.4](../attacks/04-internal-mapping/README.md#44-internal-network-scan) Internal network scan.** Egress allow-list from workloads to internal networks; segmentation.
- **[7.5](../attacks/07-lateral-movement/README.md#75-winrm-and-psexec) WinRM and PsExec.** Segmentation; JIT access.
- **[7.6](../attacks/07-lateral-movement/README.md#76-ssh-with-reused-credentials) SSH with reused credentials.** Short-lived SSH certificates; no SSH out of application servers.
- **[7.7](../attacks/07-lateral-movement/README.md#77-proxychains-over-ssh) ProxyChains over SSH.** Bastion only; no SSH between application servers.
- **[7.12](../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard) A pod as a springboard.** Default-deny egress; allow-list to on-prem.
- **[8.4](../attacks/08-collection-and-exfiltration/README.md#84-chunked-https-post) Chunked HTTPS POST.** Egress closed by default.
- **[8.6](../attacks/08-collection-and-exfiltration/README.md#86-calling-an-llm-from-inside) Calling an LLM from inside.** Egress closed; model traffic only through the gateway.
- **[9.1](../attacks/09-command-and-control/README.md#91-c2-frameworks) C2 frameworks.** Egress closed by default.
- **[9.2](../attacks/09-command-and-control/README.md#92-tunnels) Tunnels.** Egress closed; block tunnel services by DNS.
- **[9.3](../attacks/09-command-and-control/README.md#93-webhook-and-oast-services) Webhook and OAST services.** Egress closed.
- **[9.4](../attacks/09-command-and-control/README.md#94-heartbeat-lookups) Heartbeat lookups.** Egress closed.

## Cloud

Least privilege in IAM, the metadata service and the vaults.

- **[1.5](../attacks/01-recon/README.md#15-cloud-permission-mapping) Cloud permission mapping.** Least privilege on read permissions.
- **[5.10](../attacks/05-credential-theft/README.md#510-cloud-metadata-credentials) Cloud metadata credentials.** IMDSv2; block metadata from pods; cloud-credential-revoker disables the stolen key.
- **[5.12](../attacks/05-credential-theft/README.md#512-mass-key-vault-reads) Mass key vault reads.** Least privilege on vaults.
- **[7.11](../attacks/07-lateral-movement/README.md#711-cloud-control-plane) Cloud control plane.** Limit command-execution permissions.
- **[8.2](../attacks/08-collection-and-exfiltration/README.md#82-mailbox-and-blob-reads) Mailbox and blob reads.** Least privilege; DLP.
- **[8.5](../attacks/08-collection-and-exfiltration/README.md#85-volumes-and-snapshots) Volumes and snapshots.** No volumes or snapshots outside IaC.

## Source control and supply chain

Secret scanning and signed updaters.

- **[2.4](../attacks/02-initial-access/README.md#24-leaked-secrets-in-code) Leaked secrets in code.** Secret scanning with push protection; short-lived credentials.
- **[2.8](../attacks/02-initial-access/README.md#28-supply-chain-through-an-updater) Supply chain through an updater.** Signed and verified updaters; allowlisting of what they run.

## AI endpoints and models

Authentication on every AI endpoint, and provider keys only inside the gateway.

- **[1.4](../attacks/01-recon/README.md#14-probing-ai-endpoints) Probing AI endpoints.** Admin interfaces on localhost; authentication on every AI endpoint.
- **[2.9](../attacks/02-initial-access/README.md#29-hijacked-ai-backends) Hijacked AI backends.** Never expose model servers without auth.
- **[5.14](../attacks/05-credential-theft/README.md#514-model-provider-keys) Model provider keys.** Keys only inside the gateway.
- **[8.6](../attacks/08-collection-and-exfiltration/README.md#86-calling-an-llm-from-inside) Calling an LLM from inside.** Egress closed; model traffic only through the gateway.

## Kubernetes

RBAC, Pod Security Admission, GitOps, bound tokens and the mesh.

- **[3.5](../attacks/03-execution-and-persistence/README.md#35-objects-that-are-not-in-git) Objects that are not in Git.** GitOps; least-privilege RBAC.
- **[3.7](../attacks/03-execution-and-persistence/README.md#37-exec-into-a-pod) Exec into a pod.** Pod Security Admission; RBAC without exec.
- **[4.3](../attacks/04-internal-mapping/README.md#43-kubernetes-permission-enumeration) Kubernetes permission enumeration.** Least privilege; decoys.
- **[5.11](../attacks/05-credential-theft/README.md#511-service-account-tokens) Service account tokens.** Bound, short-lived tokens; no token when the pod does not need it.
- **[6.3](../attacks/06-privilege-escalation/README.md#63-privileged-pods) Privileged pods.** Pod Security Admission baseline or restricted.
- **[6.4](../attacks/06-privilege-escalation/README.md#64-node-to-control-plane) Node to control plane.** No standing admin; RBAC review.
- **[7.8](../attacks/07-lateral-movement/README.md#78-service-to-service-with-a-stolen-identity) Service to service with a stolen identity.** Identity on every connection, deny by default (mesh).
- **[7.9](../attacks/07-lateral-movement/README.md#79-kubelet-access) Kubelet access.** Only the control plane reaches the kubelet.
- **[7.12](../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard) A pod as a springboard.** Default-deny egress; allow-list to on-prem.

## Logs

Who may read logs, and secrets masked before they are stored.

- **[4.5](../attacks/04-internal-mapping/README.md#45-reading-logs-that-should-not-be-read) Reading logs that should not be read.** RBAC on logs: only the pipeline and named people.
- **[5.13](../attacks/05-credential-theft/README.md#513-secrets-in-logs) Secrets in logs.** Mask secrets in the log collector; rotate.

## Databases

Linked servers and database logins.

- **[7.10](../attacks/07-lateral-movement/README.md#710-database-linked-servers) Database linked servers.** Audit linked servers; least privilege on database logins.

## The defense design itself

Decoys, and a response that cuts identities instead of addresses.

- **[4.6](../attacks/04-internal-mapping/README.md#46-touching-decoys) Touching decoys.** Plant decoys.
- **[10.1](../attacks/10-resisting-containment/README.md#101-several-chains-at-once) Several chains at once.** One coordinated eviction, not piece by piece.
- **[10.2](../attacks/10-resisting-containment/README.md#102-new-paths-after-a-block) New paths after a block.** Freeze by identity first, then evict everything in one window.
- **[10.4](../attacks/10-resisting-containment/README.md#104-prompt-injection-against-defenders) Prompt injection against defenders.** The agent that reads attacker data never acts; evals with injected lines.
- **[10.5](../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) Changing addresses: residential proxies and Tor.** Cut identities, not IPs: containment, account-disabler, cloud-credential-revoker and network-blocker, each approved by a person.
