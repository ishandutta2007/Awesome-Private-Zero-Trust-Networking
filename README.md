# Awesome-Private-Zero-Trust-Networking

# Top Private Zero Trust Networking Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Private Network Access, Mesh VPNs & Self-Hosted Overlays*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Private Zero Trust Networking**. These tools connect users to private resources—servers, databases, internal apps—without exposing them to the public internet or relying on traditional VPN appliances. Access is identity-based, least-privilege, and continuously verified rather than granted by network location.

**Examples** include Cloudflare Private Network Connect, Tailscale, Twingate, Zscaler Private Access, AWS PrivateLink, Teleport, NetBird, ZeroTier, Pomerium, Perimeter 81, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation**, though the tools approach "private zero trust networking" from different angles. **NetBird** is the most complete open-source ZTNA platform—WireGuard-based peer-to-peer networking with SSO, MFA, and device posture, self-hostable with a commercial license for HA and SCIM . **Teleport Community Edition** provides identity-based access to SSH, Kubernetes, and databases with session recording, though its license restricts use to organizations under 100 employees and $10M revenue . **ZeroTier** offers a free tier for up to 10 devices with Layer 2/3 networking . The gap versus SaaS is managed scale and enterprise features: Tailscale's free tier covers 6 users , Twingate's free Starter covers 5 users , and Cloudflare Access is free under 50 users —but self-hosted open-source alternatives require you to operate the control plane.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Private Network Connect (CNI)](https://developers.cloudflare.com/)**  
  Private interconnect offering for Enterprise customers, connecting your network to Cloudflare's edge via 10G/100G fiber ports at select data centers. **No formal SLA** and offered at no charge to Enterprise—this is a physical peering/interconnect product, not a per-user ZTNA client . For user-level private access, Cloudflare Access (free under 50 users) is the relevant product .

- **[Tailscale](https://tailscale.com/)**  
  WireGuard-based mesh VPN with identity-provider authentication and default-deny ACLs. **Pricing v4 (April 2026)**: Personal plan is **free for up to 6 users** with more included by default; business plans moved to **seat-based pricing** (Standard $8/user/month, Premium $18/user/month) with SCIM, device posture, and webhooks now in self-serve tiers . Personal plan is non-commercial use only .

- **[Twingate](https://www.twingate.com/)**  
  Zero trust access with Connectors deployed inside your networks and Clients on user devices—no inbound ports. **Free Starter**: up to 5 users. **Teams**: from $5/user/month (annual), capped at 100 users. **Business**: from $10/user/month (annual), capped at 500 users . Peer-to-peer connections with global relay fallback; device posture and JIT access policies on higher tiers .

- **[Zscaler Private Access (ZPA)](https://www.zscaler.com/)**  
  Enterprise ZTNA sold as standalone ZPA Platform or bundled in Zscaler Platform/Essentials. **No public pricing**—quote-only. Third-party reseller estimates are explicitly not official . Supports up to 500 concurrent users per subscription with sub-50ms latency claims . **CVE-2026-25687** (memory corruption in certificate-timeout handler) was fixed in Client Connector 5.0 for Windows .

- **[AWS PrivateLink](https://aws.amazon.com/privatelink/)**  
  Private connectivity between VPCs and AWS services without internet gateways or NAT. **New in September 2026**: Tunnel endpoints allow sharing a whole CIDR range across accounts/orgs via GENEVE encapsulation—useful for overlapping CIDRs. **Trade-off**: adds a consumer-run relay with ~4.5–4.9 Gb/s per-relay ceiling and per-GB data processing charges; does **not** replace VPC peering for bidirectional raw reach .

- **[Teleport (Enterprise/Cloud)](https://goteleport.com/)**  
  Commercial tiers add SAML/OIDC, JIT Access Requests, Access Lists, and Session Locks beyond Community Edition. Self-hosted Enterprise or Teleport Cloud available.

- **[Perimeter 81 (Check Point)](https://www.perimeter81.com/)**  
  SASE platform with ZTNA, agentless options for BYOD/contractors, and MDM silent installation.

## Open-Source GitHub Projects

- **[NetBird](https://github.com/netbirdio/netbird)**  
  Open-source ZTNA built on WireGuard (BSD-3-Clause for client, AGPLv3 for server components) . **Community Edition (self-hosted, free)**: unlimited users and machines, peer-to-peer WireGuard connections, SSO/MFA with your own IdP, device posture checks, audit event logging . **Commercial Starter (€2,000/year, up to 50 users/500 devices)**: adds high availability, SCIM provisioning, device approvals, email support . **Enterprise**: MDM/EDR integrations (CrowdStrike, Intune, SentinelOne, Jamf), traffic-flow logging, event streaming to Datadog/S3/Wazuh . **Limitation**: self-hosted is a single account—commercial license does not add multi-tenancy . **Best for**: teams wanting a self-hosted WireGuard mesh with SSO and a clear upgrade path to HA and enterprise integrations.

- **[Teleport Community Edition](https://github.com/gravitational/teleport)**  
  Open-source access plane (source AGPL-3.0; prebuilt packages under Teleport Community Edition License) for identity-based, short-lived-certificate access to SSH, Kubernetes, databases, and web apps with RBAC, SSO, MFA, and **full session recording** . **Critical license restriction**: Community Edition is allowed **only for organizations with fewer than 100 employees and less than USD 10 million in annual revenue** . **Best for**: small teams wanting certificate-based infrastructure access with audit trails; organizations above the threshold must move to Enterprise.

- **[ZeroTier](https://github.com/zerotier/ZeroTierOne)**  
  Virtual Layer 2/3 networking with a **free Personal tier** (10 users, 10 devices, 1 network, no API) . **Essential ($18/month base)**: unlimited users, 10 devices included, 10 networks, API access. **Scale ($179/month base)**: 100 devices included, unlimited networks, custom flow rules, 90-day audit logs . Centralized control plane, distributed data plane; AES-256 encryption. **Limitation**: FIPS-validated cryptography requires Enterprise; post-quantum requires Quantum tier . **Best for**: teams wanting Layer 2 networking with a free tier for small deployments.

### Additional Strong Open-Source Options

- **Headscale** — Self-hosted implementation of the Tailscale control server; enables WireGuard mesh with ACLs without Tailscale's hosted coordination plane. Works with the official Tailscale client (v1.94.1) .
- **Pomerium** — Identity-aware reverse proxy providing clientless access to internal web apps; per-request authorization against OIDC/SAML. Complements mesh VPNs for HTTP-based private apps.

**Frameworks for building custom systems**: For **a self-hosted WireGuard mesh with SSO and device posture**, **NetBird Community** is the most complete open-source ZTNA platform—unlimited users, your own IdP, and a clear commercial upgrade path for HA and SCIM . For **certificate-based infrastructure access with session recording**, **Teleport Community** covers SSH, Kubernetes, and databases, but verify your organization fits the <100 employees / <$10M revenue license limit . For **Layer 2 networking with a free tier**, **ZeroTier Personal** covers 10 devices . For **Tailscale-compatible self-hosting**, **Headscale** provides the control plane while the official client handles the data plane . None of these match Cloudflare's global edge interconnect or Zscaler's enterprise ZTNA depth out of the box.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Private zero trust networking" spans distinct products**: Cloudflare CNI is a **physical interconnect** for Enterprise customers, not a per-user ZTNA client . AWS PrivateLink is **VPC-to-service private connectivity**, not user access . Tailscale, Twingate, Zscaler ZPA, NetBird, and Teleport are **user-to-resource access platforms**. These solve different problems.
- **Teleport Community has a hard license limit**: Use is restricted to organizations with **fewer than 100 employees and less than USD 10 million in annual revenue** . Organizations above this threshold must purchase Enterprise—verify before adopting.
- **Tailscale Personal is non-commercial only**: Creating a tailnet with a public domain (Gmail, GitHub) enrolls you in the free Personal plan, which is "only suitable for non-commercial use" .
- **Zscaler ZPA has no public pricing**: Third-party reseller estimates are explicitly not official and cannot be safely compared with published prices from Cloudflare, Tailscale, or Twingate . Expect a quote process.
- **NetBird self-hosted is single-account**: The commercial license does not add multi-tenancy—groups and policies provide segmentation within one account, not isolated tenants .

---

**Made for security engineers, platform teams, and developers evaluating private zero trust networking infrastructure.**  
Let's make private access choices more open, license-aware, and honestly scoped.
