# <Task List>

Laravel project Task List, built while following the Udemy course "Laravel & PHP Mastery: Build 5 Real-World Projects".
It runs entirely in Docker (PHP 8.3, nginx, MySQL 8.4, Mailpit), so you do not
need PHP, Composer or Node.js on your machine.

## Requirements

- Docker with Compose V2
- Git and make

### Linux (Ubuntu)

1. Install Docker Engine and the Compose plugin: https://docs.docker.com/engine/install/ubuntu/
2. Allow your user to run Docker, then log out and back in:
   `sudo usermod -aG docker "$USER"`
3. `sudo apt update && sudo apt install -y make git`

### Windows (Docker Desktop + WSL2)

Run **everything** from a WSL Ubuntu terminal, not PowerShell, CMD or Git Bash.

1. Install Docker Desktop and enable *Settings → Resources → WSL integration* for your Ubuntu distro.
2. In the WSL terminal: `sudo apt update && sudo apt install -y make git`
3. Clone the project inside the WSL filesystem (e.g. `~/projects/`), never under `/mnt/c/...`
   (it is very slow and file permissions break).

## Installation

```bash
git clone <repo url> <folder-name>
cd <folder-name>
./setup.sh
make artisan cmd="migrate --seed"
```

During `./setup.sh` you will see `warn Existing project: migrations were NOT run`.
This is expected, which is why the migrate command is run manually afterwards.
Open http://localhost:8080

## Daily use

| Command | What it does |
|---|---|
| `make up` / `make down` | start / stop the containers |
| `make artisan cmd="..."` | run Artisan |
| `make composer cmd="..."` | run Composer |
| `make test` | run the tests |
| `make bash` | shell inside the app container |
| `make help` | list every command |

Stop the project with `make down` when you finish, so it does not
conflict with other projects that use the same ports.

## Services and ports

| Service | URL / port |
|---|---|
| App | http://localhost:8080 |
| Mailpit (caught emails) | http://localhost:8025 |
| MySQL (from the host) | 127.0.0.1:3307 |

If a port is busy, change it in `.env` and run `make up`.

## Troubleshooting

- `bash\r: No such file or directory` or Makefile `missing separator`: CRLF line endings.
  Fix: `sed -i 's/\r$//' setup.sh Makefile`, or re-clone inside WSL.
- `ports are not available`: another program (on Windows, possibly a reserved port range) uses the port.
  Change it in `.env`. To list reserved ranges, run in PowerShell:
  `netsh interface ipv4 show excludedportrange protocol=tcp`
- `permission denied` when talking to Docker (Linux): see the `usermod` step above.
- Config changes are not picked up: `make artisan cmd="config:clear"`.
- Full reset, **deletes the database**: `make destroy`, then `./setup.sh`.