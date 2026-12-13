# seestaralign

Three-point polar alignment for a ZWO Seestar (S30, S30 Pro, S50, S50 Pro) on a wedge in
EQ mode. It works like NINA's TPPA, but you don't need Windows or a laptop at the scope:
run it on a Raspberry Pi, a home server or a container, and open it on your phone.

It drives the Seestar over ASCOM Alpaca and plate-solves with ASTAP. The app is a single
Go binary with the web UI built in.

Website: <https://seestaralign.hawawa.org>

![Adjusting: 3′24″ of total error left, with arrows for the altitude and azimuth knobs](docs/img/align-adjusting.png)

## How it works

1. It takes a frame and plate-solves it.
2. It turns only the RA axis by 15–20°, takes and solves another frame, then turns RA and
   solves once more.
3. The three positions lie on a circle around the mount's real RA axis. The angle between
   that axis and the celestial pole is your polar error, split into altitude and azimuth.
4. It keeps taking frames while you turn the knobs. Each new frame is compared with
   point 3, with the sidereal rotation since then accounted for, so the reading stays
   correct while the mount tracks and errors don't add up from frame to frame.

The coordinate math is tested against astropy, and the test suite runs whole simulated
alignments in both hemispheres.

## What you need

- A Seestar in EQ mode on a wedge, roughly polar-aligned with the Seestar app.
- Alpaca turned on in the Seestar app (on recent firmware: *Me → Device Management →
  Assistive Features → Alpaca*). The Seestar's own Alpaca server is on port 32323.
  `seestar_alp` won't work: it has no camera device and its MoveAxis doesn't turn RA.
- The Seestar on your home Wi-Fi (station mode), so the machine running seestaralign can
  reach it.
- Something to run seestaralign on, on the same network. The Docker image includes ASTAP
  and a star database. If you run the binary instead, install ASTAP yourself (see below).

## Install

### Docker

The image has the app, the headless `astap_cli` and the `d50` star database. It's built
for `linux/amd64` and `linux/arm64` (Raspberry Pi 4/5 with a 64-bit OS).

```yaml
# compose.yaml
services:
  seestaralign:
    image: ghcr.io/hawawa4/seestaralign:latest
    container_name: seestaralign
    # Needed for seestar.local (mDNS) and Alpaca discovery (UDP broadcast).
    network_mode: host
    command: ["-listen", ":8080"]
    volumes:
      - seestaralign-data:/data     # settings.json
    restart: unless-stopped

volumes:
  seestaralign-data:
```

```sh
docker compose up -d                            # then open http://<host>:8080
docker compose pull && docker compose up -d     # update
```

Or without compose:

```sh
docker run -d --name seestaralign --network host \
  -v seestaralign-data:/data --restart unless-stopped \
  ghcr.io/hawawa4/seestaralign:latest
```

Use host networking. With `-p 8080:8080` the app still runs, but it can't find the
Seestar by itself, so you have to type its IP address.

| Tag | What it is |
|---|---|
| `latest` | newest release or `main` |
| `main` | newest commit on `main` |
| `1.2.3`, `1.2`, `1` | releases |
| `sha-abc1234` | a specific commit |

### Binary

Build it (see [Building](#building)), then:

```sh
seestaralign -listen :8080
```

| Flag | Default | |
|---|---|---|
| `-listen` | `:8080` | HTTP listen address |
| `-config` | `$SEESTARALIGN_CONFIG`, else `$STATE_DIRECTORY/settings.json`, else your user config dir | settings file |
| `-workdir` | `$TMPDIR/seestaralign` | where `frame.fits` is written for ASTAP |

You also need ASTAP's command-line build and a star database, both from
<https://www.hnsky.org/astap.htm>:

- `astap_command-line_version_Linux_amd64.zip` (or `_aarch64`): unzip `astap_cli` into
  `/opt/astap/`.
- `d50_star_database.deb`: `sudo dpkg -i d50_star_database.deb`.

The app looks for `astap_cli` on `$PATH`, then in `/opt/astap/` and `/usr/local/bin/`, and
for star databases in `/opt/astap/`, `/usr/share/astap/data/` or next to the binary. Both
can be set in Settings → Plate solving. The GUI `astap` build needs a display and won't
work headless.

### systemd

[`deploy/seestaralign.service`](deploy/seestaralign.service) runs it as a sandboxed
service with its settings in `/var/lib/seestaralign/`:

```sh
just linux-arm64      # or linux-amd64
scp bin/seestaralign-linux-arm64 root@pi:/usr/local/bin/seestaralign
scp deploy/seestaralign.service root@pi:/etc/systemd/system/
ssh root@pi 'systemctl daemon-reload && systemctl enable --now seestaralign'
```

In an LXC container, give it a bridged NIC on the Seestar's network. The app resolves
`seestar.local` itself, so it doesn't need avahi.

Keep the host's clock synced. One second of clock error is 15″ of sky rotation.

## Using it

### Connect

The default address is `seestar.local`. Type an IP over it if that doesn't resolve, or
press *Scan network*. Port *auto* tries Alpaca discovery first, then 32323. Camera, mount
and site come from the Seestar.

![Connect tab with the Seestar S50 Pro's camera, mount and site](docs/img/connect.png)

The S30 and S50 have the same sensor size, and so do the two Pro models, so the detected
model can be wrong. If a plate solve only matches another model's image scale, the app
switches to that model by itself. You can also pick the model by hand.

The Seestar has no real-time clock. If its clock is more than 5 s off when you connect, the
app sets it from the host's clock.

### Pick a starting position

Point the scope near the meridian, 30–60° up, away from the pole and the zenith, with room
for two RA moves in the move direction (east by default).

You can also have the app slew there at the start of every run: in Settings, turn on
*Slew here first* and drag the point on the sky dome, or type Alt/Az or RA/Dec.

![Settings: starting position on the sky dome, capture and movement, display](docs/img/settings.png)

### Run

The Align tab checks that everything is ready before you start.

![Align tab before a run: checklist and the last frame](docs/img/align-ready.png)

Press *Start alignment*. After the three points it shows the error and keeps updating it
with every frame. Turn the knobs in the direction of the arrows, which assume you're
standing behind the scope facing the pole. The bullseye shows where the axis is relative
to the pole, and the graph shows the error going down.

Below 1′ the card says so:

![Total error 30″, within 1′](docs/img/align-aligned.png)

Late in the adjustment you may need a small azimuth correction after changing altitude.
That's expected: when the axis is off the meridian, the wedge's altitude pivot also
moves it a little in azimuth.

### On a phone

The default theme is red only, to keep your eyes dark-adapted. Settings → Display has a
dimmer that goes below your screen's lowest brightness. There's also a dark theme. While
a run is going the screen stays on, where the browser allows it (it needs `localhost` or
https).

<p>
  <img src="docs/img/phone-adjusting.png" width="300" alt="Night theme on a phone">
  <img src="docs/img/phone-dark.png" width="300" alt="Dark theme on a phone">
</p>

### Log

Everything the app does goes to the Log tab: connection, slews, each point, each result.
*Copy* puts it on the clipboard, for a bug report.

![Log tab](docs/img/log.png)

## Accuracy

The noise in the three-point fit falls with the square of the distance moved. With about
1.4″ of plate-solve noise:

| Move per step | Typical axis error |
|---|---|
| 10° (NINA's default) | ~1′ |
| 15° | ~0.5′ |
| 20° (default) | ~0.3′ |
| 30° | ~0.13′ |

Other settings:

| Setting | Default | |
|---|---|---|
| Exposure | 3 s | shorter works if ASTAP still finds enough stars; 1 s is fine on an S50 Pro |
| Direction | east | flip it if the scope would hit something |
| Refraction | on | aligns to the refracted pole, like NINA |

## Safety

- The mount is told to stop after every move, after an error, on Stop and on shutdown.
- If Dec changes by more than 1° during an RA move, the run stops. That means the mount
  isn't moving on RA alone, usually because it isn't in EQ mode.
- If RA hasn't changed 6 s after a move starts, the run stops.
- While you adjust, a warning appears if the field is poorly placed to tell the two knobs
  apart (near due east or west, or the zenith), or if the field jumps further than turning
  the knobs could explain.

## Building

You need Go 1.26.3 or newer and Node.js 22.12 or newer. Node is only used to build the UI
(TypeScript, Preact, Vite); the Go side uses only the standard library and no cgo.

```sh
just build          # bin/seestaralign
just linux-amd64    # bin/seestaralign-linux-amd64
just linux-arm64    # bin/seestaralign-linux-arm64
just test           # UI type-check and tests, go vet, Go tests (~30 s)
just dev            # UI with hot reload on :5173, API on :8080, settings in .dev/
```

Without [just](https://github.com/casey/just):

```sh
(cd web && npm ci && npm run build)     # writes internal/web/dist
CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bin/seestaralign ./cmd/seestaralign
```

A plain `go build` without the UI step still compiles, but the binary then serves a "no
web UI built in" page.

To build the Docker image yourself, run `docker compose up -d --build` with the
[`compose.yaml`](compose.yaml) in this repo. `--build-arg ASTAP_DB=` picks the star
database: `d50` (default, ~860 MB), `d80` (~1.25 GB), `d05` (~97 MB, too sparse for
reliable S50 solves) or `none` (mount your own at `/opt/astap`).

None of the tests need a Seestar or ASTAP: the mount is simulated and ASTAP is faked.

| Path | |
|---|---|
| `internal/astro` | coordinate math |
| `internal/polar` | axis fit and adjustment tracker |
| `internal/alpaca` | Alpaca client, discovery, mDNS |
| `internal/solver` | ASTAP wrapper |
| `internal/session` | the alignment routine and the state the UI shows |
| `internal/web` | HTTP and SSE server, embeds the built UI |
| `web/` | the UI |
| `landingpage/` | the website (Astro), shares its screenshots with this README |
