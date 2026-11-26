# Failure modes

Every refusal the tool makes, what it means, and what to do. A refusal before the key is decrypted changes nothing anywhere.

## Refusals before signing

| Message | Cause | Fix |
|---|---|---|
| `run as the admin user, not root` | Run as root or with `sudo` | Run as the admin user. The tool asks for the sudo password itself |
| `swap is enabled on the bastion` | Someone turned swap back on | Turn it off. Don't work around the check: the bastion has no swap on purpose |
| `... is not a tmpfs` | `/run/user/<uid>` isn't RAM, usually a session that didn't come through SSH | Log in over SSH so the session manager creates it |
| `leftover .../ca-tmp` | An earlier run was killed hard and never ran its cleanup | `renew-host-certs --cleanup`. Logging out of every bastion session, or rebooting, also clears it |
| `untrusted ownership/permissions under /opt/cert-renewal` | Something outside the update path changed the installed tool | Investigate before signing anything, then reinstall with `sudo renew-host-certs update` |
| `CA fingerprint ... is not the host CA` | The wrong key was copied or decrypted | Nothing was signed. Clean up, then copy the right one |
| `has no 'HostCertificate ...'` | That host's sshd configuration lacks the certificate line. Nothing on the host was touched | Restore the line from the baseline sshd drop-in and re-run with `--limit <host>` |

## Failures on one host

One host failing never stops the others. A failed host keeps its old certificate.

| Situation | What the tool did | What to do |
|---|---|---|
| Unreachable at preflight | Reported in the plan | Fix it, or leave it out with `--limit`. Re-run for it later |
| Signed certificate doesn't match the plan (Key ID, principals, expiry) | Stopped before touching the host | The message names the host and the parsed values |
| `sshd -t` or the restart fails after the new certificate is installed | Restored `.prev` and restarted ssh | The message names the failing task. Fix the cause, re-run with `--limit <host>` |
| The restart **also** fails after rollback | Reported it in capitals | Check ssh on that host from its console right away: the hypervisor console for a VM or container, break-glass steps for a physical host |
| The host isn't serving the new certificate | Waits and retries the scan five times, then fails | The previous certificate is at `ssh_host_ed25519_key-cert.pub.prev` on the host |

## Things that took a real incident to learn

- **Restart, never reload.** Hosts whose sshd is socket-activated (`ssh.socket`, as on the containers here) fail `systemctl reload ssh` with "Cannot bind any address" and stop the service until the next connection starts a fresh one. `restart` works on every host.
- **A hand-run script can report success while installing the wrong thing.** The script this replaced once installed a stale certificate left in a temporary directory by an earlier run and said it had worked. The tool now checks the signed certificate's Key ID, principals and validity before deploying, and scans the host afterwards for the exact certificate it just signed.
- **A hand-run script hangs on prompts and keeps its host list in the script.** Both are why the list is the inventory and the prompts are exactly two, at known points.
- **A stale `known_hosts` entry is not a certificate failure.** After a host's OS is reinstalled its host key regenerates, and any client that connected before gets `REMOTE HOST IDENTIFICATION HAS CHANGED`. That is expected; remove the old line with `ssh-keygen -R`.

## When the check goes quiet

The monthly check sends a message even when everything is fine. If the monthly message stops arriving, the check is the thing that is broken, not the certificates: read the unit's journal on the management host. A crashed run sends its own `CHECK FAILED` notification, so silence means the notification path is broken too.
