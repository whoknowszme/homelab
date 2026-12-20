# Homelab 

A Docker Compose homelab stack for hosting Forgejo, a Forgejo Actions runner,
Pi-hole, and Caddy as the HTTPS reverse proxy.

## Requirements
- Linux (Debian-based preferred) 
- Docker & Docker-compose
 
## Services and Storage

| Service | Image / version | Network / published ports |
| --- | --- | --- |
| Caddy | `caddy:2` | Network: `proxy` <br> Host ports: `80`, `443`|
| Forgejo | `codeberg.org/forgejo/forgejo:17` | Network: `proxy` <br> Host port `222` (SSH)|
| Forgejo runner | `data.forgejo.org/forgejo/runner:13`, with a local Dockerfile | Network: `ci`|
| Runner Docker daemon | `docker:dind` | Network: `ci`|
| Pi-hole | `pihole/pihole:latest` | Network: `proxy` <br> Host port: `53`|

## Installation

Run commands from the project root unless stated otherwise.

1. **Create the shared proxy network:**

   ```bash
   sudo docker network create proxy
   ```

2. **Configure Pi-hole:** Copy the example environment file and set the
   timezone and a strong password:

   ```bash
   cp pihole/env.example pihole/.env
   ```

3. **Start the web services:**

   ```bash
   sudo docker compose -f caddy/compose.yml up -d
   sudo docker compose -f forgejo/compose.yml up -d
   sudo docker compose -f pihole/compose.yml up -d
   ```

   Caddy serves `https://forgejo.home.arpa` and `https://pihole.home.arpa`.
   Configure client DNS or host name resolution so both names resolve to the
   server's IP address. On first startup, Caddy creates its local CA and
   certificates.

4. **Trust the local Caddy CA for the runner:** Set `user` to the Linux account
   that owns this checkout, then copy and set ownership of the root certificate:

   ```bash
   user="$(id -un)"
   sudo docker cp caddy:/data/caddy/pki/authorities/local/root.crt /home/${user}/homelab/forgejo-runner/caddy-root.crt
   sudo chown ${user}:${user} /home/${user}/homelab/forgejo-runner/caddy-root.crt
   ```

   The copy destination assumes the project is at
   `/home/<user>/homelab`. If it is elsewhere, change the destination path to
   this checkout's `forgejo-runner/caddy-root.crt`.

5. **Create and configure the runner config:** Copy the example file to the
   active configuration file:

   ```bash
   cp forgejo-runner/data/config.yml.example forgejo-runner/data/config.yml
   ```

   In Forgejo, create a runner and put its UUID and registration token in the
   `server.connections.forgejo` section of
   `forgejo-runner/data/config.yml`. Set its URL to the Forgejo URL. The example
   points to `https://forgejo.home.arpa/`. 

6. **Set the Forgejo server IP for the runner:** Replace the example address
   `192.168.1.2` with the IP address of the machine running Forgejo. Update
   both `extra_hosts` entries in `forgejo-runner/compose.yml` and the
   `container.options` entry in `forgejo-runner/data/config.yml`, for example:

   ```yaml
   options: "--add-host=forgejo.home.arpa:192.168.1.2"
   ```

7. **Start the runner:**

   ```bash
   sudo docker compose -f forgejo-runner/compose.yml up -d --build
   ```

For an external runner host, deploy the `forgejo-runner` directory on that
machine, copy the CA certificate there if using local HTTPS, and apply the same
IP/hostname and runner-token configuration. Only the runner's Compose project
needs to run on the external machine.

## Security notes

### Local SSL setup

Caddy's local CA is not trusted automatically by browsers, Git, or job
containers. Install its root certificate on clients that access the local
sites. 

### Forgejo server address

The runner configuration uses a hard-coded address for `forgejo.home.arpa`.
Change `192.168.1.2` to the actual IP of the device running Forgejo in:

- Both `extra_hosts` entries in `forgejo-runner/compose.yml`.
- `container.options` in `forgejo-runner/data/config.yml`.

If the runner is on another machine, use an IP address reachable from that
machine. Ensure DNS/host resolution and firewall rules also allow HTTPS access
to the Forgejo server.

### Using a public domain

If Forgejo uses a public domain with a publicly trusted certificate, update the
Forgejo URL and hostname settings to that domain, and remove or comment out the
`forgejo.home.arpa` `extra_hosts` entries in `forgejo-runner/compose.yml` and
the corresponding `container.options` override in
`forgejo-runner/data/config.yml`.

In the `runner.envs` section of `forgejo-runner/data/config.yml`, enable the CA
variables and disable the insecure TLS overrides as follows:

```yaml
  envs:
    SSL_CERT_FILE: /certs/ca.crt
    GIT_SSL_CAINFO: /certs/ca.crt
    NODE_EXTRA_CA_CERTS: /certs/ca.crt
    # GIT_SSL_NO_VERIFY: true
    # NODE_TLS_REJECT_UNAUTHORIZED: 0
```

The CA file at `/certs/ca.crt` must be the CA certificate needed to validate
the configured Forgejo endpoint. Do not leave certificate verification
disabled for public-domain deployments.
