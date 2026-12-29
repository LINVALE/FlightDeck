# Third-party notices

These notices cover FlightDeck Home 0.10.0. Paths refer to files in the application or its build, not to files in this repository. FlightDeck serves the icons locally. Optional metadata, artwork and lyrics features can contact their configured providers.

## Lucide — ISC

Used for the genre and category icons in the browse lists.
https://lucide.dev · https://github.com/lucide-icons/lucide

ISC License

Copyright (c) 2026 Lucide Icons and Contributors

Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted, provided that the above
copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

---

The following Lucide icons are derived from the Feather project:

airplay, alert-circle, alert-octagon, alert-triangle, aperture, arrow-down-circle, arrow-down-left, arrow-down-right, arrow-down, arrow-left-circle, arrow-left, arrow-right-circle, arrow-right, arrow-up-circle, arrow-up-left, arrow-up-right, arrow-up, at-sign, calendar, cast, check, chevron-down, chevron-left, chevron-right, chevron-up, chevrons-down, chevrons-left, chevrons-right, chevrons-up, circle, clipboard, clock, code, columns, command, compass, corner-down-left, corner-down-right, corner-left-down, corner-left-up, corner-right-down, corner-right-up, corner-up-left, corner-up-right, crosshair, database, divide-circle, divide-square, dollar-sign, download, external-link, feather, frown, hash, headphones, help-circle, info, italic, key, layout, life-buoy, link-2, link, loader, lock, log-in, log-out, maximize, meh, minimize, minimize-2, minus-circle, minus-square, minus, monitor, moon, more-horizontal, more-vertical, move, music, navigation-2, navigation, octagon, pause-circle, percent, plus-circle, plus-square, plus, power, radio, rss, search, server, share, shopping-bag, sidebar, smartphone, smile, square, table-2, tablet, target, terminal, trash-2, trash, triangle, tv, type, upload, x-circle, x-octagon, x-square, x, zoom-in, zoom-out

The MIT License (MIT) (for the icons listed above)

Copyright (c) 2013-present Cole Bemis

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Roon internal-protocol client — MIT (Arthur Soares)

Used by Deep Roon (`src/deep/`, off unless switched on in Roon › Settings › Extensions › FlightDeck) to read reviews,
biographies and credits, and to set hearts and add albums to the library.

`src/deep/intern/` is the client from Arthur Soares'
[roon-api-reverse-engineering](https://github.com/arthursoares/roon-api-reverse-engineering), commit `8b67208`, as bundled
in deep-roon-mcp (below). Its MIT licence is `src/deep/intern/LICENSE` and travels with those files; the provenance and
FlightDeck's mechanical changes are in `src/deep/intern/README.md`.

Roon Labs neither makes, endorses nor supports this protocol or this client.

## Deep Roon MCP — Apache-2.0 (René Bouwmeester)

`src/deep/graph.ts`, `src/deep/session.ts` and `src/deep/roon.ts` are written after
[deep-roon-mcp](https://github.com/renebouwmeester/deep-roon-mcp) commit `aeea5e9` (its `src/roon/graph.ts`,
`src/core/session.ts`, `src/roon/library.ts`, `zones.ts` and `more.ts`): the method names, argument shapes and
measured behaviours of the internal protocol are René's. Changed for FlightDeck: cut to what the Face shows, rewritten
around FlightDeck's opt-in switch and session. The Apache License 2.0 is `src/deep/LICENSE-deep-roon-mcp`. Its NOTICE:

> Deep Roon MCP
> Copyright 2026 René Bouwmeester
> This product is licensed under the Apache License, Version 2.0. It includes the core of roon-api-reverse-engineering
> by Arthur Soares (MIT License). Deep Roon MCP is not made, endorsed or supported by Roon Labs.


## Caddy — Apache License 2.0

Optional local HTTPS uses the unmodified Caddy server, https://github.com/caddyserver/caddy.
Docker images include the official binary. Native Linux installations download it
only through the optional installer. Its license is in the Docker image
at /app/notices/CADDY-LICENSE.txt.

## Tabler Icons — MIT

The room and fixed-group marks (assets/marks.json, drawn by assets/marks.js) include Tabler Icons, outline set, version 3.31.
Supplemental drawings in assets/marks-custom.json are original FlightDeck artwork under the project license. Nothing is fetched from
Tabler's or anyone's server; the paths travel with FlightDeck.

MIT License

Copyright (c) 2020-2024 Paweł Kuna

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and
to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of
the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO
THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF
CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
IN THE SOFTWARE.

Qobuz genre/shelf reads in `src/deep/qobuz.ts` also reuse the read-only method shapes from René Bouwmeester’s `deep-roon-mcp` `src/roon/library.ts` (Git blob `47e092fd3e975942c4140d7131e9ddfd322f341d`) and `src/roon/graph.ts` (`b80659c953561aff2f767250b14ad8ac9060513b`), under the same Apache-2.0 licence. Changed for FlightDeck.

Native album Focus fields in `src/deep/library-focus.ts` also follow `deep-roon-mcp` `src/roon/focus.ts` (`13b0dafb1c1d913cdd0f50cf3b4f757721af761e`). Changed for FlightDeck.

Live Radio directory reads in `src/deep/radio.ts` also reuse the read-only method shapes from René Bouwmeester’s `deep-roon-mcp` `src/roon/radio.ts` at commit `c5abf1dc6c79674458962bbeba9bc89fe3318a97` (Git blob `27c9c9706be6acd2103f036da5e7c6e8f19e061b`), under the same Apache-2.0 licence. Changed for FlightDeck.

### Live Radio playback

`src/deep/play-radio.ts` uses `Radio.GetChannel` and `Transport.PlayChannel` method shapes from
René Bouwmeester's [deep-roon-mcp radio.ts](https://github.com/renebouwmeester/deep-roon-mcp/blob/c5abf1dc6c79674458962bbeba9bc89fe3318a97/src/roon/radio.ts),
commit `c5abf1dc6c79674458962bbeba9bc89fe3318a97`, under Apache-2.0. Changed for FlightDeck. The license and NOTICE above apply.

Daily Mix reads in `src/deep/daily-mixes.ts` follow the read-only GetMixes and Mix.GetItems method shapes from René Bouwmeester’s [deep-roon-mcp home.ts](https://github.com/renebouwmeester/deep-roon-mcp/blob/ef85c65a01f9fceea5a46390a05dbc735136ce48/src/roon/home.ts), under the same Apache-2.0 licence. Changed for FlightDeck.

## Player family marks

The Roon wordmark paths are from the public header of https://roon.app/en/,
retrieved 13 November 2026. Roon is a trademark of its owner; the mark identifies
Roon / RAAT player families and does not imply endorsement.

Sonos, AirPlay Audio and Google Cast paths are vendored from Simple Icons v16,
https://github.com/simple-icons/simple-icons (CC0-1.0). Respective brands remain
their owners' trademarks. Paths retain their shapes; local rendering uses the
current toolbar text color. Sonos uses a tighter viewBox around its wordmark.
No runtime downloads are required.

HEOS and Eversolo are trademarks of their owners. Naming them describes compatibility and does not imply endorsement.

The RHEOS toolbar mark adapts the RHEOS companion logo to a circular outline containing five rising bars.
