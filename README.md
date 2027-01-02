# ansible role letsencrypt

Issues TLS certificates from [Let's Encrypt](https://letsencrypt.org) on Debian with certbot and renews them, with the HTTP-01 challenges answered by nginx.

## What it does

- Installs `certbot` from Debian through the `apt` role and registers an account with the server.
- Answers the challenges through the sites of the `nginx` role, which runs this one: it gives that role a location for all its sites, with the token of the request and the thumbprint of the account's key. nginx answers from its configuration alone, so there are no challenge files. This role itself doesn't touch nginx, neither its files nor the service.
- Puts a self-signed placeholder in `/etc/letsencrypt/live/<name>` until the certificate is issued, as nginx doesn't start with a certificate that doesn't exist.
- Issues each certificate to `/etc/letsencrypt/live/<name>`, and issues it again when its domains, the key type or the server change. An issued certificate with the same settings is left to the renewals.
- Leaves renewals to the package: `certbot.timer` checks the certificates twice a day, unless `letsencrypt_renewal_enabled` is off. The `nginx` role has nginx reload after each check, so it serves the renewed certificates.
- Deletes a certificate with `state: absent`. Certificates left out of the list stay on the host and are renewed: delete the ones no longer needed.

Running the role accepts the [terms of service](https://letsencrypt.org/repository/) of Let's Encrypt, or of the server in `letsencrypt_server`.

## Requirements

- [`apt`](https://github.com/its-me/ansible.role.apt) role, found by its short name: next to this role in `roles/`, or in the same collection
- [`nginx`](https://github.com/its-me/ansible.role.nginx) role, which runs this one, see [below](#usage)
- The domains point to the host, and port 80 is reachable from the internet, for the renewals too. A domain with an IPv6 address has to answer on it as well

## Variables

| Variable | Default | Description |
|---|---|---|
| `letsencrypt_renewal_enabled` | `true` | Enable and start `certbot.timer`, which renews the certificates; otherwise disable and stop it, and the certificates expire unless you renew them, such as with `systemctl start certbot.service`. Applies to hosts with systemd |
| `letsencrypt_certificates` | `[]` | Certificates, see below |
| `letsencrypt_facts` | `true` | Also issue the certificates from the local facts of the host, see [below](#local-facts) |
| `letsencrypt_email` | `''` | Email of the account, optional; used only when the account is registered |
| `letsencrypt_server` | `https://acme-v02.api.letsencrypt.org/directory` | ACME server |
| `letsencrypt_key_type` | `ecdsa` | Type of the private keys: `ecdsa` or `rsa` |
| `letsencrypt_packages` | `['certbot', 'openssl']` | Packages to install; `openssl` reads the domains of the issued certificates |

Each item of `letsencrypt_certificates`:

| Key | Default | Description |
|---|---|---|
| `name` | | Name of the certificate and of its directory in `/etc/letsencrypt/live`, such as `example.com` |
| `domains` | `[<name>]` | Domains of the certificate, in lower case; HTTP-01 doesn't allow wildcards |
| `state` | `present` | `absent` deletes the certificate |

## Usage

Turn on `nginx_letsencrypt_role_enabled` of the `nginx` role. It then runs this role and adds the answers to the challenges to its sites:

```yaml
- name: Configure web servers
  hosts: web
  roles:
    - role: nginx
      tags: ['nginx']
```

```yaml
nginx_enabled: true
nginx_letsencrypt_role_enabled: true

letsencrypt_certificates:
  - name: example.com
    domains:
      - example.com
      - www.example.com

nginx_sites:
  - name: example.com
    https_redirect: true
    listen:
      - 443 ssl
      - '[::]:443 ssl'
    options: |
      server_name example.com www.example.com
      root /var/www/example.com
      ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem
      ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem
```

- Each domain needs a site in the `nginx` role, with `https_redirect`, or with a listener on port 80 of its own and no `return` or `rewrite` outside its locations. The certificate of a domain without one fails.
- If a certificate can't be issued, the role still issues the others, then stops the run. The site of a failed one keeps the placeholder, and the next run tries again. The reason is in the output of certbot and in `/var/log/letsencrypt/letsencrypt.log`.
- The answers to the challenges belong to one account: if the files in `/etc/letsencrypt/accounts` are replaced, or `letsencrypt_server` changes, run the role again for all the sites, or the renewals fail. Sites that come from another role are updated when that role runs.
- To delete a certificate, set `state: absent` and remove the site that uses it in the same run.

### Without the nginx role

The role has two parts, which the `nginx` role runs as `tasks_from`, before and after it writes its sites:

| Part | Tasks |
|---|---|
| `prepare` | Packages, account and placeholders; sets the fact `letsencrypt_sites_override`, with the location for the sites in the format of `nginx_sites_override` |
| `issue` | Certificates and renewals; `letsencrypt_issued is changed` then tells that the server has to reload |

Run as a whole, the role does both in a row, which works only when the server already answers the challenges. Reloading it is then up to you.

### Local facts

With `letsencrypt_facts` on, the default, the role also issues the certificates it finds under the key `letsencrypt_certificates` in the local facts of the host, the files `/etc/ansible/facts.d/<name>.fact`. This way another role can ask for its certificate, for example with the [`facts`](https://github.com/its-me/ansible.role.facts) role:

```yaml
- name: Ask for a certificate
  ansible.builtin.import_role:
    name: facts
  vars:
    facts_local:
      app:
        letsencrypt_certificates:
          - name: app
            domains:
              - app.example.com
```

A certificate of the variable wins over one of the same name in the facts, and two facts can't share a name. A certificate stays on the host when its fact is removed, like one left out of the list.

### Testing with the staging server

Let's Encrypt limits [how many certificates and failed attempts](https://letsencrypt.org/docs/rate-limits/) it allows. Its staging server has higher limits, but browsers don't trust its certificates:

```yaml
letsencrypt_server: https://acme-staging-v02.api.letsencrypt.org/directory
```

Removing the variable later issues the certificates again from the real server. certbot refuses the other direction, replacing a valid certificate with a staging one.

## Tags

| Tag | Tasks |
|---|---|
| `letsencrypt` | All tasks |
| `packages` | Package installation |
| `config` | Account, placeholders and certificates |
| `service` | Renewal timer |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container with [Pebble](https://github.com/letsencrypt/pebble), a test server of the ACME protocol, which requests the challenges from nginx as Let's Encrypt does. It issues two certificates of the variable and one of a local fact, uses one in a site of the `nginx` role with a redirect to HTTPS and checks that a second run changes nothing. It then verifies the certificates and the responses, that certbot renews a certificate, that other domains and another key type issue the certificate again, only once, that `state: absent` deletes one, that a wildcard fails the run, that a new account issues certificates, and that a certificate that can't be issued doesn't hold back the others. The container has no systemd, so the scenario doesn't cover the timer.

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
