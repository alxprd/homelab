# HomeLab

[![Release](https://github.com/alxprd/homelab/actions/workflows/release.yml/badge.svg)](https://github.com/alxprd/homelab/actions/workflows/release.yml)

- Manage [Podman](https://github.com/podman-container-tools/podman) with [Arcane](https://github.com/getarcaneapp/arcane).
- Use [Task](https://github.com/go-task/task) to deploy HomeLab.

## Installation

HomeLab requires the following tools installed on your system:

- [Podman installation](https://podman.io/docs/installation)
- [Task installation](https://taskfile.dev/docs/installation)

To start HomeLab, run the following command on your terminal:

```sh
task start
```

You can now access HomeLab in the following URL: <http://localhost:8080>. Login with the default admin credentials:

- Username: `admin`
- Password: Located inside the file `.secrets/arcane/admin_password`

To stop HomeLab and delete all the data, run the following command on your terminal:

```sh
task stop
```
