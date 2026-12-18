# FlightDeck for Roon

See what’s playing in every room, browse your library and control Roon from a phone, tablet or TV browser. FlightDeck connects directly to Roon Server. It works with Roon Ready devices, RHEOS rooms and other outputs enabled in Roon. You can use it without RHEOS.

**Version 0.9.14** · [Install with Docker](release/INSTALL-DOCKER.md) · [Update an existing installation](release/INSTALL-DOCKER.md#update) · [Docker Hub](https://hub.docker.com/r/rheos/flightdeck/tags)

![Susie Arioli Band with Jordan Officer, playing I’ll Never Smile Again from Pennies from Heaven](docs/face-dial-artist.png)

*Susie Arioli Band · I’ll Never Smile Again · Pennies from Heaven. The original FlightDeck artist view.*

## Get started

1. [Install FlightDeck 0.9.14](release/INSTALL-DOCKER.md) on a Linux computer on the same network as Roon Server. One server can serve all your screens.
2. In Roon, go to **Settings → Extensions** and enable **FlightDeck** by Linvale.
3. Open `http://flightdeck.local:8440/` in a browser. If your device can’t find that name, use the server’s LAN address in its place.

Already running FlightDeck alongside RHEOS? [Update that installation](release/INSTALL-DOCKER.md#update) to keep your pairing and settings.

The [Roon Extension Manager listing](https://github.com/TheAppgineer/roon-extension-repository/pull/26) is under review. The standalone Docker image is available now.

## Example screens

The screens below show **FlightDeck 0.9.14** with real album covers and example rooms. The library filters use optional **Deep Roon** features. You can enable them in FlightDeck’s settings under **Roon → Settings → Extensions**.

### The Deck

![The Deck showing room cards, artwork and individual volume controls for a group](docs/0.9.14/deck.png)

See what’s playing, group compatible outputs and adjust the volume of the whole group or a single speaker. Open a room for full-screen artwork and playback controls.

### Now Playing

Give each screen its own layout. Put the artwork on the left, in the centre or on the right, choose a progress ring, or switch to Ambient. Save a room bookmark to follow that speaker when it joins a group.

![Jill Barber’s A Wish Under My Pillow with the Mischievous Moon cover and group controls](docs/0.9.14/now-playing.png)

### Browse on a tablet or phone

Choose a room, then open **Browse**. Explore albums, artists, composers and genres, search the library, or find a live radio station. On a phone, filter by genre, release year or rating, then sort the results by most played. **Apply filters** and **Reset** stay within reach as you scroll.

![Browsing a library of albums on a tablet](docs/0.9.14/tablet.png)

<p align="center">
  <img src="docs/0.9.14/phone.png" width="320" alt="FlightDeck Browse on a phone in portrait orientation">
</p>

### A display for the room

Bookmark `/now` on a TV to follow what’s playing, or choose one room for a permanent display.

![Charles Lloyd’s Dreamweaver anthology in the Ring layout](docs/0.9.14/ring.png)

*Featured albums include [Mischievous Moon by Jill Barber](https://jillbarber.bandcamp.com/album/mischievous-moon) and [Dreamweaver by Charles Lloyd](https://www.theshfl.com/album/Dream-Weaver-The-Charles-Lloyd-AnthologyThe-Atlantic-Years-19661969). Artwork belongs to its respective owners.*

## Useful bookmarks

Add these paths to your FlightDeck address. For a room named Study, the complete bookmark is `http://flightdeck.local:8440/study`.

| Path | What it opens |
| --- | --- |
| `/` | The Deck with all your rooms |
| `/now` | A display that follows playback |
| `/study` | A display for Study. Substitute your own room name. |
| `/phone/study` | A phone remote for Study |
| `/setup` | TV setup instructions |
| `/secure` | Optional local HTTPS setup |

Keep FlightDeck on your home network. Anyone who can open its pages can control your Roon zones.

## Source and feedback

The screenshots and installation guide describe the **0.9.14 Docker release**. The source on this branch is an earlier development snapshot. Building it locally gives you that older interface.

[Report a problem](https://github.com/LINVALE/FlightDeck/issues) with your FlightDeck version, browser, device and steps to reproduce it. Please remove private details from any screenshots or logs.

## Licence

FlightDeck is free for home use. See the [Functional Source License 1.1 with MIT Future License](LICENSE) for the terms. Copyright © 2026 Peter Richardson.

Donations are optional. They support development and carry no entitlement to support, features or priority. Bug reports and hardware observations are welcome. We’re currently keeping code contributions closed.

See the [third-party notices](THIRD-PARTY-NOTICES.md) for the Lucide icons. The Roon API packages are licensed under Apache 2.0.

FlightDeck is independent of Roon Labs and has no affiliation or certification from Roon Labs.
