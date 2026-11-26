# cert-renewal

Signs and deploys SSH host certificates for every host in the `host_certs` inventory group, using the host CA. It runs on **the bastion only**, as the admin user. The CA private key is decrypted into RAM only and shredded on every exit path.

Monthly expiry monitoring is a separate job: [`playbooks/cert-expiry-check.yml`](../playbooks/cert-expiry-check.yml) and the `cert-expiry-check` timer on the management host.

The runbook is [`docs/runbook.md`](../docs/runbook.md). This file covers installing the tool.

## Files

| Repo path | Installed on the bastion as |
|---|---|
| `cert-renewal/renew-host-certs` | `/opt/cert-renewal/renew-host-certs` (755), symlinked from `/usr/local/bin` |
| `cert-renewal/renew.yml` | `/opt/cert-renewal/renew.yml` |
| `cert-renewal/ansible.cfg` | `/opt/cert-renewal/ansible.cfg` |
| `cert-renewal/README.md` | `/opt/cert-renewal/README.md` |
| `cert-renewal/host_vars/bastion.yml` | `/opt/cert-renewal/inventory/host_vars/bastion.yml` |
| `inventory/hosts.yml` | `/opt/cert-renewal/inventory/hosts.yml` |

Everything under `/opt/cert-renewal` is root-owned and not writable by group or other. The wrapper refuses to run if that stops being true.

`host_vars/bastion.yml` sets `ansible_connection: local`, because the tool runs on the bastion itself. It lives here and not under `inventory/`, so runs from the management host are unaffected.

## Configuration

Set `HOST_CA_FP` near the top of `renew-host-certs` to the fingerprint of your host CA's public key (`ssh-keygen -lf <host-ca>.pub`), and `AGE_NAME` to the name of the encrypted key file. Both are in the repository, so changing either is a reviewed change.

The update path reads two root-only files (owner root, mode 600) in `/etc/cert-renewal/`:

- `update.conf`: `GITEA_URL=https://git.example.net`, `REPO=<owner>/ansible-playbooks`, `BRANCH=main`
- `gitea.token`: the token of a restricted read-only user with Read on this repository only

## Installing and updating

```
sudo renew-host-certs update
```

This shows the installed commit and the Git server's latest commit, then a full diff, and installs only when you type `yes`. Check the commit hash against the Git server's web interface.

Bootstrap, first install only: download `cert-renewal/renew-host-certs` from the Git server, read it, then run `sudo bash ./renew-host-certs update`. It installs everything, itself included.

## Requirements on the bastion

- `age`, `openssh-client`, and `ansible-core` (installed with `--no-install-recommends`)
- no swap, and a login over SSH so `/run/user/<uid>` is a tmpfs
- every host in `host_certs` reachable over SSH by its alias, with sshd already configured with `HostCertificate /etc/ssh/ssh_host_ed25519_key-cert.pub`

## Usage

```
renew-host-certs --preflight [--limit HOSTS]   reachability and signing plan, no key, no prompts
renew-host-certs [--limit HOSTS]               full renewal (age passphrase, then sudo password)
renew-host-certs --cleanup                     shred a leftover CA key directory
sudo renew-host-certs update                   pull from the Git server, show diff, install on confirm
```

If the tool is broken, see "Signing without the tool" in the runbook.
