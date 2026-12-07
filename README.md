# RustFS

[RustFS](https://rustfs.com) S3-compatible object store based on docker compose for experimenting and short workshops.

- S3 API: container port `9000`
- Web console: container port `9001`, path `/rustfs/console/`
- Data and logs: bind-mounted from the host (by default under `/data/storage/rustfs/`)

## Local setup

1. Create the local configuration and set the credentials:

   ```bash
   cp .env.example .env
   openssl rand -hex 12      # -> RUSTFS_ACCESS_KEY
   openssl rand -base64 30   # -> RUSTFS_SECRET_KEY
   ```

   Edit `.env` and paste in the generated values. `.env` is git-ignored: never commit it.

2. Create the host directories. The container runs as uid/gid `10001`:

   ```bash
   sudo mkdir -p /data/storage/rustfs/data /data/storage/rustfs/logs
   sudo chown -R 10001:10001 /data/storage/rustfs
   ```

3. Start the service:

   ```bash
   docker compose up -d
   ```

## Deploy on SURF Research Cloud

This repository includes an Ansible playbook (`research-cloud-component.yml`) to deploy RustFS on [SURF Research Cloud](https://www.surf.nl/en/services/surf-research-cloud) (SRC).

1. [Create a component](https://servicedesk.surf.nl/wiki/display/WIKI/Create+a+component) that runs the playbook, with the following parameters:

   | Parameter | Default | Description |
   |-----------|---------|-------------|
   | `rustfs_image_tag` | `1.0.0` | Image tag of `rustfs/rustfs` (pin a release; see [the available tags](https://hub.docker.com/r/rustfs/rustfs/tags)). |
   | `user_storage_name` | `storage` | Name of the attached storage volume to persist root credentials, data, and logs. |

2. [Create a catalog item](https://servicedesk.surf.nl/wiki/display/WIKI/Create+a+catalog+item) with the following components:
   - SRC-OS
   - SRC-CO
   - SRC-Nginx
   - SRC-External plugin
   - Docker Environment
   - The RustFS component created above

   In the parameter settings, select "Make interactive" for `rustfs_image_tag` and `user_storage_name`, so that they can be set via the wizard.

The playbook generates the access and secret key pair on the VM. To retrieve them:

```bash
ssh <USER>@<DOMAIN> sudo docker exec rustfs printenv RUSTFS_ACCESS_KEY
ssh <USER>@<DOMAIN> sudo docker exec rustfs printenv RUSTFS_SECRET_KEY
```
