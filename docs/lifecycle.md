# The certificate lifecycle

A host certificate is a statement, signed by the host CA, that *this key belongs to this host under these names*. Clients that carry one `@cert-authority` line for the CA accept any host that presents such a certificate, so a new or rebuilt host needs no per-client trust step. The cost is that the statement expires, and an expired one is as useless as none. This page is the cycle that keeps them valid.

## What a certificate says

| Field | Value | Why |
|---|---|---|
| Key ID | `<name>.<cert_domain>` | One readable identifier per host in the logs |
| Principals | `<name>`, `<name>.<cert_domain>`, `<cert_ip>` | The three ways the lab connects to a host: short name, FQDN, address |
| Validity | `-5m:+52w` | Starts five minutes in the past so a small clock difference can't make a new certificate "not yet valid"; lasts 52 weeks |
| Serial | `YYYYMMDDHHMM00` plus the host's index in the group | Unique per run and per host, so any certificate seen in a log traces to one run |

All of it comes from the inventory (`cert_domain` on the group, `cert_ip` per host). Nothing is read from the host except its public key, so a compromised or misconfigured host can't choose its own principals.

`cert_ip` is deliberately not `ansible_host`. Setting `ansible_host` makes Ansible connect to the literal address and skip the SSH config aliases that carry each host's login certificate.

## The yearly cycle

| When | What | Tool |
|---|---|---|
| Every month, the 1st at about 10:00 | Read every certificate, compare expiry and principals with inventory, send the report | `cert-expiry-check` timer on the management host |
| 60 days before the first expiry | The report turns to `WARNING`. A calendar reminder set for the same date is the backstop | the check, and a person |
| Any time in those 60 days | Renew the fleet in one run | `renew-host-certs` on the bastion |
| Right after | Run the check on demand and confirm every host shows the new date | `ansible-playbook playbooks/cert-expiry-check.yml` |
| Same day | Move the calendar reminder to 60 days before the new expiry | a person |

Current expiry dates are deliberately not written in any document. The certificates and the check are the only record, so there is nothing to fall out of date.

A host added mid-year with `--limit` gets its own expiry date. The next full round brings it onto the fleet date.

## Two alarms, one failure each

The monthly report covers a certificate about to lapse. It cannot cover the check itself dying, so the check is built to be missed:

- It sends a message every month, `OK` included. If the monthly message stops arriving, the check is broken: read its journal on the management host.
- It runs under a systemd unit whose final step sends a notification on success **and** on failure. A crashed run sends `Host certs: CHECK FAILED` with the unit name to look at.
- The timer is `Persistent=true`, so a run missed because the host was off happens at the next boot.

The check runs as the admin user and connects as the `ansible` account with no `become`. `ssh-keygen -L` reads a world-readable file, so it needs no privilege and changes nothing. Only the final notification step runs as root (systemd's `+` prefix on `ExecStopPost`), so the notification credentials stay in a root-only file.

## Adding a host

1. Add it to `host_certs` in `inventory/hosts.yml` with its **final** static address, then commit and push. The tool reads inventory from the Git server, so the push is the step that makes it known.
2. On the bastion, add the SSH alias and make the first connection. Check the fingerprint against the host's console (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) before accepting it.
3. Confirm sshd already reports the certificate line: `ssh -t <host> 'sudo sshd -T | grep -i hostcertificate'`. The line comes from a baseline sshd drop-in that sets `HostCertificate /etc/ssh/ssh_host_ed25519_key-cert.pub` before the certificate exists; sshd logs a warning that it can't load it and carries on. The renewal playbook checks `sshd -T` and refuses a host without the line rather than editing sshd configuration.
4. `sudo renew-host-certs update`, then `renew-host-certs --limit <host>`.
5. Remove the plain `known_hosts` entry from step 2 (`ssh-keygen -R <ip>`), so trust comes from the host CA alone.

The static address comes first because the address is a principal. Fixing it later means re-signing the certificate and editing every place that names the address.

## Who is not in the group

A host is left out when giving it a certificate would be less safe than not: an appliance firewall whose firmware can silently overwrite its sshd configuration and certificate files, and a NAS appliance with its own SSH behaviour. They stay on ordinary host-key trust, with the fingerprint saved on first connection. The exclusion is a decision, recorded here, not an omission.
