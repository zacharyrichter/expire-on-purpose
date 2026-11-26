# Protecting the key during a run

The host CA private key is the one secret in this system. Anyone holding it can mint a certificate for any name, and every client that trusts the CA will believe it. It is stored `age`-encrypted on an offline drive, and the only time it exists in usable form is during a renewal. This page lists every control around that window and what each one is for.

The controls are in [`cert-renewal/renew-host-certs`](../cert-renewal/renew-host-certs) unless noted.

## The key never reaches a disk

| Control | What it defends against |
|---|---|
| The key is decrypted into `/run/user/<uid>/ca-tmp`, a tmpfs owned by the user and mode 700 | The key landing in a file on persistent storage |
| The wrapper refuses to run if `swapon` reports any swap | A tmpfs page being written to swap, which would put the key on disk |
| The bastion has no swap at all: the `fstab` swap line is commented out and resume is disabled (`RESUME=none`), with 2 GB of RAM and ballooning off | Someone re-enabling swap later, or hibernation writing memory to disk. The wrapper's check is the second lock, not the only one |
| The wrapper refuses to run if `/run/user/<uid>` is not a tmpfs | Running from a session where the runtime directory isn't RAM (it is created by logging in over SSH) |
| The encrypted `.age` copy is shredded immediately after decryption | A second copy of the encrypted key outliving the run |

## The key is the right key

The decrypted file's fingerprint is compared with a value pinned in the wrapper, and the run stops before signing if they differ. The pinned value is in the repository, so changing it is a reviewed change, shown in the diff at the next `update`. The fingerprint comes from the CA's public key file, which is not secret.

This catches the plausible mistake: two CAs live on the same drive (a host CA and a user CA), and copying the wrong one would otherwise sign host certificates with a key clients don't trust for hosts.

## The key is gone afterwards

- An `EXIT` trap shreds every file in the directory and removes it. `INT`, `TERM` and `HUP` are trapped as well, so Ctrl-C and a dropped session both clean up.
- The renewal ends by calling cleanup explicitly and then **verifying** the directory no longer exists. The line `Cleanup verified: ... is gone (CA key shredded).` is a check that ran, not a message printed on the way out.
- A run that was killed too hard for the trap to fire leaves the directory behind. The next run notices and refuses to start until `--cleanup` is run.

## Nothing else can run while the key is unlocked

This is the part people skip. While the key is on the bastion, any code the tool loads is code that can read it, so the tool is built to load only what is expected.

| Control | What it defends against |
|---|---|
| `PATH` is fixed to the system directories at the top of the script | A planted `age`, `ssh-keygen` or `shred` earlier in the user's `PATH` |
| Ansible runs under `env -i`: no inherited `ANSIBLE_*` or `PYTHON*` variables, no user site-packages, `ANSIBLE_CONFIG` pointing at the installed config | Environment variables that redirect Ansible to code the user can write |
| The installed [`ansible.cfg`](../cert-renewal/ansible.cfg) pins every plugin, module, role and collection path to an empty root-owned directory, and turns off the system collections scan | A user-writable plugin or collection being picked up. Only `ansible.builtin` is used |
| `check_install` runs first and refuses if anything under `/opt/cert-renewal` is not owned by root or is writable by group or other | The tool itself being modified between runs |
| Ansible is installed with `--no-install-recommends` | A larger package set than the tool needs on the host that holds the CA |

## The tool arrives through review

The installed copy changes only through `sudo renew-host-certs update`:

- It authenticates to the Git server with a token for a dedicated, restricted, read-only user that has Read on this one repository and a `read:repository`-only token. The token and the server settings are in root-only files (mode 600, owned by root); the update refuses to run if they are not.
- The bastion reaches the Git server on port 443 only.
- It downloads the files at one commit, prints the installed commit and the latest commit, and shows a recursive diff of everything that would change. It installs only on a typed `yes`. The commit hash is meant to be compared with the Git server's web interface, which is a check made outside the bastion.
- The token header file is shredded when the update exits.
- The first install is a bootstrap by hand: download the wrapper, read it, then run `sudo bash ./renew-host-certs update`.

The update runs as root and the renewal as the admin user, so a compromised admin session cannot rewrite the tool the next renewal will run.

## How it was first rolled out

The tool went live the way it is meant to be used: a pilot on one host, then an interrupt test (Ctrl-C partway through, confirming the key directory was gone), then the full fleet. The first full run covered every host in the group with no per-host manual step.

## What this does not defend against

Root on the bastion during the run. Root can read RAM, so the controls above shrink the window to the length of a supervised run and keep the key off every disk, but do not make it unreachable to someone who already owns the host. That is why the bastion is the most restricted host in the lab and has no inbound certificate trust of its own. The design is in [air-gap-the-keys](https://github.com/zacharyrichter/air-gap-the-keys).
