# Homelab

My own server environment on Proxmox VE, running since 2026. Linux containers and a virtual machine keep the services apart, from file storage and photo management to automation with n8n and a self-hosted AI assistant.

![Homepage dashboard with tiles for Uptime Kuma, AdGuard Home, Proxmox, Portainer, Nginx Proxy Manager, Nextcloud, Immich and n8n](docs/homepage-dashboard.webp)

*Homepage dashboard as the central entry point. Addresses and server values are not shown.*

## Architecture (simplified)

```mermaid
flowchart TB
    remote(["Remote device"])

    subgraph home["Home network · FRITZ!Box"]
        subgraph pve["Proxmox VE host"]
            subgraph docker["Linux container · Docker"]
                adguard["AdGuard Home<br/>DNS and filtering"]
                homepage["Homepage<br/>dashboard"]
                kuma["Uptime Kuma<br/>availability"]
                npm["Nginx Proxy Manager<br/>reverse proxy"]
                portainer["Portainer<br/>container management"]
                n8n["n8n · rootless Docker<br/>health checks"]
            end
            nextcloud["Linux container<br/>Nextcloud · files"]
            jarvis["Linux container<br/>OpenClaw/Jarvis · AI assistant"]
            immich["Virtual machine<br/>Immich · photos"]
            zfs[("ZFS storage<br/>2 × 4 TB")]
        end
    end

    remote -- "Tailscale, encrypted" --> home
    adguard -- "local names" --> npm
    homepage ~~~ portainer
    kuma ~~~ n8n
    npm ~~~ nextcloud
    portainer ~~~ jarvis
    n8n ~~~ immich
    n8n ~~~ zfs
```

Hardware: HP ProDesk 600 G1 with Intel Core i7-4790, 16 GB RAM, 256 GB system SSD and ZFS storage on two 4 TB NAS drives.

## How the pieces work together

| Component | Role |
| --- | --- |
| **Proxmox VE** | Runs everything on one machine. Three Linux containers and one virtual machine keep the services apart. |
| **Docker container** | One Linux container runs Docker with Portainer, Homepage, Uptime Kuma, AdGuard Home and Nginx Proxy Manager. |
| **AdGuard Home** | DNS and DNS filtering. It also provides local names such as `uptime.home.example`. |
| **Nginx Proxy Manager** | Reverse proxy that forwards each local name to the matching service. |
| **Tailscale** | Encrypted remote access to the homelab from outside the home network. |
| **Monitoring** | Homepage is the entry point to all services. Uptime Kuma watches 7 monitors. An n8n workflow checks 9 services via HTTP every 15 minutes ([n8n-workflows](https://github.com/7Faithful/n8n-workflows)). |

## Example: services by name instead of IP address and port

I set up AdGuard Home and Nginx Proxy Manager so that services are reached by name: AdGuard Home resolves a local name such as `uptime.home.example`, and Nginx Proxy Manager forwards the request to Uptime Kuma. Portainer and the AdGuard Home interface are reached the same way.

My n8n health check builds on this. The container it runs in resolves DNS via Tailscale, not AdGuard Home, so it can't look up the local names. Instead of changing the DNS setup, the workflow sends its checks straight to Nginx Proxy Manager and puts the service name in the `Host` header.

## Running n8n separately

n8n runs in the Docker container, but in its own rootless Docker environment under a dedicated user without admin rights.

- Only reachable on the local network, pinned version, limited memory
- Old executions are deleted automatically after seven days
- Backup and restore tested

## Next steps

- Send alerts from the health check via my AI assistant Jarvis (Telegram)
- HTTPS for n8n via Nginx Proxy Manager
- A second location for n8n backups

I used AI as support for setup, configuration and troubleshooting. The n8n workflows were created with an AI coding agent; requirements, review and approvals came from me.
