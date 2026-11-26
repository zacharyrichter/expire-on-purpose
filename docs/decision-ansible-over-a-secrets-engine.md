# Decision: Ansible on the bastion, not a secrets-engine CA

**Chosen:** renew host certificates with an Ansible run on the bastion, supervised by a person, with the CA key offline between runs.
**Considered and set aside:** running OpenBao (or HashiCorp Vault) as an SSH certificate authority that issues certificates on demand.

## What I wanted

Renewing twelve certificates by hand once a year was tedious and easy to get subtly wrong. The part of a secrets engine I actually wanted was **automated host-certificate renewal**: one run, every host, nothing to remember per host, and proof at the end.

## What a secrets engine would have meant

An SSH CA in a secrets engine signs certificates through an API, so certificates can be short-lived and issued as needed. To do that the engine has to hold the signing key, available to the running service. In practice that means:

- a new service to run, patch, back up and monitor;
- the CA key online in a running process instead of encrypted on an offline drive;
- an unseal step each time the machine restarts. I leaned toward unsealing by hand, which is a short step at reboot, but it is still a new dependency in the recovery path.

## What I chose, and why it was enough

Renewal is a once-a-year, human-present event whatever tool performs it, because the key is offline and someone has to bring it. Given that, the automation only has to make that one supervised run reliable. It does that with no new service:

| Need | How the Ansible run meets it |
|---|---|
| One list of hosts | The `host_certs` inventory group, shared with the monthly check |
| Nothing forgotten per host | Principals and Key ID computed from inventory for every host in the group |
| Key stays offline | Decrypted into RAM on the bastion for the length of the run, fingerprint-checked, shredded on every exit |
| Safe to run | Preflight before the key is touched; per-host rollback; one host's failure never stops the rest |
| Proof | Each host is scanned afterwards for the exact certificate just signed |
| No new moving parts | Ansible, `ssh-keygen`, `age` and a shell wrapper, all already in the lab |

The signing key still exists decrypted, but only for a supervised run, which is a much smaller exposure than a service that holds it for as long as it is running.

## Why Ansible, and why not the service account

The obvious way to use Ansible here, with the same narrowly-scoped `ansible` service account that does the lab's audits, does not work. `become` never asks sudo to authorise the command itself: it asks it to authorise `/bin/sh -c 'echo BECOME-SUCCESS-<random marker>; <command>'`, and the marker changes every run, so no precisely scoped sudoers rule can match it. The two ways around it were `NOPASSWD: ALL` for the service account, a reversal of the least-privilege reason the account exists, or an SSH forced-command key giving it a direct root login, a standing root credential outside the certificate model. Both were rejected. The full account is in [air-gap-the-keys](https://github.com/zacharyrichter/air-gap-the-keys).

The way through was to stop treating "a person must be present" as "not Ansible". The `become` problem belongs to the service account's narrow rules. Run under the admin user's own identity and sudo, `become` works as designed, with no wildcard rule, no forced-command key and no standing credential. The mistake had been giving the task to the wrong identity, not choosing the wrong tool.

## What this gives up

- **Certificates last 52 weeks, not hours.** A secrets engine could issue certificates that expire in minutes. Here a host certificate is valid for a year, and the controls that matter are the monthly check, the 60-day warning and the offline key.
- **Renewal needs a person with the offline drive.** If nobody renews, certificates lapse. That is why the check exists and is built to be noticed when it stops.
- **No on-demand issuance.** A new host waits for the next supervised run, or a single-host run with `--limit`, instead of requesting its own certificate.

If the lab grew to the point where hosts came and went daily, or where a year-long certificate was an unacceptable window, the trade would change and a secrets engine would be worth its new service. At this size, it would have added a service in exchange for a convenience I already had.
