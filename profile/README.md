# GetPublicIP

**A dedicated public IPv4 and IPv6 address for a server at home or in the office, even behind CGNAT.**

[getpublicip.com](https://getpublicip.com)

## What it does

Many ISPs no longer give a connection its own public address. Starlink, T-Mobile Home Internet and many mobile and rural providers put customers behind carrier-grade NAT (CGNAT), where port forwarding cannot work. Others hand out an address that changes.

GetPublicIP gives your server its own public address. Your device opens an encrypted WireGuard tunnel out to us, and traffic for the address arrives through it. Because the tunnel is outbound, it needs no port forwarding and no change to your router, and it works on any connection that can reach our servers.

- A dedicated public IPv4 and IPv6 address that stays yours while you subscribe
- Every port, over TCP, UDP and ICMP
- Traffic is routed, never proxied: we do not terminate TLS or modify packets, so your server holds its own certificates and keys
- Reverse DNS you set yourself, and mail servers are supported
- Port mappings, port ranges and source-IP rules, set in the dashboard
- The apps offer a full tunnel, or a split tunnel that carries only the traffic for your public address
- 32 locations on 6 continents
- $8.99 USD a month for each IP. No contract, and you can cancel at any time
- 99.9% availability, under a published [service level agreement](https://getpublicip.com/legal/service-level-agreement)

## Ways to connect

| Platform | How | Docs |
|---|---|---|
| Docker | The `ghcr.io/getpublicip/getpublicip` image forwards ports to your other containers by service name | [Docker](https://getpublicip.com/docs/docker) |
| Unraid | A plugin with a settings page for your apps and ports | [Unraid](https://getpublicip.com/docs/unraid) |
| Linux | A command-line client with a terminal interface (beta), or a plain WireGuard config | [Linux](https://getpublicip.com/docs/linux) |
| Windows | GetPublicIP for Windows (beta) | [Windows](https://getpublicip.com/docs/windows) |
| macOS | GetPublicIP for Mac (beta) | [macOS](https://getpublicip.com/docs/macos) |
| Anything else | A standard WireGuard config from the dashboard | [Getting started](https://getpublicip.com/docs/getting-started) |

With Docker, a mapping is one line:

```yaml
GETPUBLICIP_MAPPINGS: "443/tcp->web:443; 25565/tcp->minecraft:25565"
```

## When something else fits better

- A website only, over HTTP or HTTPS: Cloudflare Tunnel is free and does that well.
- Reaching your own devices from your own devices: Tailscale or another mesh VPN.
- Your ISP gives you a public address and port forwarding works: you may not need us.

We compare the three in [GetPublicIP vs Cloudflare Tunnel vs Tailscale](https://getpublicip.com/guides/self-hosting/getpublicip-vs-cloudflare-tunnel-vs-tailscale).

## Guides

- [How to check if you are behind CGNAT](https://getpublicip.com/guides/self-hosting/how-to-check-if-you-are-behind-cgnat)
- [Port forwarding not working](https://getpublicip.com/guides/self-hosting/port-forwarding-not-working)
- [A public IP behind CGNAT](https://getpublicip.com/cgnat-public-ip)
- [A static IP and port forwarding on Starlink](https://getpublicip.com/starlink-public-ip)
- [All guides](https://getpublicip.com/guides)

## Get started

- [Create an account](https://getpublicip.com/sign-up)
- [Getting started](https://getpublicip.com/docs/getting-started)
- [Contact us](https://getpublicip.com/contact-us), or open a ticket from the dashboard

---

GetPublicIP Limited, New Zealand. [Terms of Service](https://getpublicip.com/legal/terms-of-service) · [Privacy Policy](https://getpublicip.com/legal/privacy-policy)
