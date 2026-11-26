# Renewal runbook

About ten minutes. Run it on the bastion as the admin user, not as root and not with `sudo`: the tool asks for the sudo password itself, once.

## Before

- The offline drive with the encrypted host CA key, and the workstation it plugs into.
- The age passphrase for the key, and the admin account's sudo password (the same on every host).
- Renew any time in the 60 days before the first expiry.

## Steps

1. **Pick up any change to the tool.**
   ```
   sudo renew-host-certs update
   ```
   It prints the installed commit and the Git server's latest commit, then a full diff of everything it would install, and installs only if you type `yes`. Compare the commit hash with the Git server's web interface.

2. **Check every host without touching the key.**
   ```
   renew-host-certs --preflight
   ```
   Expect one `OK` line per host in `host_certs`: Key ID, principals and current expiry. Fix an unreachable host first, or leave it out with `--limit`.

3. **Renew.** Plug the offline drive into the workstation, then on the bastion:
   ```
   renew-host-certs                    # or --limit dmz, or --limit 'pve1,pve2'
   ```
   - It re-runs the preflight, creates the RAM directory and prints an `scp` command. Run that on the workstation, then press Enter on the bastion.
   - **Prompt 1, the age passphrase.** The encrypted copy is shredded right after decryption, and the decrypted key's fingerprint is compared with the pinned value. A mismatch stops the run before anything is signed.
   - **Prompt 2, the BECOME password.** Your sudo password.
   - From here it is unattended. Per host it signs, checks the signed certificate (Key ID, principals, validity) **before touching the host**, keeps the current certificate as `ssh_host_ed25519_key-cert.pub.prev`, installs the new one, runs `sshd -t`, restarts ssh, and confirms with `ssh-keyscan` that the new certificate is the one being served.
   - It ends with one result line per host, then `Cleanup verified: ... is gone (CA key shredded).`

   Your own session on the bastion survives the bastion's ssh restart.

4. **Unplug the offline drive.**

5. **Confirm the new dates** on the management host:
   ```
   cd /opt/ansible-playbooks
   ansible-playbook playbooks/cert-expiry-check.yml >/dev/null; cat /tmp/cert-expiry-report.txt
   ```

6. **Move the calendar reminder** to about 60 days before the new expiry.

Each run keeps its public keys and signed certificates in `~/cert-renewal/runs/<timestamp>/` on the bastion. The CA private key is never among them.

## If it's interrupted

Ctrl-C, a dropped session or a crash is safe: the exit trap shreds the key directory. If a run was killed hard enough that the trap never ran, the next run refuses to start (`leftover .../ca-tmp`); run `renew-host-certs --cleanup`. Logging out of every bastion session, or rebooting, also clears the RAM directory.

The error messages and what to do about each are in [failure-modes.md](failure-modes.md).

## Checking a host by hand

Connect by its alias or its address, not its FQDN. Some FQDNs resolve to the reverse proxy in front of a service, not to the host itself.

## Signing without the tool

If the tool is broken entirely, signing is the same few steps by hand: a RAM-only directory on the bastion, the encrypted key copied in, `age --decrypt`, `ssh-keygen -lf` to check the fingerprint, `ssh-keygen -s ... -h` to sign, then shred and unmount. It is the fallback and the only way to sign user certificates; the CA design is in [air-gap-the-keys](https://github.com/zacharyrichter/air-gap-the-keys).
