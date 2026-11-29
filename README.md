# expire-on-purpose

**SSH host certificates that expire every year, renewed by a routine that is safe to run, and watched by a check that tells me when it hasn't been.**

Every host in my lab proves its identity with a certificate signed by an SSH host CA, so no client ever has to answer a "trust this fingerprint?" prompt. The CA's private key lives offline. This repo is the part that keeps those certificates alive: the tool that renews all twelve in one supervised run, the monthly check that warns before any of them lapse, and the reasoning for building it as Ansible on the bastion instead of running a secrets engine.

The CA design, the offline key and the management network are in [air-gap-the-keys](https://github.com/zacharyrichter/air-gap-the-keys). This repo starts where that one stops: *the certificates exist, now keep them valid.*

## The lifecycle

```
            offline drive (CA key, age-encrypted)
                          │  copied by hand, once a year
                          ▼
  ┌─────────────── bastion ────────────────┐
  │  tmpfs only · no swap · fingerprint    │
  │  checked · shredded on every exit      │
  │  renew-host-certs: sign → install →    │
  │  sshd -t → restart → verify served     │
  └───────────────────┬────────────────────┘
                      │ new cert, old one kept as .prev
                      ▼
        every host in the host_certs group
                      ▲
                      │ read-only, monthly
        mgmt-services: cert-expiry-check
                      │
                      ▼
          notification: "Host certs: OK"
```

| Stage | What happens | Where |
|---|---|---|
| Sign | A 52-week host certificate per host, principals taken from inventory, never from the host | [`cert-renewal/renew.yml`](cert-renewal/renew.yml) |
| Protect | The CA key exists decrypted only in RAM, only for the length of a supervised run | [`cert-renewal/renew-host-certs`](cert-renewal/renew-host-certs), [docs/protecting-the-key.md](docs/protecting-the-key.md) |
| Deploy | Install, `sshd -t`, restart, then prove the host is serving the new certificate | [`cert-renewal/renew.yml`](cert-renewal/renew.yml) |
| Watch | Monthly read-only check of every certificate's expiry and principals, sent as a notification | [`playbooks/cert-expiry-check.yml`](playbooks/cert-expiry-check.yml), [`systemd/`](systemd/) |

## What it looks like

The check that runs on the first of every month sends the report as a notification titled `Host certs: OK`, or `Host certs: WARNING (n need attention)` when anything is under 60 days, missing, or has principals that don't match inventory. It also reports the expiry of the management host's own outbound user certificates:

```
Hosts: 12, warn under 60 days
OK   bastion: expires 2027-11-02 (341 days)
OK   pve1: expires 2027-11-02 (341 days)
...
```

Before anything is signed, `renew-host-certs --preflight` needs no key and no prompts and prints one line per host:

```
OK   dmz: Key ID dmz.example.net, principals dmz,dmz.example.net,10.0.60.4, current expiry 2027-11-02
```

A real renewal ends with one result line per host, then the proof that the key is gone:

```
OK   dmz: 2027-11-02 -> 2028-09-01 (serial 20270903100003)
Cleanup verified: /run/user/1000/ca-tmp is gone (CA key shredded).
```

## Design rules

1. **The host list is the inventory.** One `host_certs` group drives both renewal and the monthly check. Adding a host to the group adds it to both, with no change to either tool.
2. **The key is only ever in RAM.** The wrapper refuses to run if the bastion has swap, checks the decrypted key's fingerprint against a pinned value before signing anything, and shreds it on every exit path including Ctrl-C.
3. **Preflight never touches the key.** Reachability, current certificate and principals are checked first, so a bad host is found before the CA is unlocked.
4. **One host failing never stops the others.** A failed host keeps its old certificate. If anything fails after the new one is installed, the old one is restored and ssh restarted.
5. **Success is proven, not reported.** The run ends by scanning each host and confirming the certificate it serves is the one just signed.
6. **The tool's own supply chain is reviewed.** The bastion pulls the code from the internal Git server with a read-only token, shows a diff, and installs only on a typed `yes`.
7. **A silent monitor is a failed monitor.** The check sends a message every month, so no message means the check itself is broken, and a crashed check sends its own `CHECK FAILED` notice.

## What's here

| Path | What it is |
|---|---|
| [`docs/lifecycle.md`](docs/lifecycle.md) | The yearly cycle end to end, and how a new host joins it |
| [`docs/runbook.md`](docs/runbook.md) | The renewal, step by step |
| [`docs/protecting-the-key.md`](docs/protecting-the-key.md) | Every control around the decrypted CA key, and what each one defends against |
| [`docs/failure-modes.md`](docs/failure-modes.md) | What each refusal and error means, and the fix |
| [`docs/decision-ansible-over-a-secrets-engine.md`](docs/decision-ansible-over-a-secrets-engine.md) | Why renewal is an Ansible run on the bastion and not an OpenBao or Vault CA |
| [`cert-renewal/`](cert-renewal/) | The renewal wrapper, playbook, locked-down `ansible.cfg` and install notes |
| [`playbooks/cert-expiry-check.yml`](playbooks/cert-expiry-check.yml) | The read-only monthly check |
| [`systemd/`](systemd/) | The service and timer that run the check |
| [`inventory/hosts.yml`](inventory/hosts.yml) | The `host_certs` group, the one list both tools read |

## Limits

- **Renewal needs a person.** Someone has to carry the encrypted key to the bastion and type its passphrase. That is the design, not a gap: the same step is what keeps the CA offline. The monthly check and a calendar reminder are what make sure it happens.
- **Root on the bastion during a run can read the key.** The controls make the window short and the key RAM-only, not impossible to reach. The bastion is the most restricted host in the lab for that reason.
- **Only hosts that take the certificate are in the group.** An appliance whose firmware can overwrite its sshd configuration, and a NAS appliance with its own SSH quirks, stay on ordinary host-key trust on purpose.
- **Some preconditions live outside this repo:** the CA itself and its offline copy, the sshd drop-in that points `HostCertificate` at the certificate file, and the notification shim at `/usr/local/bin/ntfy-sendmail`.

## Related

- [air-gap-the-keys](https://github.com/zacharyrichter/air-gap-the-keys): the certificate authority, hardware-backed login and isolated management network this repo operates inside.
- [diff-is-the-audit](https://github.com/zacharyrichter/diff-is-the-audit): the fleet standards the `host_certs` hosts are held to, using the same notification shim.
- [renew-and-reload](https://github.com/zacharyrichter/renew-and-reload): the TLS counterpart, certificates for the router, the nodes, the backup server and the proxies by DNS challenge, with a check of what each service actually serves.

Everything here is sanitized: domains are `example.net`, addresses are `10.0.x.x`, and the human account is `admin`.

MIT licensed. See [`LICENSE`](LICENSE).
