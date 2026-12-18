# FlightDeck for Roon 0.9.14 with Docker

FlightDeck runs as a separate Roon extension. One server serves every browser in the house. If you already have it running, [update your existing installation](#update).

## Requirements

- A Linux host with Docker Engine and the Compose plugin on the same LAN as Roon Server. The image supports AMD64 and ARM64.
- TCP port **8440** for the browser interface. Optional HTTPS uses TCP **8443**.
- A persistent data directory writable by the container user, UID 1000.

Keep FlightDeck on your home network. Its pages have no login. Anyone who can reach them can control playback. Leave both ports closed to the internet.

## New installation

Run these commands once in a new folder. They download the [Compose file](compose.yaml) and select the published [0.9.14 image](https://hub.docker.com/r/rheos/flightdeck/tags) by its exact digest.

```bash
(
  set -eu
  umask 077
  mkdir "$HOME/flightdeck"
  cd "$HOME/flightdeck"
  curl -fsSL https://raw.githubusercontent.com/LINVALE/FlightDeck/main/release/compose.yaml -o compose.yaml
  mkdir data
  sudo chown 1000:1000 data
  printf '%s\n' 'FLIGHTDECK_IMAGE=rheos/flightdeck:0.9.14@sha256:f971d0efcca7c40403f9409079d6e19052856ec61f292ee52ffbef3a6a058a54' > .env
  docker compose pull
  docker compose up -d
)
```

In Roon, open **Settings → Extensions** and enable **FlightDeck** by Linvale. Then open `http://flightdeck.local:8440/`. If your browser can’t find that name, replace `flightdeck.local` with the Linux host’s LAN address. The TV guide is at `/setup`.

You can enable local HTTPS under **Deck settings → Secure access**, or open `/secure` for certificate setup instructions. HTTP remains available for devices such as TVs.

## Update

Keep your existing Compose directory, project name, environment file and data mount. The data folder holds the Roon pairing, remembered displays, settings and play history. Back it up before upgrading.

For a standalone installation, open your existing `.env` file and change **only** the `FLIGHTDECK_IMAGE` line. Keep any other entries.

```dotenv
FLIGHTDECK_IMAGE=rheos/flightdeck:0.9.14@sha256:f971d0efcca7c40403f9409079d6e19052856ec61f292ee52ffbef3a6a058a54
```

From the directory containing your Compose file, run the following commands. If your original deployment used flags such as `--env-file`, `-p` or `-f`, keep using those flags.

```bash
docker compose pull flightdeck
docker compose up -d flightdeck
docker compose ps flightdeck
```

If you installed a separate FlightDeck module from a RHEOS download, use the update instructions in that module. You can update FlightDeck independently of RHEOS. Keep any older host-managed installation with its original launcher. Legacy installations with a `host-switch.json` file can wait for their host to enable them before opening a web page.

## Check the server

If the page doesn’t open, check that FlightDeck is running and that another service hasn’t already taken port 8440.

```bash
docker compose ps flightdeck
docker compose logs --tail=50 flightdeck
```

To stop FlightDeck while keeping the data, run `docker compose stop flightdeck`. To start it again, run `docker compose up -d flightdeck`.

[Back to FlightDeck](../README.md)
