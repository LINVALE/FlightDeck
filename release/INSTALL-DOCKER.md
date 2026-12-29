# FlightDeck Home 0.10.0 for Roon with Docker

FlightDeck runs as a separate Roon extension. One Home server serves every browser in the house. If you already have it running, [update your existing installation](#update). Store apps update separately.

## Requirements

- A Linux host with Docker Engine and the Compose plugin on the same LAN as Roon Server. The image supports AMD64 and ARM64.
- TCP port **8440** for the browser interface. Optional HTTPS uses TCP **8443**.
- A persistent data directory writable by the container user, UID 1000.

Keep FlightDeck on your home network. Its pages have no login. Anyone who can reach them can control playback. Leave both ports closed to the internet.

## New installation

Run these commands once in a new folder. They download the [Compose file](compose.yaml) and select the published [0.10.0 image](https://hub.docker.com/r/rheos/flightdeck/tags) by its exact digest.

```bash
(
  set -eu
  umask 077
  mkdir "$HOME/flightdeck"
  cd "$HOME/flightdeck"
  curl -fsSL https://raw.githubusercontent.com/LINVALE/FlightDeck/main/release/compose.yaml -o compose.yaml
  mkdir data
  sudo chown 1000:1000 data
  printf '%s\n' 'FLIGHTDECK_IMAGE=rheos/flightdeck:0.10.0@sha256:cb768a617706cbb2c09eadb89f36b57104fccdcbdb3542afdf17a233fca951f7' > .env
  docker compose pull
  docker compose up -d
)
```

In Roon, open **Settings → Extensions** and enable **FlightDeck** by Linvale. Then open `http://flightdeck.local:8440/`. If your browser can’t find that name, replace `flightdeck.local` with the Linux host’s LAN address. The TV guide is at `/setup`.

You can enable local HTTPS under **Deck settings → Secure access**, or open `/secure` for certificate setup instructions. HTTP remains available for devices such as TVs.

## Update

**If you used the managed installer from a RHEOS beta ZIP**, use the new verified package’s `flightdeck` folder. Run `sudo sh ./flightdeck.sh locate`. Check the paths and, if they match your installation and retained data, run `sudo sh ./flightdeck.sh update`. Stop if the helper cannot find the right installation. Keep your data and the exact error. Avoid running Compose in the extracted ZIP.

**For standalone Docker Compose, including the 0.9.14 release**, follow the steps below. Keep your existing Compose directory, project name, environment file and data mount. The data folder holds the Roon pairing, remembered displays, settings and play history. At a quiet time, save the prior image reference and make a consistent backup of the configuration and data.

Open your existing `.env` file and change **only** the `FLIGHTDECK_IMAGE` line. Keep any other entries. The tag for this release is `rheos/flightdeck:0.10.0`. This release does not create or move a `latest` tag. Pulling while the old digest is still in your configuration will keep the old version.

```dotenv
FLIGHTDECK_IMAGE=rheos/flightdeck:0.10.0@sha256:cb768a617706cbb2c09eadb89f36b57104fccdcbdb3542afdf17a233fca951f7
```

If your project specifies the image directly, update that reference in place. In your original project directory, run the following commands. Keep any custom service name and flags such as `--env-file`, `-p` or `-f` from your original deployment.

```bash
docker compose pull flightdeck
docker compose up -d --no-deps flightdeck
docker compose ps --all flightdeck
```

Refresh your browser and check **About** for 0.10.0. Check that your rooms and preferences are still present. You can update FlightDeck independently of RHEOS. Keep any older host-managed installation with its original launcher. Legacy installations with a `host-switch.json` file can wait for their host to enable them before opening a web page.

If pairing unexpectedly starts over, check that the original data is mounted before authorising again. To roll back, stop only FlightDeck, keep the new data separately and restore the saved image reference, configuration and matching data together. Recreate the FlightDeck service in the original project.

## Check the server

Check for **0.10.0** in the browser’s **Help → About**. Roon’s Extensions list may still show **0.1.0** for the extension.

If the page doesn’t open, check that FlightDeck is running and that another service hasn’t already taken port 8440.

```bash
docker compose ps flightdeck
docker compose logs --tail=50 flightdeck
```

To stop FlightDeck while keeping the data, run `docker compose stop flightdeck`. To start it again, run `docker compose up -d flightdeck`.

[Back to FlightDeck](../README.md)
