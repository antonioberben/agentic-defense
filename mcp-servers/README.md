# The 26 MCP servers

One MCP server per data source, and one per action. Read servers only read; each action server has one tool per action and one agent that may call it. Every server sits behind agentgateway, which decides by the agent's identity which tools it sees and with which arguments.

The servers are yours to write or adopt: each is a small service that wraps an API you already have (the log backend, the event collector, the EDR console, the cloud API). Run them in a `defense-mcp` namespace, one Deployment and one Service per server, each with one narrow credential for its source. Tools are deterministic and return identities, not IP addresses: the model never sees a raw log.

| File | What it configures |
|---|---|
| [agentgateway.yaml](agentgateway.yaml) | For each server: the backend, the route `/mcp/<server>`, and the only tools each agent identity may call |
| [action-guardrails.yaml](action-guardrails.yaml) | An argument check on an action tool: the gateway rejects the call whatever the agent asks |

| Server | Kind | Where |
|---|---|---|
| [gateway-logs](#gateway-logs) | read | web and APIs (any) |
| [dns-logs](#dns-logs) | read | DNS (any) |
| [ztunnel-logs](#ztunnel-logs) | read | Kubernetes |
| [k8s-audit](#k8s-audit) | read | Kubernetes |
| [k8s-api](#k8s-api) | read | Kubernetes |
| [network-flows](#network-flows) | read | network (any) |
| [log-store](#log-store) | read | logs (any) |
| [board](#board) | board | defense platform |
| [idp-audit](#idp-audit) | read | identity |
| [windows-events](#windows-events) | read | Windows and AD |
| [edr](#edr) | read | servers and endpoints |
| [host-logs](#host-logs) | read | Linux and macOS |
| [scm-audit](#scm-audit) | read | source control |
| [cloud-audit](#cloud-audit) | read | cloud |
| [threat-intel](#threat-intel) | read | defense platform |
| [containment](#containment) | action | Kubernetes |
| [credentials](#credentials) | action | Kubernetes |
| [eviction](#eviction) | action | Kubernetes |
| [kill-switch](#kill-switch) | action | defense platform |
| [identity-actions](#identity-actions) | action | identity |
| [endpoint-actions](#endpoint-actions) | action | servers and endpoints |
| [cloud-actions](#cloud-actions) | action | cloud |
| [network-actions](#network-actions) | action | network (any) |
| [vault-actions](#vault-actions) | action | secrets vault |
| [log-pipeline](#log-pipeline) | action | logs (any) |
| [access](#access) | action | defense platform |

### gateway-logs

Web and API access logs: agentgateway, and the load balancers, reverse proxies and WAF in front of every other application.

| | |
|---|---|
| Kind | read |
| Where | web and APIs (any) |
| Tools | `count_http_bursts(window_minutes)`<br>`find_ai_surface_probes(window_minutes)`<br>`count_gateway_auth_failures(window_minutes)`<br>`find_bola_sweeps(window_minutes)`<br>`find_signup_bursts(window_minutes)`<br>`find_defender_anomalies(window_minutes)`<br>`count_distinct_reads_by_identity(window_hours)`<br>`coverage_gateway_logs(window_hours)` |
| Access it needs | read access to those access logs (in Kubernetes, get pods/log in agentgateway-system) |
| Used by | [burst-watcher](../agents/recon-access/README.md#burst-watcher), [ai-surface-watcher](../agents/recon-access/README.md#ai-surface-watcher), [gateway-abuse-watcher](../agents/recon-access/README.md#gateway-abuse-watcher), [api-abuse-watcher](../agents/recon-access/README.md#api-abuse-watcher), [collection-watcher](../agents/lateral-exfil-c2/README.md#collection-watcher), [retro-hunter](../agents/decide-hunt/README.md#retro-hunter), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker), [defender-watcher](../agents/decide-hunt/README.md#defender-watcher) |
| Attacks its agents cover | [1.1](../attacks/01-recon/README.md#11-burst-scanning), [1.2](../attacks/01-recon/README.md#12-javascript-source-map-and-swagger-harvesting), [1.4](../attacks/01-recon/README.md#14-probing-ai-endpoints), [2.11](../attacks/02-initial-access/README.md#211-brute-force-on-the-gateway), [2.12](../attacks/02-initial-access/README.md#212-api-object-sweeps-bola), [2.13](../attacks/02-initial-access/README.md#213-sign-up-bursts-and-graphql-introspection), [8.1](../attacks/08-collection-and-exfiltration/README.md#81-mass-reads), [10.4](../attacks/10-resisting-containment/README.md#104-prompt-injection-against-defenders) |

### dns-logs

DNS query logs: CoreDNS in Kubernetes, and the company's resolvers (Windows DNS, BIND, cloud DNS query logging).

| | |
|---|---|
| Kind | read |
| Where | DNS (any) |
| Tools | `find_oast_lookups(window_minutes)`<br>`find_llm_egress(window_minutes)`<br>`find_callback_lookups(window_minutes)`<br>`find_dns_beacons(window_minutes)`<br>`coverage_dns_logs(window_hours)` |
| Access it needs | read access to the resolvers' query logs (in Kubernetes, get pods/log in kube-system) |
| Used by | [oast-watcher](../agents/recon-access/README.md#oast-watcher), [egress-watcher](../agents/lateral-exfil-c2/README.md#egress-watcher), [callback-watcher](../agents/lateral-exfil-c2/README.md#callback-watcher), [beacon-watcher](../agents/lateral-exfil-c2/README.md#beacon-watcher), [retro-hunter](../agents/decide-hunt/README.md#retro-hunter), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker), [eviction-verifier](../agents/respond-evict/README.md#eviction-verifier) |
| Attacks its agents cover | [2.1](../attacks/02-initial-access/README.md#21-exploiting-exposed-applications), [2.2](../attacks/02-initial-access/README.md#22-n-day-from-a-patch-diff), [2.3](../attacks/02-initial-access/README.md#23-blind-injection-with-an-oast-callback), [7.12](../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard), [8.4](../attacks/08-collection-and-exfiltration/README.md#84-chunked-https-post), [8.6](../attacks/08-collection-and-exfiltration/README.md#86-calling-an-llm-from-inside), [9.1](../attacks/09-command-and-control/README.md#91-c2-frameworks), [9.2](../attacks/09-command-and-control/README.md#92-tunnels), [9.3](../attacks/09-command-and-control/README.md#93-webhook-and-oast-services), [9.4](../attacks/09-command-and-control/README.md#94-heartbeat-lookups), [10.2](../attacks/10-resisting-containment/README.md#102-new-paths-after-a-block) |

### ztunnel-logs

Ztunnel access logs (SPIFFE identity of both ends).

| | |
|---|---|
| Kind | read |
| Where | Kubernetes |
| Tools | `find_new_spiffe_pairs(window_minutes, baseline_hours)`<br>`coverage_ztunnel_logs(window_hours)` |
| Access it needs | get pods/log in istio-system (app=ztunnel) |
| Used by | [lateral-watcher](../agents/lateral-exfil-c2/README.md#lateral-watcher), [retro-hunter](../agents/decide-hunt/README.md#retro-hunter), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker), [eviction-verifier](../agents/respond-evict/README.md#eviction-verifier) |
| Attacks its agents cover | [7.8](../attacks/07-lateral-movement/README.md#78-service-to-service-with-a-stolen-identity), [10.2](../attacks/10-resisting-containment/README.md#102-new-paths-after-a-block) |

### k8s-audit

Kubernetes API server audit log.

| | |
|---|---|
| Kind | read |
| Where | Kubernetes |
| Tools | `find_exec_and_hostpath(window_minutes)`<br>`count_rbac_probes(window_minutes)`<br>`find_risky_pods(window_minutes)`<br>`count_secret_reads(window_minutes)`<br>`find_token_misuse(window_minutes)`<br>`find_decoy_hits(window_minutes)`<br>`find_log_reads(window_minutes)`<br>`read_audit_timeline(identity, window_hours)`<br>`coverage_k8s_audit(window_hours)` |
| Access it needs | read access to the audit log backend (enable an audit policy on the API server first) |
| Used by | every agent that writes findings (9 in all), the coordinator and the hunters |
| Attacks its agents cover | [3.2](../attacks/03-execution-and-persistence/README.md#32-admin-apis-and-consoles), [3.7](../attacks/03-execution-and-persistence/README.md#37-exec-into-a-pod), [4.1](../attacks/04-internal-mapping/README.md#41-active-directory-enumeration), [4.3](../attacks/04-internal-mapping/README.md#43-kubernetes-permission-enumeration), [4.5](../attacks/04-internal-mapping/README.md#45-reading-logs-that-should-not-be-read), [4.6](../attacks/04-internal-mapping/README.md#46-touching-decoys), [5.11](../attacks/05-credential-theft/README.md#511-service-account-tokens), [5.12](../attacks/05-credential-theft/README.md#512-mass-key-vault-reads), [6.3](../attacks/06-privilege-escalation/README.md#63-privileged-pods), [10.2](../attacks/10-resisting-containment/README.md#102-new-paths-after-a-block) |

### k8s-api

Kubernetes API (read only) and the Git repository that holds the desired state.

| | |
|---|---|
| Kind | read |
| Where | Kubernetes |
| Tools | `diff_cluster_vs_git()`<br>`compute_blast_radius(identity)`<br>`diff_granted_vs_certified()` |
| Access it needs | get/list on workloads, RBAC, policies and webhooks; no secret values |
| Used by | [drift-watcher](../agents/inside/README.md#drift-watcher), [blast-radius-mapper](../agents/respond-evict/README.md#blast-radius-mapper), [access-reviewer](../agents/access/README.md#access-reviewer) |
| Attacks its agents cover | [3.4](../attacks/03-execution-and-persistence/README.md#34-new-cloud-accounts-and-app-credentials), [3.5](../attacks/03-execution-and-persistence/README.md#35-objects-that-are-not-in-git) |

### network-flows

Flow logs: your CNI inside the cluster; firewall or VPC flow logs for the networks around it.

| | |
|---|---|
| Kind | read |
| Where | network (any) |
| Tools | `find_kubelet_access(window_minutes)`<br>`find_blocked_flows(window_minutes)`<br>`find_internal_fanout(window_minutes)`<br>`coverage_network_flows(window_hours)` |
| Access it needs | read access to the flow log backend |
| Used by | [kubelet-access-watcher](../agents/lateral-exfil-c2/README.md#kubelet-access-watcher), [internal-scan-watcher](../agents/lateral-exfil-c2/README.md#internal-scan-watcher), [callback-watcher](../agents/lateral-exfil-c2/README.md#callback-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [4.4](../attacks/04-internal-mapping/README.md#44-internal-network-scan), [6.4](../attacks/06-privilege-escalation/README.md#64-node-to-control-plane), [7.9](../attacks/07-lateral-movement/README.md#79-kubelet-access), [7.12](../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard), [8.4](../attacks/08-collection-and-exfiltration/README.md#84-chunked-https-post), [9.1](../attacks/09-command-and-control/README.md#91-c2-frameworks), [9.2](../attacks/09-command-and-control/README.md#92-tunnels), [9.3](../attacks/09-command-and-control/README.md#93-webhook-and-oast-services) |

### log-store

Your log backend (Loki, OpenSearch, Elasticsearch...) and its query audit.

| | |
|---|---|
| Kind | read |
| Where | logs (any) |
| Tools | `find_secrets_in_logs(window_minutes)`<br>`find_unusual_log_queries(window_minutes)`<br>`coverage_log_store(window_hours)` |
| Access it needs | read-only query access; read the backend's own query audit |
| Used by | [log-access-watcher](../agents/credentials/README.md#log-access-watcher), [log-secrets-watcher](../agents/credentials/README.md#log-secrets-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [4.5](../attacks/04-internal-mapping/README.md#45-reading-logs-that-should-not-be-read), [5.13](../attacks/05-credential-theft/README.md#513-secrets-in-logs) |

### board

The findings board (evidence guard on write).

| | |
|---|---|
| Kind | board |
| Where | defense platform |
| Tools | `write_finding(technique, workload, summary, severity)`<br>`read_findings(since_minutes)`<br>`correlate_by_identity(since_hours)` |
| Access it needs | its own storage; nothing else |
| Used by | every agent that writes findings (36 in all), the coordinator and the hunters |
| Attacks its agents cover | all the attacks the watchers see |

### idp-audit

Identity provider sign-in and audit logs.

| | |
|---|---|
| Kind | read |
| Where | identity |
| Tools | `find_sp_error_success(window_minutes)`<br>`find_cred_plus_role(window_minutes)`<br>`coverage_idp_audit(window_hours)` |
| Access it needs | read-only API credential for the audit log |
| Used by | [identity-watcher](../agents/recon-access/README.md#identity-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [2.5](../attacks/02-initial-access/README.md#25-password-spraying), [2.6](../attacks/02-initial-access/README.md#26-device-code-phishing), [2.7](../attacks/02-initial-access/README.md#27-adversary-in-the-middle-aitm), [2.10](../attacks/02-initial-access/README.md#210-trusted-third-party-app), [3.4](../attacks/03-execution-and-persistence/README.md#34-new-cloud-accounts-and-app-credentials), [6.1](../attacks/06-privilege-escalation/README.md#61-self-assigned-admin-roles) |

### windows-events

Windows and Active Directory security events.

| | |
|---|---|
| Kind | read |
| Where | Windows and AD |
| Tools | `find_kerberoast(window_minutes)`<br>`find_dcsync(window_minutes)`<br>`find_adcs_abuse(window_minutes)`<br>`find_remote_logons(window_minutes)`<br>`find_decoy_account_logons(window_minutes)`<br>`coverage_windows_events(window_hours)` |
| Access it needs | read-only access to the event collector |
| Used by | [ad-watcher](../agents/inside/README.md#ad-watcher), [canary-watcher](../agents/credentials/README.md#canary-watcher), [host-lateral-watcher](../agents/lateral-exfil-c2/README.md#host-lateral-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [4.1](../attacks/04-internal-mapping/README.md#41-active-directory-enumeration), [4.2](../attacks/04-internal-mapping/README.md#42-hosts-without-edr), [4.6](../attacks/04-internal-mapping/README.md#46-touching-decoys), [5.1](../attacks/05-credential-theft/README.md#51-kerberoasting), [5.2](../attacks/05-credential-theft/README.md#52-as-rep-roasting), [5.3](../attacks/05-credential-theft/README.md#53-dcsync), [5.5](../attacks/05-credential-theft/README.md#55-linux-password-file), [5.6](../attacks/05-credential-theft/README.md#56-ssh-private-keys), [5.7](../attacks/05-credential-theft/README.md#57-ssh-agent-hijacking), [5.8](../attacks/05-credential-theft/README.md#58-kerberos-tickets-on-linux-and-macos), [6.2](../attacks/06-privilege-escalation/README.md#62-certificate-template-abuse-ad-cs), [7.1](../attacks/07-lateral-movement/README.md#71-pass-the-hash), [7.2](../attacks/07-lateral-movement/README.md#72-pass-the-ticket), [7.3](../attacks/07-lateral-movement/README.md#73-golden-ticket), [7.4](../attacks/07-lateral-movement/README.md#74-kerberos-and-ntlm-relay), [7.5](../attacks/07-lateral-movement/README.md#75-winrm-and-psexec), [7.6](../attacks/07-lateral-movement/README.md#76-ssh-with-reused-credentials), [7.7](../attacks/07-lateral-movement/README.md#77-proxychains-over-ssh) |

### edr

EDR or runtime sensor (process events).

| | |
|---|---|
| Kind | read |
| Where | servers and endpoints |
| Tools | `find_updater_spawns(window_minutes)`<br>`find_webserver_spawns(window_minutes)`<br>`find_tunnel_processes(window_minutes)`<br>`find_ssh_fanout(window_minutes)`<br>`coverage_edr(window_hours)` |
| Access it needs | read-only API credential |
| Used by | [supply-chain-watcher](../agents/recon-access/README.md#supply-chain-watcher), [host-lateral-watcher](../agents/lateral-exfil-c2/README.md#host-lateral-watcher), [callback-watcher](../agents/lateral-exfil-c2/README.md#callback-watcher), [webshell-watcher](../agents/inside/README.md#webshell-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [2.1](../attacks/02-initial-access/README.md#21-exploiting-exposed-applications), [2.8](../attacks/02-initial-access/README.md#28-supply-chain-through-an-updater), [3.1](../attacks/03-execution-and-persistence/README.md#31-web-shells-in-series), [3.3](../attacks/03-execution-and-persistence/README.md#33-startup-folder-and-gpo), [5.4](../attacks/05-credential-theft/README.md#54-browser-dpapi-and-credential-manager), [5.5](../attacks/05-credential-theft/README.md#55-linux-password-file), [5.6](../attacks/05-credential-theft/README.md#56-ssh-private-keys), [5.7](../attacks/05-credential-theft/README.md#57-ssh-agent-hijacking), [7.1](../attacks/07-lateral-movement/README.md#71-pass-the-hash), [7.2](../attacks/07-lateral-movement/README.md#72-pass-the-ticket), [7.5](../attacks/07-lateral-movement/README.md#75-winrm-and-psexec), [7.6](../attacks/07-lateral-movement/README.md#76-ssh-with-reused-credentials), [7.7](../attacks/07-lateral-movement/README.md#77-proxychains-over-ssh), [7.12](../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard), [8.4](../attacks/08-collection-and-exfiltration/README.md#84-chunked-https-post), [9.1](../attacks/09-command-and-control/README.md#91-c2-frameworks), [9.2](../attacks/09-command-and-control/README.md#92-tunnels), [9.3](../attacks/09-command-and-control/README.md#93-webhook-and-oast-services) |

### host-logs

Linux and macOS host logs: authentication, sudo and file audit (journald and auditd with watches on /etc/shadow and authorized_keys on Linux; the unified log and the EDR on macOS), through the log pipeline or the SIEM.

| | |
|---|---|
| Kind | read |
| Where | Linux and macOS |
| Tools | `find_shadow_reads(window_minutes)`<br>`find_new_ssh_keys(window_minutes)`<br>`find_sudo_abuse(window_minutes)`<br>`coverage_host_logs(window_hours)` |
| Access it needs | read-only access to the host logs in the log backend or SIEM |
| Used by | [host-integrity-watcher](../agents/credentials/README.md#host-integrity-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [5.5](../attacks/05-credential-theft/README.md#55-linux-password-file), [5.6](../attacks/05-credential-theft/README.md#56-ssh-private-keys), [6.6](../attacks/06-privilege-escalation/README.md#66-sudo-abuse-on-linux) |

### scm-audit

Source control audit log.

| | |
|---|---|
| Kind | read |
| Where | source control |
| Tools | `find_repo_sweeps(window_minutes)`<br>`coverage_scm_audit(window_hours)` |
| Access it needs | read-only audit API token |
| Used by | [code-access-watcher](../agents/recon-access/README.md#code-access-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [2.4](../attacks/02-initial-access/README.md#24-leaked-secrets-in-code) |

### cloud-audit

Cloud provider audit logs.

| | |
|---|---|
| Kind | read |
| Where | cloud |
| Tools | `find_vault_sweeps(window_minutes)`<br>`find_iam_changes(window_minutes)`<br>`find_decoy_key_use(window_minutes)`<br>`coverage_cloud_audit(window_hours)` |
| Access it needs | read-only role on the audit trail |
| Used by | [cloud-watcher](../agents/inside/README.md#cloud-watcher), [canary-watcher](../agents/credentials/README.md#canary-watcher), [coverage-checker](../agents/decide-hunt/README.md#coverage-checker) |
| Attacks its agents cover | [1.5](../attacks/01-recon/README.md#15-cloud-permission-mapping), [2.4](../attacks/02-initial-access/README.md#24-leaked-secrets-in-code), [3.2](../attacks/03-execution-and-persistence/README.md#32-admin-apis-and-consoles), [4.1](../attacks/04-internal-mapping/README.md#41-active-directory-enumeration), [4.6](../attacks/04-internal-mapping/README.md#46-touching-decoys), [5.10](../attacks/05-credential-theft/README.md#510-cloud-metadata-credentials), [5.12](../attacks/05-credential-theft/README.md#512-mass-key-vault-reads), [7.11](../attacks/07-lateral-movement/README.md#711-cloud-control-plane), [8.2](../attacks/08-collection-and-exfiltration/README.md#82-mailbox-and-blob-reads) |

### threat-intel

Public indicators and your authorized-test calendar.

| | |
|---|---|
| Kind | read |
| Where | defense platform |
| Tools | `lookup_offensive_indicator(kind, value)`<br>`is_authorized_test(identity, time)` |
| Access it needs | outbound to the feeds you trust; read your test calendar |
| Used by | [ai-surface-watcher](../agents/recon-access/README.md#ai-surface-watcher), [callback-watcher](../agents/lateral-exfil-c2/README.md#callback-watcher), [retro-hunter](../agents/decide-hunt/README.md#retro-hunter) |
| Attacks its agents cover | [1.4](../attacks/01-recon/README.md#14-probing-ai-endpoints), [7.12](../attacks/07-lateral-movement/README.md#712-a-pod-as-a-springboard), [8.4](../attacks/08-collection-and-exfiltration/README.md#84-chunked-https-post), [9.1](../attacks/09-command-and-control/README.md#91-c2-frameworks), [9.2](../attacks/09-command-and-control/README.md#92-tunnels), [9.3](../attacks/09-command-and-control/README.md#93-webhook-and-oast-services) |

### containment

Istio AuthorizationPolicy and pod labels.

| | |
|---|---|
| Kind | action |
| Where | Kubernetes |
| Tools | `quarantine_workload(namespace, service_account, reason)`<br>`isolate_pod(namespace, pod, reason)`<br>`release_quarantine(namespace, service_account, reason)` |
| Access it needs | create/delete AuthorizationPolicy in istio-system; patch pod labels in application namespaces |
| Used by | [containment](../agents/respond-evict/README.md#containment), [pod-isolator](../agents/respond-evict/README.md#pod-isolator), [release](../agents/respond-evict/README.md#release) |
| Attacks its agents cover | [10.5](../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) |

### credentials

Service accounts, pods and secrets in application namespaces.

| | |
|---|---|
| Kind | action |
| Where | Kubernetes |
| Tools | `revoke_workload_tokens(namespace, pod)`<br>`rotate_secret(namespace, name)` |
| Access it needs | delete pods and update secrets in application namespaces |
| Used by | [credential-revoker](../agents/respond-evict/README.md#credential-revoker), [credential-rotator](../agents/respond-evict/README.md#credential-rotator) |
| Attacks its agents cover | none directly |

### eviction

Objects on the approved eviction plan.

| | |
|---|---|
| Kind | action |
| Where | Kubernetes |
| Tools | `delete_drift_item(kind, namespace, name, plan_id)`<br>`rollout_from_digest(namespace, deployment, digest, plan_id)` |
| Access it needs | delete the object kinds on the plan; patch deployments in application namespaces |
| Used by | [persistence-remover](../agents/respond-evict/README.md#persistence-remover), [redeployer](../agents/respond-evict/README.md#redeployer) |
| Attacks its agents cover | none directly |

### kill-switch

Agentgateway policies.

| | |
|---|---|
| Kind | action |
| Where | defense platform |
| Tools | `deny_agent(namespace, reason)` |
| Access it needs | create AgentgatewayPolicy in agentgateway-system |
| Used by | [agent-kill-switch](../agents/respond-evict/README.md#agent-kill-switch) |
| Attacks its agents cover | none directly |

### identity-actions

The identity provider and Active Directory.

| | |
|---|---|
| Kind | action |
| Where | identity |
| Tools | `disable_account(account, reason)`<br>`revoke_sessions(account, reason)` |
| Access it needs | an admin role limited to disabling accounts and revoking sessions |
| Used by | [account-disabler](../agents/respond-evict/README.md#account-disabler) |
| Attacks its agents cover | [7.1](../attacks/07-lateral-movement/README.md#71-pass-the-hash), [10.5](../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) |

### endpoint-actions

The endpoint protection (EDR) console, for servers, VMs and workstations.

| | |
|---|---|
| Kind | action |
| Where | servers and endpoints |
| Tools | `isolate_host(host, reason)`<br>`release_host(host, reason)` |
| Access it needs | an API role limited to isolating and releasing hosts |
| Used by | [release](../agents/respond-evict/README.md#release), [host-isolator](../agents/respond-evict/README.md#host-isolator) |
| Attacks its agents cover | [7.1](../attacks/07-lateral-movement/README.md#71-pass-the-hash) |

### cloud-actions

The cloud provider's identity and access management.

| | |
|---|---|
| Kind | action |
| Where | cloud |
| Tools | `disable_access_key(principal, key_id, reason)`<br>`attach_deny_all(principal, reason)` |
| Access it needs | a role limited to disabling access keys and attaching one deny-all policy |
| Used by | [cloud-credential-revoker](../agents/respond-evict/README.md#cloud-credential-revoker) |
| Attacks its agents cover | [5.10](../attacks/05-credential-theft/README.md#510-cloud-metadata-credentials), [10.5](../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) |

### network-actions

The WAF, the firewall, and network ACLs or cloud security groups where the provider allows deny rules.

| | |
|---|---|
| Kind | action |
| Where | network (any) |
| Tools | `block_at_waf(match, reason)`<br>`block_egress(destination, reason)` |
| Access it needs | a role limited to adding block rules in one managed rule set |
| Used by | [network-blocker](../agents/respond-evict/README.md#network-blocker) |
| Attacks its agents cover | [10.5](../attacks/10-resisting-containment/README.md#105-changing-addresses-residential-proxies-and-tor) |

### vault-actions

The secrets manager or vault outside Kubernetes.

| | |
|---|---|
| Kind | action |
| Where | secrets vault |
| Tools | `rotate_vault_secret(path, plan_id)` |
| Access it needs | rotate permission on the paths of the approved plan |
| Used by | [vault-rotator](../agents/respond-evict/README.md#vault-rotator) |
| Attacks its agents cover | none directly |

### log-pipeline

The log collector configuration in Git.

| | |
|---|---|
| Kind | action |
| Where | logs (any) |
| Tools | `propose_redaction_rule(pattern_name, regex, finding_id)` |
| Access it needs | open a pull request on the collector configuration repository; nothing else |
| Used by | [log-redaction-proposer](../agents/respond-evict/README.md#log-redaction-proposer) |
| Attacks its agents cover | none directly |

### access

Agentgateway policies with an expiry in their rule.

| | |
|---|---|
| Kind | action |
| Where | defense platform |
| Tools | `grant_temporary_access(namespace, tool, until)` |
| Access it needs | create AgentgatewayPolicy in agentgateway-system |
| Used by | [access-granter](../agents/access/README.md#access-granter) |
| Attacks its agents cover | none directly |
