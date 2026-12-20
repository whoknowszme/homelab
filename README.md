# Homelab

A Docker Compose homelab stack for hosting Forgejo, a Forgejo Actions runner, Pi-hole, and Caddy as the HTTPS reverse proxy.

## Table of contents

- [Requirements](#requirements)
- [Services](#services)
- [Installation](#installation)
- [Create and register a Forgejo runner](#create-and-register-a-forgejo-runner)
- [Configure client host names](#configure-client-host-names)
- [Security notes](#security-notes)
  - [Local SSL setup](#local-ssl-setup)
  - [Forgejo server address](#forgejo-server-address)
  - [Using a public domain](#using-a-public-domain)

## Requirements

- Linux (Debian-based preferred)
- Docker & Docker-compose

## Services 

| Service              | Image / version                                               | Network / published ports                     |
| -------------------- | ------------------------------------------------------------- | --------------------------------------------- |
| Caddy                | `caddy:2`                                                     | Network: `proxy` <br> Host ports: `80`, `443` |
| Forgejo              | `codeberg.org/forgejo/forgejo:17`                             | Network: `proxy` <br> Host port `222` (SSH)   |
| Forgejo runner       | `data.forgejo.org/forgejo/runner:13`, with a local Dockerfile | Network: `ci`                                 |
| Runner Docker daemon | `docker:dind`                                                 | Network: `ci`                                 |
| Pi-hole              | `pihole/pihole:latest`                                        | Network: `proxy` <br> Host port: `53`         |

## Installation

1. **Create the shared proxy network:**

   ```bash
   sudo docker network create proxy
   ```

2. **Configure Pi-hole:**
   Copy the example environment file and set the timezone and a strong password:

   ```bash
   cp pihole/env.example pihole/.env
   ```

3. **Start the web services:**

   ```bash
   sudo docker compose -f caddy/compose.yml up -d
   sudo docker compose -f forgejo/compose.yml up -d
   sudo docker compose -f pihole/compose.yml up -d
   ```

   Forgejo may take a little while to initialize after its container starts. If its URL is not available yet, wait for initialization and check its logs:

   ```bash
   sudo docker compose -f forgejo/compose.yml logs -f forgejo
   ```

   Add `forgejo.home.arpa` and `pihole.home.arpa` to your hosts file on client machine. [See below](#configure-client-host-names).

   **Forgejo:** https://forgejo.home.arpa

   **Pihole:** https://pihole.home.arpa

4. **Trust the local Caddy CA for the runner:**
   From the project root, copy the root certificate into the runner directory and set its ownership:

   ```bash
   user="$(id -un)"
   sudo docker cp caddy:/data/caddy/pki/authorities/local/root.crt "$(pwd)/forgejo-runner/caddy-root.crt"
   sudo chown ${user}:${user} "$(pwd)/forgejo-runner/caddy-root.crt"
   ```

   Run these commands after Caddy has started and created its local CA.

5. **Create and configure the runner config:**
   Copy the example file to the active configuration file:

   ```bash
   cp forgejo-runner/data/config.yml.example forgejo-runner/data/config.yml
   ```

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

   [Create and register a Forgejo runner](#create-and-register-a-forgejo-runner).

   ![Forgejo runner running](docs/images/runner-running.png)

   The runner config provides two job labels. These select the container image
   used to execute a workflow job; they are separate from the Forgejo runner
   service and its Docker-in-Docker daemon:

   | Workflow label (`runs-on`) | Job image             | What it provides                                                                                                                               |
   | -------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
   | `node`                     | `node:26-trixie`      | Node.js 26 and npm on Debian Trixie, with a full base image for workflows that need common system tools or dependencies.                       |
   | `node-slim`                | `node:26-trixie-slim` | Node.js 26 and npm on a smaller Debian Trixie image, reducing image size and downloads; install any extra system packages your workflow needs. |

   For example, `runs-on: node` in the workflow check above selects
   `node:26-trixie`. These labels and image tags are defined in
   `forgejo-runner/data/config.yml.example`.

   For an external runner host, deploy the `forgejo-runner` directory on that machine, copy the CA certificate there if using local HTTPS, and apply the same IP/hostname and runner-token configuration. Only the runner's Compose project needs to run on the external machine.

## Create and register a Forgejo runner

1. **Choose the runner scope.**
   Create the runner at the narrowest scope that needs it:

   - Repository: **Repository Settings → Actions → Runners**
   - Organization: **Organization Settings → Actions → Runners**
   - User: **User Settings → Actions → Runners**

   The screenshot below shows the user-level Runners page. Click **Create new runner**, enter a descriptive name (for example, `global-runner`), optionally add a description, and click **Create**.

   ![Create a runner in Forgejo](docs/images/runner-creation.png)

2. **Copy the registration details.**
   Forgejo displays the runner UUID and registration token after creation. Copy them before leaving that page; the token may not be shown again. Treat the token as a secret: do not paste it into issues, screenshots, or a committed file. If it is lost, create or rotate a token in Forgejo.

   ![Copy the runner UUID and token](docs/images/copy-runner-token.png)

3. **Put the UUID and token into the local config.**
   After copying the example file as described above, edit `forgejo-runner/data/config.yml` and fill in the connection values:

   ```yaml
   server:
     connections:
       forgejo:
         url: https://forgejo.home.arpa/
         uuid: "PASTE_RUNNER_UUID"
         token: "PASTE_RUNNER_TOKEN"
   ```

   Keep the connection name `forgejo`, or update any references to it
   consistently. The local `config.yml` is ignored by Git; do not remove
   that protection or commit the file containing your token.

   ![Runner connection settings in the config file](docs/images/paste-runner-token.png)

## Configure client host names

Replace `192.168.1.2` below with the IP address of the machine running Docker.
Add this line to the hosts file on each computer that should access Forgejo and Pi-hole:

- **Linux:** Edit `/etc/hosts`, for example with `sudo nano /etc/hosts`, and add:

  ```text
  192.168.1.2 forgejo.home.arpa pihole.home.arpa
  ```

- **macOS:** Edit `/etc/hosts` with `sudo nano /etc/hosts` and add the same line:

  ```text
  192.168.1.2 forgejo.home.arpa pihole.home.arpa
  ```

- **Windows:** Open Notepad as Administrator, open `C:\Windows\System32\drivers\etc\hosts` (select **All files** if it is not shown), and add the same line:

  ```text
  192.168.1.2 forgejo.home.arpa pihole.home.arpa
  ```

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
