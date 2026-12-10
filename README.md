# Ansible Role - HAProxy + Keepalived

[![CI](https://github.com/devopsgroupeu/ansible-role-haproxy-keepalived/actions/workflows/ci.yml/badge.svg)](https://github.com/devopsgroupeu/ansible-role-haproxy-keepalived/actions/workflows/ci.yml)
[![Ansible Galaxy](https://img.shields.io/badge/Ansible%20Galaxy-devopsgroupeu.haproxy--keepalived-blue?logo=ansible)](https://galaxy.ansible.com/ui/standalone/roles/devopsgroupeu/haproxy-keepalived/)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
![GitHub Forks](https://img.shields.io/github/forks/devopsgroupeu/ansible-role-haproxy-keepalived)
![GitHub Stars](https://img.shields.io/github/stars/devopsgroupeu/ansible-role-haproxy-keepalived)
![GitHub Issues](https://img.shields.io/github/issues/devopsgroupeu/ansible-role-haproxy-keepalived)

[![LinkedIn](https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/devopsgroup8/)
![HAproxy](https://img.shields.io/badge/HAproxy-24A1C1?logo=haproxy&logoColor=fff&style=for-the-badge)
![Keepalived](https://img.shields.io/badge/Keepalived-AC6199?logo=keepalived&logoColor=fff&style=for-the-badge)

Ansible role that installs and configures **HAProxy** and **Keepalived** for high availability load balancing. Works with any backend - web apps, APIs, databases, Kubernetes, and more.

- **HAProxy** - high-performance TCP/HTTP load balancer with health checks, SSL termination, and a built-in stats page.
- **Keepalived** - VRRP-based floating VIP that automatically shifts to a backup node when the master fails.

**Official docs:** [HAProxy](https://www.haproxy.com/documentation/haproxy-configuration-manual/latest/) · [Keepalived](https://keepalived.readthedocs.io/en/latest/)

---

## Table of Contents

- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Architecture](#architecture)
- [Inventory Structure](#inventory-structure)
- [Variables](#variables)
  - [Core](#core)
  - [Frontends](#frontends)
  - [Backends](#backends)
  - [Keepalived](#keepalived)
  - [Cloud Floating IP](#cloud-floating-ip)
- [Backend Server Specification](#backend-server-specification)
- [Directory Structure](#directory-structure)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Requirements

- Ansible (ansible-core) >= 2.19, < 2.23 (2.22 needs Python >= 3.13 on the control node)
- `ansible.posix` collection >= 1.5.0 (`ansible-galaxy collection install -r requirements.yml`)
- `become: true` (root access required)
- Two proxy nodes for HA (one master, one backup)
- Supported OS: Ubuntu 24.04 (Noble), Debian 12 (Bookworm) and 13 (Trixie); RHEL / Rocky Linux / Oracle Linux 9 (EL9, verified on real hosts)
- EL9 with SELinux enabled: the role sets the persistent `haproxy_connect_any`
  boolean (`haproxy_selinux_connect_any: true`), because the policy lets HAProxy
  bind only a few HTTP ports (not the stats port 1936 or e.g. 6443/9345). Set it
  to `false` to manage the SELinux policy yourself. The VRRP track script lives
  in `/usr/libexec/keepalived` so it may run `systemctl` under enforcing.

**Version policy:** in source mode the role tracks HAProxy **LTS** branches
(even-numbered: 3.0/3.2/3.4). The default is the newest LTS (`3.4.8`). In
package mode the version follows the distribution / configured repo.

---

## Installation

Install the role from Ansible Galaxy:

```bash
ansible-galaxy role install devopsgroupeu.haproxy-keepalived
```

Or pin a version via `requirements.yml` (git source):

```yaml
---
roles:
  - name: devopsgroupeu.haproxy-keepalived
    src: https://github.com/devopsgroupeu/ansible-role-haproxy-keepalived
    version: "v1.3.0"
    scm: git
```

```bash
ansible-galaxy install -r requirements.yml
```

Then reference it as `devopsgroupeu.haproxy-keepalived` in your play (see [Quick Start](#quick-start)).

---

## Quick Start

### 1. Inventory

```yaml
all:
  children:
    proxy_hosts:
      hosts:
        proxy-01:
          ansible_host: 10.0.0.2
          ansible_user: root
        proxy-02:
          ansible_host: 10.0.0.3
          ansible_user: root
    app_servers:
      hosts:
        app-01:
          ansible_host: 10.0.1.10
        app-02:
          ansible_host: 10.0.1.11
        app-03:
          ansible_host: 10.0.1.12
```

### 2. Playbook

```yaml
- name: Deploy HAProxy + Keepalived
  hosts: proxy_hosts
  become: true
  vars:
    haproxy_loadbalancer_master: "proxy-01"
    haproxy_loadbalancer_backup: "proxy-02"

    keepalived_enabled: true
    keepalived_network_interface: "eth0"
    keepalived_vrrp_instances:
      - vrrp_instance_name: VI_1
        virtual_ipaddress: "10.0.0.100"
        virtual_router_id: 51

    haproxy_frontends:
      - name: http_frontend
        address: "*"
        port: 80
        default_backend: app_backend
        mode: http

    haproxy_backends:
      - name: app_backend
        balance: roundrobin
        mode: http
        httpcheck: true
        servers: "{{ groups['app_servers'] }}"
        port: 8080
        options:
          - check
  roles:
    - role: devopsgroupeu.haproxy-keepalived
```

### 3. Run

```bash
ansible-playbook -i examples/inventory/proxy_hosts.yml playbook.yml
```

### 4. Access

| Service | URL |
|---------|-----|
| Application | `http://10.0.0.100` |
| HAProxy Stats | `http://127.0.0.1:1936/haproxy/stats` on each node (`haproxy_stats_bind_addr` is loopback by default) |

---

## Architecture

```mermaid
graph TD
    Client(["Client"])
    VIP["Virtual IP (VIP)\nfloating address"]

    subgraph proxy-01 ["proxy-01 - MASTER"]
        H1["HAProxy"]
        K1["Keepalived VRRP"]
    end

    subgraph proxy-02 ["proxy-02 - BACKUP"]
        H2["HAProxy"]
        K2["Keepalived VRRP"]
    end

    subgraph backends ["Backend Pool"]
        B1["server-01"]
        B2["server-02"]
        B3["server-03"]
    end

    Client --> VIP
    VIP -->|"active"| H1
    VIP -.->|"standby"| H2
    H1 --> B1 & B2 & B3
    K1 <-->|"VRRP unicast"| K2
```

> Full diagrams - failover sequence, cloud floating IP flow, request path, task execution order: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

### How failover works

Keepalived runs a `vrrp_script` (`haproxy_check`) every 2s (`interval 2`,
`fall 2`, `rise 2`). It calls `/usr/libexec/keepalived/haproxy-check`, a script
the role writes with `keepalived_haproxy_check_script` (default
`/usr/bin/systemctl is-active --quiet haproxy`). Override that variable if your
systemd binary is elsewhere. The script lives in `/usr/libexec/keepalived`
because EL9 SELinux runs scripts there as `keepalived_unconfined_script_t`;
keepalived's own domain (`keepalived_t`) may not execute `systemctl`.

- **Healthy:** master holds base priority **100**, backup **90**; the VIP
  sits on the master.
- **HAProxy dies on the master:** after `fall 2` consecutive failures the
  track script fails, the master's `vrrp_instance` enters **FAULT** and
  releases the VIP. The backup, seeing no higher-priority advertisement,
  transitions to **MASTER** and brings up the VIP - typically within
  `interval × fall` (≈4s) plus one VRRP advert interval.
- **HAProxy recovers:** after `rise 2` successes the node leaves FAULT. With
  default preempt, the original master (priority 100) reclaims the VIP.

The script uses **no `weight`**: a positive weight would *add* to the
master's priority and prevent the VIP from ever moving. FAULT-on-failure is
the correct, deterministic behavior.

---

## Inventory Structure

The role identifies the master and backup nodes by hostname using `haproxy_loadbalancer_master` and `haproxy_loadbalancer_backup`. Left unset, the master is the first host of `keepalived_peer_group` and the backup the first other host of it. Both nodes run HAProxy; Keepalived assigns the VIP to the master and fails over to the backup if the master goes down.

When the interface name differs between nodes, set `keepalived_network_interface: ""` and give each node its address on the VRRP network in `keepalived_source_address` (for example from a host variable). It must be the primary IPv4 address of an interface, without prefix; the role then uses that interface, and the address as `unicast_src_ip`. A VIP equal to a node address (this node or a unicast peer) is refused. With peers discovered from `keepalived_peer_group`, run the role on all its hosts together (not `--limit` to one node): each node reads its peers' addresses from that run.

---

## Variables

The tables below cover the common variables. The full reference, including
source builds, TLS, listen sections, VRRP tuning and directories, is in
[docs/CONFIGURATION.md](docs/CONFIGURATION.md).

### Core

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_enabled` | `true` | Install and configure HAProxy |
| `haproxy_version` | `3.4.8` | HAProxy source version (source mode only; LTS even branch) |
| `haproxy_install_method` | `package` | `package` (distro or branch repo) or `source` (compile) |
| `haproxy_branch` | `""` | Package mode: install `haproxy=<branch>.*` from the upstream branch repo. Ubuntu 24.04: `3.0`, `3.2`; Debian 12: `3.0`, `3.2`; Debian 13: `3.2`, `3.4`; not on EL9 |
| `haproxy_loadbalancer_master` | first host of `keepalived_peer_group` | Hostname of the master proxy node (required with Keepalived) |
| `haproxy_loadbalancer_backup` | first other host of `keepalived_peer_group` | Hostname of the backup proxy node (required with Keepalived) |
| `haproxy_mode` | `http` | Default proxy mode: `http` or `tcp` |
| `haproxy_maxconn` | `3000` | Maximum simultaneous connections |
| `haproxy_retries` | `3` | Connection retry attempts |
| `haproxy_timeout_connect` | `10s` | Backend connection timeout |
| `haproxy_timeout_client` | `1m` | Client inactivity timeout |
| `haproxy_timeout_server` | `1m` | Server response timeout |
| `haproxy_timeout_check` | `10s` | Health check timeout |
| `haproxy_stats` | `true` | Enable the HAProxy statistics page |
| `haproxy_stats_port` | `1936` | Statistics page port |
| `haproxy_stats_bind_addr` | `127.0.0.1` | Statistics page bind address - loopback by default |
| `haproxy_stats_page_user` | `admin` | Statistics page username |
| `haproxy_stats_page_pass` | - | Statistics page password (use Vault) |
| `haproxy_stats_page_uri` | `/haproxy/stats` | Statistics page URI |
| `haproxy_config_change_action` | `restarted` | How a config or certificate change is applied: `restarted` or `reloaded` (seamless; used once the running config is role-managed) |

**Applying changes.** A config or certificate change is applied in the same
play, one host at a time (`throttle: 1` on the apply tasks and the restart
handlers). The default `restarted` closes established connections; set
`haproxy_config_change_action: reloaded` for a seamless reload. The first
takeover of the package-started stock config and a new source-built binary are
always a restart. To also keep checks and package upgrades from running on both
load balancers at once, roll the play one node at a time. Unicast peer discovery
and inventory-group backends read the other hosts' facts, so gather those first:

```yaml
- name: Gather facts for peer and backend discovery
  hosts: proxy_hosts:app_servers
  gather_facts: true
  tasks: []

- name: Deploy HAProxy + Keepalived
  hosts: proxy_hosts
  become: true
  serial: 1
  roles:
    - role: devopsgroupeu.haproxy-keepalived
```

### Frontends

```yaml
haproxy_frontends:
  - name: http_frontend        # Unique frontend name
    address: "*"               # Bind address
    port: 80                   # Bind port
    default_backend: app_backend
    mode: http                 # http or tcp
    ssl: false                 # Enable SSL termination (optional)
    crts: []                   # List of PEM certificate paths (optional)
    monitor_uri: /health       # Expose a health check URI (optional)
```

### Backends

```yaml
haproxy_backend_default_balance: roundrobin

haproxy_backends:
  - name: app_backend
    balance: roundrobin        # Load balancing algorithm
    mode: http                 # http or tcp
    httpcheck: true            # Enable HTTP health checks
    servers: "{{ groups['app_servers'] }}"  # See backend specification methods below
    port: 8080
    options:
      - check
```

### Keepalived

```yaml
keepalived_enabled: true
keepalived_version: 2.4.3
keepalived_network_interface: eth0   # Interface to bind the VIP to ("" = the one whose primary IPv4 is keepalived_source_address)

keepalived_vrrp_instances:
  - vrrp_instance_name: VI_1         # Must be unique per instance
    virtual_ipaddress: "10.0.0.100"  # The floating VIP
    virtual_router_id: 51            # 1-255, must be unique per VRRP cluster
```

Multiple VIPs are supported - add more items to `keepalived_vrrp_instances`.
VIPs must be IPv4 (IPv6 VIPs are not supported by this role).

> Unicast VRRP (the default) is not authenticated unless `keepalived_auth_type`
> is set, and `PASS` is cleartext. Firewall VRRP (IP protocol 112) so the
> proxies accept it only from the peer addresses.

### Cloud Floating IP

Optional: pair the internal VRRP VIP with a provider-managed floating IP so a
public address always follows the active master. On VIP transition, Keepalived
runs a notify script that reassigns the floating IP via the provider's API.

> The bundled notify script targets the Hetzner Cloud v1 API. For other
> providers, point `cloud_api_endpoint` at your API and supply a matching notify
> script - the wiring into Keepalived is identical.

```yaml
cloud_floating_ip_enabled: true
cloud_api_token: "{{ vault_cloud_api_token }}"
cloud_floating_ip_address: "1.2.3.4"
```

The API token is written to `/etc/keepalived/cloud-floating-ip.env` (`0600`),
never into the script body. On VIP transition, Keepalived runs the notify
script which reassigns the floating IP to the new master.

---

## Backend Server Specification

Three methods are supported - choose based on your setup:

### 1. Inventory group (recommended)

```yaml
servers: "{{ groups['app_servers'] }}"
```

Hostnames are resolved from your inventory, in this order: `ansible_ssh_host`,
the gathered default IPv4 address (`ansible_facts['default_ipv4']`),
`ansible_host`, then the hostname itself.

### 2. Hostname list

```yaml
servers:
  - app-01
  - app-02
  - app-03
```

### 3. Explicit IPs

```yaml
servers:
  - name: app-01
    address: 10.0.1.10
    port: 8080
  - name: app-02
    address: 10.0.1.11
    port: 8080
```

---

## Directory Structure

```
ansible-role-haproxy-keepalived/
|-- defaults/
|   `-- main.yml                         # All default variables
|-- files/
|   `-- certs/                           # SSL certificate storage
|-- handlers/
|   `-- main.yml                         # Restart/reload handlers, backup cleanup
|-- meta/
|   |-- argument_specs.yml               # Variable types and defaults (validated)
|   `-- main.yml                         # Galaxy metadata
|-- tasks/
|   |-- main.yml                         # Entry point
|   |-- validate.yml                     # Input validation
|   |-- setup.yml                        # Prerequisites, user, sysctl, SELinux
|   |-- haproxy.yml                      # HAProxy config + service
|   |-- haproxy_install_package.yml      # HAProxy from distro or branch repo
|   |-- haproxy_install_source.yml       # HAProxy compiled from source
|   |-- keepalived.yml                   # Keepalived config + service
|   |-- keepalived_install_package.yml   # Keepalived from the distro
|   |-- keepalived_install_source.yml    # Keepalived compiled from source
|   |-- cloud_floating_ip.yml            # Cloud floating IP notify script
|   `-- logrotate.yml                    # Rotation of role-managed logs
`-- templates/
    |-- haproxy.cfg.j2                   # HAProxy configuration
    |-- keepalived.conf.j2               # Keepalived configuration
    |-- keepalived-haproxy-check.sh.j2   # VRRP track script (HAProxy health)
    |-- cloud-floating-ip-notify.sh.j2   # Failover notify script
    |-- haproxy-tmpfiles.conf.j2         # Runtime directories at boot
    |-- haproxy-rsyslog.conf.j2          # rsyslog UDP receiver for HAProxy
    |-- haproxy-debian-pin.pref.j2       # apt pin for the Debian branch repo
    |-- keepalived.service.d-override.conf.j2  # Keepalived unit drop-in
    `-- haproxy-keepalived-logrotate.j2  # logrotate rules
```

---

## Troubleshooting

See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) for common issues.

**Quick checks:**

```bash
# HAProxy status and config test
systemctl status haproxy
haproxy -c -f /etc/haproxy/haproxy.cfg

# Keepalived status and VIP assignment
systemctl status keepalived
ip addr show | grep <vip-address>

# Live HAProxy logs
journalctl -u haproxy -f

# Stats page (requires credentials; loopback-bound by default, run on the node)
curl -u admin:<password> http://127.0.0.1:1936/haproxy/stats
```

---

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](.github/CONTRIBUTING.md) to get started.

## Code of Conduct

Read our [Code of Conduct](.github/CODE_OF_CONDUCT.md).

## Changelog

See the [GitHub Releases](https://github.com/devopsgroupeu/ansible-role-haproxy-keepalived/releases) page for release history.

## License

```
Copyright 2025 DevOpsGroup

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

> For more information or support, please refer to the official documentation or contact us at info@devopsgroup.sk
