# Configuration Reference

Full variable reference for the HAProxy + Keepalived role. All variables are defined with defaults in [`defaults/main.yml`](../defaults/main.yml).

---

## Table of Contents

- [Load Balancer Nodes](#load-balancer-nodes)
- [Install Method & Source Build](#install-method--source-build)
- [HAProxy Global](#haproxy-global)
- [SSL/TLS Hardening](#ssltls-hardening)
- [HAProxy Statistics](#haproxy-statistics)
- [Frontends](#frontends)
- [Backends](#backends)
- [Listen Sections](#listen-sections)
- [Raw Config Escape Hatches](#raw-config-escape-hatches)
- [Keepalived](#keepalived)
- [Keepalived VRRP Tuning](#keepalived-vrrp-tuning)
- [Keepalived VRRP Authentication](#keepalived-vrrp-authentication)
- [Cloud Floating IP](#cloud-floating-ip)
- [Directories](#directories)
- [Advanced Examples](#advanced-examples)

---

## Load Balancer Nodes

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_loadbalancer_master` | first host of `keepalived_peer_group` | `inventory_hostname` of the master proxy node. **Required when `keepalived_enabled`** (set it by hand when the peer group has fewer than two hosts). |
| `haproxy_loadbalancer_backup` | first host of `keepalived_peer_group` other than the master | `inventory_hostname` of the backup proxy node. **Required when `keepalived_enabled`.** |

Setup steps follow the enabled components: the HAProxy user and group only with
`haproxy_enabled`, the `ip_nonlocal_bind` sysctl only with `keepalived_enabled`,
and rsyslog only when HAProxy logs via rsyslog or Keepalived is enabled.

The master receives Keepalived priority 100, the backup receives 90. Both run HAProxy; only the master holds the VIP at any time.

---

## Install Method & Source Build

By default both components install from distribution/repo **packages**. Set the
`*_install_method` to `source` to compile from upstream tarballs (needed for the
latest versions, custom build flags, or air-gapped builds).

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_install_method` | `package` | `package` (distro/repo) or `source` (compile) |
| `haproxy_branch` | `""` | Package-mode repo branch (e.g. `"3.2"`, quoted); installs `haproxy=<branch>.*` from the branch repo, also on hosts that already have the distro package; empty = distro default. See the matrix below |
| `haproxy_binary` | method-aware | Path to the haproxy binary (`/usr/local/sbin` source, `/usr/sbin` package) |
| `haproxy_src_sha256` | `sha256:024bd521a6cbbe32b426853147e6bbd6a89b107c5a34144846193fee5b7c6ed1` | SHA256 of the source tarball, matching the default `haproxy_version`; override both together (`sha256:<hex>` or a `.sha256` URL) |
| `haproxy_make_flags_default` | see `defaults/main.yml` | Base `make` flags for source builds |
| `haproxy_make_flags` | derived | Effective `make` flags (adds `USE_SYSTEMD=1` on HAProxy < 3.1 and QUIC on HAProxy >= 2.9); override to fully customize |
| `haproxy_el_builder_repo` | `crb` (Oracle Linux: `ol9_codeready_builder`, RHEL: `codeready-builder-for-rhel-9-<arch>-rpms`) | EL9 repo enabled for the source-build toolchain (provides `lua-devel`) |
| `haproxy_remove_build_deps` | `false` | Purge the HAProxy build toolchain after a source install |
| `haproxy_offline_install` | `false` | Copy a pre-staged tarball from the controller instead of downloading |
| `haproxy_src_local_path` | `""` | Controller path to the pre-staged HAProxy tarball (offline mode) |
| `keepalived_install_method` | `package` | `package` or `source` |
| `keepalived_binary` | method-aware | Path to the keepalived binary |
| `keepalived_src_sha256` | `sha256:a0faef8e401c143487b131b526df7541c1e33d9b8814642fa9dfe8bb250a9632` | SHA256 of the source tarball, matching the default `keepalived_version`; override both together |
| `keepalived_configure_flags_default` | see `defaults/main.yml` | Base `./configure` flags for source builds |
| `keepalived_configure_flags` | = default list | Effective `./configure` flags; override the whole list to customize |
| `keepalived_remove_build_deps` | `{{ haproxy_remove_build_deps }}` | Purge the Keepalived build toolchain after a source install |

Branch repos for `haproxy_branch` (Debian: haproxy.debian.net
`<release>-backports-<branch>`; Ubuntu: `ppa:vbernat/haproxy-<branch>`). Other
pairs, and EL9, fail in validation:

| Release | Branches |
|---------|----------|
| Ubuntu 24.04 (noble) | `3.0`, `3.2` |
| Debian 12 (bookworm) | `3.0`, `3.2` |
| Debian 13 (trixie) | `3.2`, `3.4` |

---

## HAProxy Global

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_enabled` | `true` | Install and configure HAProxy |
| `haproxy_version` | `3.4.8` | Version to install from source (LTS; package mode ignores this) |
| `haproxy_config` | `""` | Full config as a string - bypasses all template generation |
| `haproxy_user` | `haproxy` | System user for the HAProxy process |
| `haproxy_group` | `haproxy` | System group for the HAProxy process |
| `haproxy_selinux_connect_any` | `true` | EL9 with SELinux enabled: set the persistent `haproxy_connect_any` boolean so HAProxy may use any port |
| `haproxy_log_facility` | `local2` | Syslog facility (`local0`-`local7`) |
| `haproxy_mode` | `http` | Default mode: `http` or `tcp` |
| `haproxy_maxconn` | `3000` | Maximum simultaneous connections |
| `haproxy_retries` | `3` | Connection retry attempts on failure |
| `haproxy_timeout_http_request` | `10s` | Max time to receive complete HTTP request |
| `haproxy_timeout_connect` | `10s` | Max time to connect to backend |
| `haproxy_timeout_client` | `1m` | Client inactivity timeout |
| `haproxy_timeout_server` | `1m` | Server inactivity timeout |
| `haproxy_timeout_http_keep_alive` | `10s` | Max time to wait for next HTTP request |
| `haproxy_timeout_check` | `10s` | Health check timeout |
| `haproxy_options` | see below | Default options list for all frontends/backends |

Default `haproxy_options`:
```yaml
haproxy_options:
  - httplog
  - dontlognull
  - forwardfor except 127.0.0.0/8
  - redispatch
```

| `haproxy_journald` | `false` | Send HAProxy logs to journald via `/dev/log` instead of rsyslog UDP |
| `haproxy_config_change_action` | `restarted` | `restarted` or `reloaded`: how a config or certificate change is applied, one host at a time. `reloaded` is used only when the replaced config was already role-managed (it carries the `# managed-by: devopsgroupeu.haproxy_keepalived` line; a config written by an older role version lacks it and is restarted once); the stock-config takeover and a new source-built binary always restart |

**Log files and rotation.** With rsyslog logging the role writes
`/var/log/haproxy-traffic.log` and `/var/log/haproxy-admin.log`; with Keepalived
enabled `/var/log/keepalived.log`; with the cloud Floating IP feature
`cloud_floating_ip_log`. `/etc/logrotate.d/haproxy-keepalived` rotates the ones
in use (daily, 7 kept, compressed). On Debian/Ubuntu package installs the
packaged rule `/etc/rsyslog.d/49-haproxy.conf` sorts first and sends HAProxy
traffic to `/var/log/haproxy.log` (rotated by the package's own logrotate rule).

---

## SSL/TLS Hardening

Applied to the global `ssl-default-bind-*` directives and per-bind `ssl-min-ver`.

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_ssl_min_ver` | `TLSv1.2` | Minimum TLS version accepted on SSL binds |
| `haproxy_ssl_default_bind_ciphers` | see `defaults/main.yml` | Cipher list for TLS 1.2 and below |
| `haproxy_ssl_default_bind_ciphersuites` | see `defaults/main.yml` | Cipher suites for TLS 1.3 |

---

## HAProxy Statistics

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_stats` | `true` | Enable the statistics page |
| `haproxy_stats_port` | `1936` | Port to listen on |
| `haproxy_stats_bind_addr` | `127.0.0.1` | Bind address - loopback by default; widen only if firewalled |
| `haproxy_stats_page_uri` | `/haproxy/stats` | URI path |
| `haproxy_stats_page_user` | `admin` | Username - **change this** |
| `haproxy_stats_page_pass` | `admin` | Password - **change this, use Vault** |
| `haproxy_stats_admin` | `false` | Enable live backend control (enable/disable/drain) from the stats UI - off by default; opt in explicitly |

> The role's validation will **fail** if `haproxy_stats_page_pass` is left as `"admin"`. Store it in Ansible Vault:
> ```yaml
> haproxy_stats_page_pass: "{{ vault_haproxy_stats_pass }}"
> ```

---

## Frontends

```yaml
haproxy_frontends:
  - name: http_frontend          # Required - unique name
    address: "*"                 # Required - bind address
    port: 80                     # Required - bind port
    default_backend: app_backend # Required - backend to route to
    mode: http                   # Optional - http (default) or tcp
    ssl: false                   # Optional - enable SSL termination
    crts: []                     # Optional - list of PEM cert paths (requires ssl: true)
    monitor_uri: /health         # Optional - expose a health endpoint on this frontend
    no_log: false                # Optional - disable logging for this frontend
```

### HTTPS frontend example

```yaml
haproxy_frontends:
  - name: https_frontend
    address: "*"
    port: 443
    default_backend: app_backend
    mode: http
    ssl: true
    crts:
      - /etc/haproxy/certs/example.com.pem
```

> PEM file must contain the full chain + private key concatenated:
> ```bash
> cat cert.crt intermediate.crt private.key > /etc/haproxy/certs/example.com.pem
> ```

### TCP passthrough example

```yaml
haproxy_frontends:
  - name: k8s_api_frontend
    address: "*"
    port: 6443
    default_backend: k8s_api_backend
    mode: tcp
```

---

## Backends

```yaml
haproxy_backend_default_balance: roundrobin

haproxy_backends:
  - name: app_backend            # Required - unique name
    servers: []                  # Required - see server specification below
    port: 8080                   # Required (unless specified per-server)
    mode: http                   # Optional - http (default) or tcp
    balance: roundrobin          # Optional - load balancing algorithm
    httpcheck: true              # Optional - enable HTTP health checks
    httpcheck_method: GET        # Optional - health check HTTP method
    httpcheck_uri: /health       # Optional - health check URI (default /)
    http_check:                  # Optional - advanced health check; enables option httpchk, overrides the two above
      send:
        method: GET
        uri: /health
      expect: status 200
    http_send_name_header: ""    # Optional - send server name in this header
    options:                     # Optional - per-server options
      - check
      - inter 2s
      - rise 2
      - fall 3
```

### Load balancing algorithms

| Value | Description |
|-------|-------------|
| `roundrobin` | Distributes requests evenly (default) |
| `leastconn` | Routes to server with fewest active connections (good for long-lived connections) |
| `source` | Routes based on client IP hash (session persistence without cookies) |
| `uri` | Routes based on request URI hash (good for caching proxies) |

### Server specification methods

**Method 1 - Inventory group (recommended):**
```yaml
servers: "{{ groups['app_servers'] | default([]) }}"
```
Each host resolves to `ansible_ssh_host`, then the gathered default IPv4
address (`ansible_facts['default_ipv4']`), then `ansible_host`, then the
hostname itself. Gather facts on the backend hosts to use their default IPv4.

**Method 2 - Hostname list:**
```yaml
servers:
  - app-01
  - app-02
  - app-03
```

**Method 3 - Explicit IPs:**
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

## Listen Sections

Combined frontend + backend in a single block. Less common - prefer separate `haproxy_frontends` and `haproxy_backends` for clarity.

```yaml
haproxy_listen_default_balance: roundrobin

haproxy_listens:
  - name: mysql                  # Required - unique name
    address: "*"                 # Optional - bind address (default "*")
    port: 3306                   # Required - server port, and bind port unless listen_port is set
    listen_port: 3306            # Optional - bind port when it differs from port
    mode: tcp                    # Optional - tcp (default) or http
    balance: leastconn           # Optional - default haproxy_listen_default_balance
    servers:                     # Required - same three methods as for backends
      - name: mysql01
        address: 10.0.2.10
    options:                     # Optional - server options
      - check
    ssl: false                   # Optional - terminate TLS on the bind line
    crts: []                     # Optional - certificate paths when ssl is true
    ssl_min_ver: TLSv1.2         # Optional - default haproxy_ssl_min_ver
    http_request_rules: []       # Optional - http-request rules
    http_response_rules: []      # Optional - http-response rules
```

Health checks use the same keys as backends (`httpcheck`, `httpcheck_method`,
`httpcheck_uri`, `http_check`).

---

## Raw Config Escape Hatches

For directives the structured variables do not cover. Content is appended
verbatim - only validated by `haproxy -c`.

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_config` | `""` | Full config as a string - bypasses all template generation |
| `haproxy_global_extra` | `""` | Lines appended to the `global` section |
| `haproxy_defaults_extra` | `""` | Lines appended to the `defaults` section |
| `haproxy_custom_sections` | `""` | Appended verbatim at end of file (e.g. `peers` sections) |
| `haproxy_resolvers` | `[]` | Named DNS resolvers - list of `{name, nameservers: ["id ip:port", ...]}` |
| `haproxy_errorfiles` | `[]` | Custom error pages - list of `{code, path}` |

---

## Keepalived

| Variable | Default | Description |
|----------|---------|-------------|
| `keepalived_enabled` | `true` | Install and configure Keepalived |
| `keepalived_version` | `2.4.3` | Version to install from source (package mode ignores this) |
| `keepalived_network_interface` | `eth0` | Interface to bind VRRP to - run `ip link` to confirm. `""`: the interface whose primary IPv4 address is `keepalived_source_address` |
| `keepalived_source_address` | `""` | This node's IPv4 address on the VRRP network, without prefix (usually a host variable). When set it is the `unicast_src_ip` (empty: the interface's primary IPv4 address). With `keepalived_network_interface: ""` it picks the interface and must be that interface's primary IPv4 address (secondary addresses are not matched). A VIP equal to it or to a unicast peer address (`keepalived_unicast_peers` or a `keepalived_peer_group` host) is refused |
| `keepalived_unicast` | `true` | Use unicast instead of multicast (required for most cloud/VM environments) |
| `keepalived_peer_group` | `proxy_hosts` | Inventory group used for automatic unicast peer discovery |
| `keepalived_unicast_peers` | `[]` | Explicit unicast peer IPs - overrides auto-discovery from `keepalived_peer_group` |
| `keepalived_log_facility` | `local1` | Syslog facility set via a systemd drop-in (`-S` flag) |
| `keepalived_haproxy_check_script` | `/usr/bin/systemctl is-active --quiet haproxy` | HAProxy health command, written into `/usr/libexec/keepalived/haproxy-check` that the track script runs (EL9 SELinux runs it as `keepalived_unconfined_script_t`). Use absolute paths |

### VRRP instances

```yaml
keepalived_vrrp_instances:
  - vrrp_instance_name: VI_1         # Required - unique identifier
    virtual_ipaddress: "10.0.0.100"  # Required - the floating VIP
    virtual_router_id: 51            # Required - 1-255, unique on the subnet
    priority: 100                    # Optional - auto-assigned from master/backup
    state: MASTER                    # Optional - auto-assigned from master/backup
    advert_int: 1                    # Optional - overrides keepalived_advert_int
    vrrp_version: 2                  # Optional - overrides keepalived_vrrp_version
    preempt_delay: 0                 # Optional - overrides keepalived_preempt_delay
    garp_master_delay: 0             # Optional - overrides keepalived_garp_master_delay
    garp_master_refresh: 0           # Optional - overrides keepalived_garp_master_refresh
    auth_pass: "{{ vault_vi1_pass }}"  # Optional - overrides keepalived_auth_pass (1-8 chars)
```

Multiple VIPs:
```yaml
keepalived_vrrp_instances:
  - vrrp_instance_name: VI_1
    virtual_ipaddress: "10.0.0.100"
    virtual_router_id: 51
  - vrrp_instance_name: VI_2
    virtual_ipaddress: "10.0.0.101"
    virtual_router_id: 52
```

> `virtual_router_id` must be unique across all VRRP instances on the same network segment. Conflicts cause split-brain.

VIPs must be IPv4 addresses with an optional `/prefix`; IPv6 VIPs are not
supported by this role and fail in validation.

---

## Keepalived VRRP Tuning

VRRP timing, preemption, and sync-group behaviour (most are per-instance overridable).

| Variable | Default | Description |
|----------|---------|-------------|
| `keepalived_nopreempt` | `false` | When true, a recovered master will NOT reclaim the VIP (both nodes rendered as BACKUP) |
| `keepalived_preempt_delay` | `0` | Seconds to wait before preempting (`0` = instant; ignored when `nopreempt` is true). A positive value renders both nodes with initial state `BACKUP` (keepalived ignores `preempt_delay` on a `MASTER`-state node); priority still elects the master. The master may take the VIP over only after the delay, so the role then skips its master VIP check (as with `nopreempt`) |
| `keepalived_advert_int` | `1` | VRRP advertisement interval in seconds |
| `keepalived_vrrp_version` | `2` | VRRP protocol version (`2` or `3`) |
| `keepalived_garp_master_delay` | `0` | Seconds before gratuitous ARP after becoming master (`0` = default) |
| `keepalived_garp_master_refresh` | `0` | Periodic gratuitous ARP refresh interval in seconds (`0` = disabled) |
| `keepalived_sync_groups` | `[]` | Sync groups - list of `{name, instances: [...]}` to fail instances over together |

---

## Keepalived VRRP Authentication

Native VRRP authentication (VRRPv2 only). Disabled by default.

| Variable | Default | Description |
|----------|---------|-------------|
| `keepalived_auth_type` | `""` | `PASS` or `AH`; empty = no authentication block rendered |
| `keepalived_auth_pass` | `""` | Shared secret (max 8 chars, cleartext in the VRRP header) - **store in Ansible Vault** |

```yaml
keepalived_auth_type: "PASS"
keepalived_auth_pass: "{{ vault_keepalived_auth_pass }}"
```

> `PASS` is cleartext on the wire and limited to 8 characters. With or without
> it, firewall VRRP (IP protocol 112) so each proxy accepts unicast VRRP only
> from its peer addresses (`keepalived_unicast_peers` or the
> `keepalived_peer_group` hosts).

---

## Cloud Floating IP

Optional integration that moves a cloud provider floating IP via API when VRRP state changes.

| Variable | Default | Description |
|----------|---------|-------------|
| `cloud_floating_ip_enabled` | `false` | Enable cloud floating IP management |
| `cloud_api_endpoint` | `https://api.hetzner.cloud/v1` | Cloud provider API URL |
| `cloud_api_token` | `""` | API token - **store in Ansible Vault** |
| `cloud_floating_ip_address` | `""` | The floating IP to manage |
| `cloud_server_name` | `{{ inventory_hostname }}` | Server identifier for API calls |
| `cloud_floating_ip_interface` | `eth0` | Interface to assign floating IP to |
| `cloud_floating_ip_log` | `/var/log/cloud-floating-ip.log` | Log file for the notify script (raw API bodies are not logged) |

```yaml
cloud_floating_ip_enabled: true
cloud_api_endpoint: "https://api.hetzner.cloud/v1"
cloud_api_token: "{{ vault_cloud_api_token }}"
cloud_floating_ip_address: "95.217.1.100"
```

On a MASTER transition the notify script retries the assign call up to 5 times
(2 s apart) while the API answers `locked` (another action on the Floating IP is
still running, e.g. the boot-time unit and `notify_master` racing). The token is
read from the `0600` env file and handed to curl through a temporary `0600`
header file, never on the command line.

---

## Directories

Installation and configuration paths. Generally safe to leave at defaults unless
you have specific filesystem requirements.

| Variable | Default | Description |
|----------|---------|-------------|
| `haproxy_config_dir` | `/etc/haproxy` | HAProxy config directory (`haproxy.cfg`, `certs/`) |
| `haproxy_socket_dir` | `/var/lib/haproxy` | Runtime directory for Unix sockets and chroot |
| `haproxy_admin_socket_dir` | `/run/haproxy` | Admin runtime socket dir - must live OUTSIDE `haproxy_socket_dir` (chroot); recreated at boot by `/etc/tmpfiles.d/haproxy.conf` |
| `haproxy_admin_socket` | `{{ haproxy_admin_socket_dir }}/admin.sock` | Admin socket path for hitless reloads |
| `haproxy_hard_stop_after` | `30s` | Force-stop old workers this long after a reload (drains long-lived connections) |
| `haproxy_install_dir` | `/usr/local/src` | Source compilation directory (source mode only) |
| `haproxy_ssl_cert_src` | `""` | Controller dir of SSL certs to deploy into `{{ haproxy_config_dir }}/certs/` (files `0640`, never shown in `--diff`; a changed cert restarts HAProxy in the same run); empty = none |
| `keepalived_config_dir` | `/etc/keepalived` | Keepalived config directory (`keepalived.conf`) |

`/etc/tmpfiles.d/haproxy.conf` (it replaces the vendor file of the same name)
recreates `haproxy_socket_dir` and `haproxy_admin_socket_dir` as
`0750 root:{{ haproxy_group }}` at every boot, because `/run` is a tmpfs.

`haproxy.cfg` (`root:{{ haproxy_group }}`) and `keepalived.conf` (`root:root`)
are written with mode `0640`, as are the config backups the role keeps, because
they contain the stats credentials and the VRRP `auth_pass`. A non-root tool
that reads `haproxy.cfg` must be in `haproxy_group`.

---

## Advanced Examples

### Full HA setup with HTTPS and health checks

```yaml
haproxy_loadbalancer_master: "proxy-01"
haproxy_loadbalancer_backup: "proxy-02"

keepalived_enabled: true
keepalived_network_interface: eth0
keepalived_vrrp_instances:
  - vrrp_instance_name: VI_1
    virtual_ipaddress: "10.0.0.100"
    virtual_router_id: 51

haproxy_stats: true
haproxy_stats_page_pass: "{{ vault_haproxy_stats_pass }}"

haproxy_frontends:
  - name: http_frontend
    address: "*"
    port: 80
    default_backend: app_backend
    mode: http
    monitor_uri: /health

  - name: https_frontend
    address: "*"
    port: 443
    default_backend: app_backend
    mode: http
    ssl: true
    crts:
      - /etc/haproxy/certs/example.com.pem

haproxy_backends:
  - name: app_backend
    balance: leastconn
    mode: http
    http_check:
      send:
        method: GET
        uri: /api/health
      expect: status 200
    servers: "{{ groups['app_servers'] }}"
    port: 8080
    options:
      - check
      - inter 5s
      - rise 2
      - fall 3
```

### TCP load balancer (database, Kubernetes API)

```yaml
haproxy_frontends:
  - name: postgres_frontend
    address: "*"
    port: 5432
    default_backend: postgres_backend
    mode: tcp

haproxy_backends:
  - name: postgres_backend
    balance: leastconn
    mode: tcp
    servers:
      - name: db-01
        address: 10.0.2.10
        port: 5432
      - name: db-02
        address: 10.0.2.11
        port: 5432
    options:
      - check
      - inter 10s
```
