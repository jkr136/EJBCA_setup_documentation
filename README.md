# EJBCA testnet setup

A reproducible **lab example** of EJBCA Community Edition with a persistent MariaDB database, Docker Compose, and SSH-tunneled web access. It does not configure a CA hierarchy or issue ML-DSA certificates; those are future work.

> **Security warning:** This example uses `TLS_SETUP_ENABLED=simple`. Anyone who can reach the HTTPS port can administer EJBCA without a client certificate or login. Binding ports to loopback reduces network exposure, but other users and processes on the VM can still reach them. Use only a trusted, isolated test VM and SSH account. Keyfactor recommends simple mode only for ephemeral tests; persistence here is for lab convenience, not production security.

## Prerequisites

- A Linux VM with Docker Engine, Docker Compose, and OpenSSL installed. The VM needs network access to pull images.
- An SSH login to the VM from the computer running your browser.
- Docker permissions on the VM. If required, prefix Docker commands below with `sudo`.
- At least two CPU cores and 1 GB of RAM for EJBCA; allow additional resources for MariaDB.

Check the tools on the VM:

```bash
docker --version
docker compose version
openssl version
docker info
```

OpenSSL is used below to generate random secrets. The host does **not** need OpenSSL 3.5 to run EJBCA; ML-DSA key generation and TLS clients have separate compatibility requirements.

## 1. Get the example

On the VM:

```bash
git clone https://github.com/jkr136/EJBCA_setup_documentation.git
cd EJBCA_setup_documentation
```

The Compose file uses EJBCA `9.3.7` and MariaDB `11.4`. Review current image security advisories and compatibility before deploying or changing versions. The EJBCA image's current documentation recommends the included Java option for a security mitigation.

## 2. Choose a hostname

The example container hostname is `ca.testnet.equip`. To use another name, edit `hostname` under `ejbca` in `compose.yml` **before the first start**. Prefer a subdomain of a domain you control for longer-lived use; a private suffix could conflict with a future public domain.

The container hostname does not create a DNS record. For SSH-tunneled access using this hostname, configure it to resolve to `127.0.0.1` on the **browser computer**. A hosts-file entry is sufficient for a lab:

```text
127.0.0.1 ca.testnet.equip
```

Direct access by other nodes would instead require internal DNS pointing at the VM's reachable IP, a deliberate network configuration change, and authentication. Do not expose this simple-mode setup to those nodes.

## 3. Generate local secrets

In the cloned directory on the VM, generate the secrets **once**, before the first start:

```bash
umask 077

  {
    printf 'DB_ROOT_PASSWORD=%s\n' "$(openssl rand -hex 32)"
    printf 'DB_PASSWORD=%s\n' "$(openssl rand -hex 32)"
    printf 'PASSWORD_ENCRYPTION_KEY=%s\n' "$(openssl rand -hex 32)"
    printf 'CA_KEYSTOREPASS=%s\n' "$(openssl rand -hex 32)"
    printf 'EJBCA_CLI_DEFAULTPASSWORD=%s\n' "$(openssl rand -hex 32)"
  } > .env
  chmod 600 .env

```

Keep `.env` private and back it up securely. In particular, do not change or lose `PASSWORD_ENCRYPTION_KEY` after initialization: it protects EJBCA's stored passwords. The file is Git-ignored, but Git ignores are not a substitute for checking what you commit. Docker administrators can inspect container environment variables.

## 4. Start the services

```bash
docker compose up -d
docker compose ps
docker compose logs -f ejbca
```

Wait for EJBCA to finish starting. Press `Ctrl+C` to stop viewing logs; it does not stop the containers. Avoid publishing logs because they may contain sensitive information.

The containers run in the background. Closing the terminal does not stop them. `restart: unless-stopped` normally restarts them after the VM and Docker daemon restart, unless they were explicitly stopped.

## 5. Open an SSH tunnel

On your **browser computer**, open a separate terminal and replace the placeholders with your VM login and reachable VM address:

```bash
ssh -L 8443:127.0.0.1:8443 VM_USER@VM_IP
```

Keep this SSH session open. The left-hand port is on your browser computer; the right-hand address and port refer to the VM. If local port 8443 is in use, use another local port such as `-L 9443:127.0.0.1:8443` and use `9443` in the URLs below.

Visit: (Replace "ca.testnet.equip" with "127.0.0.1" in the URLs below, if you have not resolved the DNS)

- RA Web: `https://ca.testnet.equip:8443/ejbca/ra/`
- Admin Web: `https://ca.testnet.equip:8443/ejbca/adminweb/`

The hostname must resolve to `127.0.0.1` on the browser computer as described above. Closing the SSH session closes the tunnel, but leaves the containers running. Reopen the tunnel to reconnect.

The initial HTTPS certificate is issued by EJBCA's Management CA, which your browser may not trust. Verify the Management CA fingerprint through a trusted channel and configure browser trust as appropriate. Visiting `https://127.0.0.1:8443/` instead may additionally cause a hostname mismatch.

## 6. Manage and verify persistence

From the project directory on the VM:

```bash
docker compose ps
docker compose restart
docker compose logs -f ejbca
```

The MariaDB named volume stores the EJBCA database, including software CA keys and configuration. It persists across ordinary container restarts and `docker compose down`. A volume is **not a backup**. Protect and back up the database consistently, together with `.env` and any required token activation codes, and test restoration in an isolated environment.

**Do not run `docker compose down -v` unless you intend to permanently delete the database and CA data.**

## Troubleshooting

- **Cannot connect:** Check `docker compose ps`, the SSH tunnel, the chosen local port, and hostname resolution on the browser computer.
- **Database not ready:** Inspect `docker compose logs database` and `docker compose logs ejbca`. Do not publish logs without removing sensitive information.
- **Browser certificate warning:** Verify trust and hostname as described above; do not assume any warning is safe to bypass.
- **No client certificate presented:** This example uses `simple` mode and does not require a SuperAdmin client certificate. If using a different, client-authenticated configuration, follow the official guide and choose a browser-compatible RSA or EC P-256 administrator key.

## Next steps

- Configure authenticated administration before allowing broader access.
- Document and test an ML-DSA CA hierarchy, node certificate issuance, revocation, and client interoperability.

## References

- [EJBCA Community container documentation](https://hub.docker.com/r/keyfactor/ejbca-ce)
- [Keyfactor Docker Compose tutorial](https://docs.keyfactor.com/ejbca/9.3.4/tutorial-start-out-with-ejbca-docker-container)
- [EJBCA post-quantum cryptography](https://docs.keyfactor.com/ejbca/9.5/post-quantum-cryptography-keys-and-signatures)
