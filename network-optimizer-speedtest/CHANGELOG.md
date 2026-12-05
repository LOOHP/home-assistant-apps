## 2.12.0-preview16

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-16):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Sixteenth preview of v2.12.0. See the [v2.12.0-preview15 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview15) for what came before.

New this time: Wi-Fi Clients you haven't placed on the 3D map sit where their signal puts them, and a link you've fixed stops holding down your LAN Health Score much sooner.

## Monitoring

### 3D LAN Flow Map

- **Wi-Fi Clients placed by their signal** - with walls drawn on the Signal Map, a Wi-Fi Client you haven't placed sits as far from its Access Point as its signal on its band puts it, and glides nearer or farther as that signal changes, live and in playback.
- **Partial crawl spaces and walk-out basements** - the part of a basement whose outline walls hang from the ceiling is drawn as a crawl space with the ground around the building following its slope, and a door at floor level in a basement's outline brings the ground down to it.
- **Rooms past the floor below stand on framing** - a room more than 2 ft past the floor under it sits on posts and footings like a deck instead of over open ground, and a ground-floor concrete patio is filled down to the ground.
- Also fixed: Client glows turning to dark shadows farther from the camera; a wall-mounted Access Point near a corner turning to face the side wall; the **Overlays** panel cut off on a phone; and trusses missing over the rooms where a wing joins the main roof.

### LAN Health

- **A fixed link recovers sooner** - **Link Flapping** and **Link Errors** now fade from the LAN Health Score once a link has been quiet for 12 hours, instead of holding it down for two days, and after 24 quiet hours the Finding drops to Info and reads "Dropped after the ... change, but none since ...".
- **Every Change Control change on a link** - a link's **Next Steps** and **Timeline** now show each change to the ports at either end, not only one that explained a drop, so a fix that caused no relink shows too.

## Wi-Fi Optimizer

### Signal Map

- **Fix: an outdoor Access Point on its omni antenna modeled as directional** - on newer Access Point firmware, its coverage on the Signal Map and the 3D map used the directional antenna.
- Also fixed: a wall's height set to **from ceiling** going back to **from floor**.

## Licensing

- **Fix: "That key does not look right - check for typos" on a valid license key** - a key pasted from an email or chat could carry invisible characters.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview15

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-15):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Fifteenth preview of v2.12.0. See the [v2.12.0-preview14 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview14) for what came before.

New this time: the Signal Map's Wi-Fi heatmap painted across the 3D map's buildings, floor plans that line up with your walls on their own, and a **Data Retention** setting for Security Audit reports.

## Monitoring

### 3D LAN Flow Map

- **Wi-Fi heatmap in 3D** - turn on **Wi-Fi heatmap** in **Overlays** to paint the Signal Map's coverage on your walls, floors, ceilings, and the ground, per band, with each Wi-Fi Client glowing in the color of its own signal.
- Also fixed: Client labels hidden behind cabinets, stairs, railings, and door frames; a **Concrete Slab** floor drawn as planks; some buildings' roofs ignoring their **Roof** setting; and W, S, and the scroll wheel doing nothing in Map mode while looking straight down.

### LAN Health

- **Fix: Edge Port on a Fabric Link on an Access Point's port** - it suggested STP Infrastructure there, which makes the Switch port flap when a mesh link behind the Access Point changes. **Infrastructure Mode on a Mesh Parent** now flags that setting once the port is flapping.

### ISP Health

- **Fix: long episodes blamed on your access network** - over a multi-hour episode, a probe or two lost at the ISP's first hop was enough for "it is the access network, not a path", even with that hop's loss and RTT flat.

## Wi-Fi Optimizer

### Signal Map

- **Floor plans that land on your walls** - an uploaded floor plan lines up by its own outline, not its margins, title block, or legend, even when it's drawn reversed, roughly outlined, or a faint scan. **Fit to Building** reruns it on a plan you've already placed.
- **Positioning like a photo editor** - a corner handle scales the plan with the opposite corner pinned and an edge stretches one side, the outline snaps to your walls as you drag, and **Mirror** flips a plan printed reversed.
- **A truer heatmap** - on an Access Point's own floor the heatmap now counts its mounting height and the angle down to you, and a door or window counts only where the signal passes through it.
- Also fixed: an Access Point placed above your drawn floors weakening the whole heatmap below it, outdoors included.

## Security Audit

- **Data Retention** - every audit's findings and PDF report used to be kept forever; now they're cleared after 90 days (the latest audit always keeps its own), adjustable from 30 days to 1 year in **Settings - Security & Alerts - Security Audit**. **If you want to keep findings or PDFs older than 90 days, raise Data Retention before your next audit runs.**

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview14

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-14):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Fourteenth preview of v2.12.0. See the [v2.12.0-preview13 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview13) for what came before.

New this time: decks, porches, and balconies on the 3D map, buildings with real roofs, ceilings, and heights standing on terrain, and walls on the Signal Map that line up with the walls around them as you draw.

## Monitoring

### 3D LAN Flow Map

- **Decks, porches, and balconies** - a guardrail run drawn out from a building on the Signal Map is a deck on the 3D map, framed on posts and footings, with a gate where you draw a door in its railing and stairs that land on the deck below. Its popup sets **Roof** (Lean-to, Gable, Metal Cover, or None), **Floor**, and **Vertical Offset**.
- **Roofs, ceilings, and the ground** - houses get trusses, soffits, gutters, and downspouts, finished rooms get ceilings, and walls draw at true height (8 ft ceilings unless a floor has its own). The ground slopes to meet each building, and a crawl space has a dirt floor.
- **Sonos speakers draw as Wi-Fi** - several Sonos speakers behind one Switch port draw as Wi-Fi links from that port, the way their own mesh reaches them.
- **Map mode walks instead of zooming** - W/S and the scroll wheel move you forward and back across the ground, Q/E or the new up and down buttons above the legend raise and lower the camera (so a phone can too), and a turn swings round a fixed point just ahead of you. In Orbit, a mouse drag turns the view about half as far as before.
- **Fix: tooltips popping up while you rotate or pan** (both maps) - a Device's or link's tooltip opened as the map moved under the pointer.
- Also fixed: smart thermostats drawn far too big; tooltips and menus running off the map's edge; a moved Device's cable staying at its old spot until a reload; and the browser's menu opening after a right-drag ended outside the map.

### ISP Health

- **Fix: cellular signal scored too harshly** - the **Cellular** factor took a modem's Signal Quality 1:1, so one that **Cellular Stats** calls excellent lost up to 20 points.

## Change Control

- **Fix: every object marked as edited after Upload YAML** - in the **Edit** tab, a downloaded file you uploaded showed change bars beside every object, in collections you hadn't touched too.

## Wi-Fi Optimizer

### Signal Map

- **Walls that line up** - while you draw, a line's end catches square across from a nearby wall's corner, so a room's opposite walls come out equal, and a deck's railing stops flush with the line of the building's far wall. A door catches on standard widths.
- **Shift selects walls while you draw** - between shapes, Shift+click a wall or Shift+drag a box to select without leaving **Draw Layout**, and **Select walls** pauses the heatmap as drawing does.
- **Doors that fit their wall** - a door in a half wall or a crawl space wall takes that wall's height, and a door in a railing is a gate at railing height. The new **Deck Gate** style draws it as an open picket gate.
- **Open to Below** - a railing across a floor (a loft, a balcony over a great room) leaves the side no door leads into open to the floor below, on the 3D map and in the heatmap. A railing's **Open to Below** setting picks the side when Auto guesses wrong.
- **A building's Elevation** - raise or lower a building against the rest of the Site, with its Devices, on the 3D map and in the heatmap. Floors with no height of their own now stack 9 ft apart.
- **Fix: no floor button for an AP above your drawn floors** - an AP placed on a floor no building has (a 2nd-floor AP over a one-floor plan) couldn't be shown on its floor or moved.
- Also fixed: the underlay image getting stuck selected while you draw walls; a floor's underlay image not showing on a Site other than your browser's default; and a floor outline drawn as separate walls not counting as its outline.

## Security Audit

- **Fix: false "DNS: DoH Bypass Not Blocked" for a Network List from a URL** - on a DoH block Firewall Policy aimed at a Network List that UniFi Network fetches from a URL (Hagezi's DoH IP list, for one). **Fix it for me** and Live Traffic read those lists now too (#1455, thanks @matt-boris for the report).

## Alerts & Schedule

- **Fix: a newly tracked WAN's data usage fields stayed hidden** - turning on **Track data usage** for a WAN while another WAN had unsaved edits showed an empty card until you left the page.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview13

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-13):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Thirteenth preview of v2.12.0. See the [v2.12.0-preview12 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview12) for what came before.

New this time: realistic buildings on the 3D map (doors, windows, stairs, cabinets, and patios or carports under their own roof), and data usage on the Dashboard's Cellular Stats card. Fixes: LAN Health now accounts for Device reboots, the 3D map behaves on a Site with no floor plans and on an iPhone, and Restore works on macOS.

## Monitoring

### LAN Health

- **Fix: Link Flapping after a Device rebooted** - LAN Health missed every reboot, so a Switch that lost power left **Link Flapping** on its links. Reboots now explain those drops, on Devices with no SSH (Flex, Ultra, LR, and power Devices) too, and the last 14 days recompute after the upgrade.
- **Fix: an aborted Firmware Rollout Plan explained every later drop** - a step the aborted Plan left open kept explaining drops on that Device's links as a Firmware Rollout.
- **Fix: mesh uplink drops explained as "Manual link reset"** (AP Telemetry) - on an Access Point running the AP Agent, a mesh uplink's drops went under **Explained** and stayed out of its Findings. Only a **Re-pair Uplink** press explains them now, and stored hours recompute after the upgrade.

### 3D LAN Flow Map

- **Realistic buildings** - doors, windows, and garage doors are real frames, glass, and hardware (bifolds on a closet, shed doors on a shed), and walls get relief and a color per side. On a slower device, turn **High detail** off in **Overlays**.
- **More to draw on the Signal Map** - half walls, guardrails, stairs, cabinets and countertops, and patios, carports, or sunrooms with posts and a roof, all built on the 3D map. An InnerSpace scan brings its cabinets with it.
- **Fix: cables dropping far below the map on a Site with no floor plans** - with no walls on the Signal Map and no placed Devices, preview12 routed cables deep under the lower tier. A Site like that draws straight links again.
- **Fix: the 3D map reloading the page on an iPhone** - on load or on Fullscreen, the page went blank and reloaded. The map uses far less graphics memory on touch devices now, so that should stop.
- Also fixed: a cable dimmed along its whole length when only part of it ran behind a wall; exterior siding drawn on the inside of some buildings; a long link's throughput pill shrinking too small to read when zoomed out; and no way to clear **Search by name or MAC** on a phone but deleting the text (both maps).

### ISP Health

- **Fix: a transit network marked down after a brief outage** - a short outage, or a failover to a backup WAN, could leave a transit network in **Networks on Your Path** graded on jitter that wasn't real, for an hour or more.

## Dashboard - Cellular Stats (5G / LTE)

- **Data Usage** - with **Track data usage** on (Alerts & Schedule - **Data Usage**) for the WAN a UniFi cellular modem carries, the card shows cap used, days remaining, and the billing cycle beside the signal readings. A third-party modem's card doesn't get it.

## Wi-Fi Optimizer

### Signal Map

- **Half walls and stairs in the heatmap** - a half wall or guardrail weakens a signal only where the signal passes through it, and a stair's opening lets it through to the floor above.
- **Fix: the first click in the editor did nothing** - after the editor loaded, the first wall, AP, or anything else you clicked needed a second click.
- **Fix: Undo Wall removed the wrong wall after an edit** - after a change such as moving a window, it could delete a different wall, a building's whole outline included. It now undoes your last wall change.

### Fixes

- **Fix: an MLO mesh uplink left on one link** - **Re-pair Uplink** answered "Already on the best parent" for a mesh Access Point running on only one of its MLO links. It now brings the missing link back, and says so if one is still down.
- **Fix: Co-Channel Interference reported on a mesh pair** - a mesh Access Point and its parent were flagged when a third Access Point overlapped their channel from too far away to interfere, as placed on the Signal Map.

## Fixes

- **Fix: Restore failed on macOS** (native installs) - **Restore** in **Settings - Application - Data Management** stopped with "Import failed: The process cannot access the file", and the app's saves failed until it restarted.
- **Fix: saves failing on your other Sites after a restore** (Multi-Site) - a **Restore** left every Site but the default one failing background saves intermittently. The first start after upgrading repairs it.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview12

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-12):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Twelfth preview of v2.12.0. See the [v2.12.0-preview11 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview11) for what came before.

The 3D map: it moves like a map, cables run the way your network is actually cabled, walls cut away on your side, and the buildings render with light and shadow.

## Monitoring

### 3D LAN Flow Map

- **The 3D map moves like a map** - drag to slide across your Site, pinch or scroll to zoom toward where you point, and turn and tilt with two fingers or a right-drag. Pick **Orbit** under **Mode** in the Controls panel to drag-rotate as before.
- **Wired links run like real cabling** - with floor plans on the Signal Map, cables run along the walls, under the floor or over the ceiling, underground between buildings, and as one bundle to Devices that sit together.
- **Walls cut away on your side** - the walls between you and the rooms fade nearly away, the roof too when you look down from above, and follow you round as you turn the map.
- **A rendered scene** - soft sun shadows, overhead light in every room, floors to match the building (planks, concrete in a garage or basement, OSB in a shed), and a see-through ground.
- **Links that look like what they are** - a cable's thickness follows its speed, Wi-Fi, mesh, cellular, fixed wireless, and satellite links draw lighter and see-through, and ISPs sit by how they reach you, never inside a building.
- **Reposition ISP and Reset Position** - right-click an ISP to move it like a Device; **Reset Position** hands any Device or ISP you've placed back to the automatic layout.
- Also fixed: the 3D map coming back at an older view, or the overview, instead of the one you left it at; Back after **Run Upstream Discovery** skipping past Live View; Esc in a map's search box leaving fullscreen instead of clearing it; the map going blank while it redraws after **Hide Device**; a server sharing its port with its VMs showing only its WAN traffic after **Hide Group**; and a streaming stick drawn as a wall-mounted TV.

## Fixes

- **Fix: Back Up failed on Windows installs** (#1448, thanks @SamanthaFFM) - **Full Export** and **Settings Only** in **Settings - Application - Data Management** showed "Export failed: the server answered 500".

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview11

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-11):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Eleventh preview of v2.12.0. See the [v2.12.0-preview10 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview10) for what came before.

Upstream Path Discovery and Change Control: a transit Target whose route moves off your path is paused until it comes back, automatic runs stop overriding your pauses, and Compare shows what a created or removed object is.

## Monitoring

### Upstream Path Discovery

- **A Target that leaves your path is paused** - when a transit router's route moves onto a longer path while its network stays on yours, discovery pauses that Target once several runs agree, adds the router's interface that's still on the path, and resumes the Target when it comes back.
- **Who paused a Target, and what Save will change** - a paused Target in **Latency Targets** shows who paused it, when, and why, and the discovery review opens with **Pending Changes**, listing every Target Save will add, pause, or resume.
- **Pause an Internet host on every WAN** - on a Multi-WAN Site, pausing or resuming an Internet host like Apple or AWS in **Latency Targets** asks **All WANs** or **This WAN only** when another WAN monitors it too.
- **Fix: Upstream Path Discovery overrode pauses** - on a Multi-WAN Site, an automatic run on a WAN other than the primary paused a Target on one run's verdict, or because the same host was paused on another WAN, and never resumed it; on any Site, the next run turned a fallback Target you had paused back on.
- Also fixed: the "Upstream discovery results are ready" banner opening a review with nothing in it after a restart; a transit Target saved after a UDP traceroute paused by Save when a later run found it by ICMP; and a network whose routers were all off your path bringing the banner back after every run.

## Client Performance

- **Fix: the wrong link speed after renaming a port** - on a Switch with SNMP off, a Client on a renamed port could show the link speed of whatever was plugged in before, while the maps showed the real one.

## Change Control

- **Created and removed objects show what they are** - on **Compare** and **Drift from Baseline**, a new or deleted object lists its key fields (a Firewall Policy's action, source, and destination) instead of just "New object".
- **Fix: Compare's YAML view redrew a large section whole** - on a Site with more than a few dozen Firewall Policies, one new Policy showed every Policy as removed and re-added.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview10

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-10):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Tenth preview of v2.12.0. See the [v2.12.0-preview9 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview9) for what came before.

SFP modules and Site Health: LAN Health shows the module at each end of a link, copper SFPs stop drawing an Optics warning, SFP Alerts follow the **Monitor** setting, and Site Health's top issue names what is costing points right now.

## Monitoring

### LAN Health

- **SFP modules on a link** - **Both Ends** shows each end's module, its receive power and temperature, and a link to **SFP Stats**. On SFP Stats, a module on a LAN Health link opens that link's page.
- **Fix: an Optics warning on a copper SFP** - a 10GBASE-T module that reports optics readings anyway drew an **Optics** Finding with fiber-cleaning advice.
- Also: **Links** rows carry each end's Device or Client icon, and an access port's own name shows beside its Clients.
- Also fixed: a speed test that went out and back through the same Switch listing twice on its links, and counting twice in their average.

### SFP Stats

- **Fix: SFP Alerts from a module you don't monitor** - a module you never pressed **Monitor** on in **Optical (SFP / ONT)**, like a 10GBASE-T copper module that runs hot by design, still raised **SFP: Temperature High** Alerts. **To keep temperature Alerts on a standard module, press Monitor on it** (PON and AE modules are monitored already).
- Also fixed: a LAN Health link Alert marked on the charts of every module on that Device, not only the module on that link.

## Site Health

- **The top issue explains the score beside it** - when a Site's current hour falls well below its day, the **Sites** panel and the **Sites** page name what is costing points right now ("Now: Internet: loss 2.22% for 5 min under load (ISP), 7 health points"), instead of a small issue that ran all day.
- **Latency costs points only once you'd feel it** - a rise of a few milliseconds over a fiber WAN's normal no longer costs points, and the allowance widens for Starlink and cellular. Recent scores recompute after the upgrade.
- **Fix: Site Health ignoring Internet loss the LAN saw too** - when your own UniFi Devices lost packets along with the Internet targets, it cost no points; it now reads "(LAN loss too)" under Internet.

## Client Performance

- **Why a phone reads No reply** - on **Network Path**, the live ping's tooltip says an iPhone or iPad answers only while unlocked, and an Android phone can skip pings while asleep.

## Fixes

- **Fix: a WAN address held for a minute stayed in Trusted Sources for a week** - a WAN that briefly reported a public address while reconnecting (a Starlink WAN did) kept it trusted for 7 days.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview9

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7-9):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Ninth preview of v2.12.0. See the [v2.12.0-preview8 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview8) for what came before.

This one is mostly fixes from the field: LAN Health scoring that hit Site Health too hard, Teleport and Tailscale speed tests, the wrong ISP on a CGNAT WAN, Firmware Rollout's hourly empty rollout, and charts that read "No data" while they load.

## Monitoring

- **Fix: charts reading "No data in this time range" while a tab loads** - on Network Performance, Device Stats, and the SFP, ONT, CM, Cellular, and Starlink Stats tabs, worst on a slower server.
- Also fixed: **Clear filter** briefly leaving the **Statistics** table on one device.

### LAN Health

- **Fix: Site Health down for two days after one small error burst** - a few receive errors on one link cost it about 7 points for 48 hours.
- **Fix: Unhealthy Since reaching back to an unrelated earlier fault** - one a day or more before, with nothing wrong in between.
- **An end client that keeps restarting** - a PC that crashes and power-cycles reads "restarted N times", costs little, and opens no Alert, unless errors or a slower link come with it.
- **Mesh links to one device** - a mesh backhaul flaps at 6 re-associations instead of 3, and one to a lone device or Device Bridge reads Info with no Alert.
- **Fix: Link Speed Degraded after you put a different device on a port** - the new device was judged against the old one's speed.
- **Rare link errors point at the device** - under 1 per million packets, **Link Errors** says a firmware, switching, or attached-device fault is likelier than the cable, and costs Site Health a little, fading over two days.
- Also: a leaf link weighs its own clients and wired clients count once in the score; the Exclusion card names each device and the port profile (**This link** on a mesh link); a link no speed test crossed links the test that would; a new speed test shows on its links at once; and Tailscale, Teleport, VPN, and WAN tests no longer count against LAN links. **Score History** recomputes its 14 days over the first few hours.

### ISP Health

- **Fix: the wrong ISP on a WAN behind CGNAT** (thanks @micallan17 for the report) - when the ISP announces none of its own first-mile routers, the WAN globe, ISP Health, and Path Map named its transit provider instead of the ISP UniFi Network shows.
- **Fix: IX Peering included destinations reached through transit** - and a transit network's **Carries N of M internet targets** undercounted.

## Client Speed Test

- **Teleport Clients by name** - results from a Teleport Client carry the Teleport icon and the name UniFi Network gives it, or its IP, on **Client Speed Test**, **LAN Speed Test**, **Client WAN Test**, the Dashboard, and the trace.
- **Fix: Tailscale and Teleport results named after the Gateway** (since v2.11.5) - on Client Speed Test, LAN Speed Test, Client WAN Test, and the Dashboard.
- **Fix: "Path analysis unavailable" on Client WAN Test** - for a Teleport Client.
- Also: a Tailscale Client's Client WAN Test says "WAN speed test traces unavailable for Tailscale clients." instead of a red error.

## Client Performance

- **Client WAN Test results for VPN Clients** - a Tailscale, Teleport, or VPN Client's **Speed** tab lists its Client WAN Test results too.
- Also: tailnet devices carry the Tailscale icon in the client selector.

## Dashboard

### Device Status

- **Fix: restarting a Device could still raise "is offline" for its monitoring target** - or for a local Custom target on the Site.

## Firmware Rollout

- **Fix: Firmware Rollout Scheduled, then Cancelled, every hour** (#1441, thanks @Mancolt) - with a **Minimum release age** set and every pending build still too new.

## Config Optimizer - Performance Tweaks

- **UCG-Fiber and UCG-Max on UniFi OS 6.1.7, UXG-Fiber and UXG-Max on 6.0.19** - verified, so Performance Tweaks deploy on them.

## Fixes

- **Fix: speed test pages slow to open with a long history** - on LAN Speed Test, Client Speed Test, Client WAN Test, and WAN Speed Test.
- Also fixed: an access point excluded from the AP Agent with no way back on its row (it now has **Include**, in **Settings - AP Telemetry**).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview8

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7 and preview8):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Eighth preview of v2.12.0. See the [v2.12.0-preview7 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview7) for what came before.

This one is mostly the Signal Map: walls you can select with a finger, a trimmed toolbar on a phone, every antenna for the U7 Industrial, and a batch of fixes. Plus personal Sites that keep the free tier beside a license key, and U7 Mesh Wall and USW LR Switch 8 PoE support.

## Wi-Fi Optimizer - Signal Map

- **U7 Industrial with every antenna** - place it or plan it on **Built-in**, **Omni** (external), **Narrow**, or **Wide**, and an AP's **Antenna** setting now offers every mode its model has.
- **Fix: the UK Ultra's Panel antenna couldn't be picked** - its **Antenna** toggle offered only Directional and Omni, and now offers **Built-in**, **Omni**, and **Panel**.
- **On a phone** - **Select** in the toolbox selects walls with a finger instead of panning, the toolbar drops the buttons the toolbox already has, and the scale bar fits beside the **Signal (dBm)** legend.
- **Fullscreen and fit on the map** - under the address search, and leaving fullscreen keeps your place on the page instead of jumping to the top.
- Also: a search box on the **Add Planned APs** list; radio power and antenna gain for the U7 Mesh Wall, U7 Industrial, and E7 Campus Indoor; the black UWB-XG on the UWB-XG's antenna pattern; and the U7 Industrial, UK Ultra, UWB-XG, AC Mesh, AC Mesh Pro, and FlexHD starting on a wall mount.
- Also fixed: the heatmap staying off after deleting a building or floor mid-draw; a strip of the map left without heatmap as you panned; the toolbox disappearing after the page reconnected to the server; the **Signal Data** time slider hidden in fullscreen, or covered by the map after leaving it; and thin dark lines between map tiles at some zoom levels, on every map with dark streets.

## Monitoring

### Live View

- **Open Signal Map from the 3D map** - a button beside **Fit all** opens the Signal Map, where you set the floor plans and AP placements the 3D map draws.

### LAN Health

- **Fix: a LAN Health Alert you resolved by hand came back after each restart** - while its fault still stood.

## Licensing

- **Personal Sites keep the free tier beside a license key** (Multi-Site) - activating a key asks once whether any of your Sites are personal, and up to three of those run free beside the keyed ones.
- **Fix: a Site Coverage dropdown showing the wrong key after you activated a second one** - the Site stayed on its own key, and only the dropdown read wrong.

## Fixes

- **Fix: the Settings tabs disappearing on a phone** (since preview5) - the tab row collapsed to nothing beside the search box, and on desktop the right scroll arrow sat on the search box.

## Device Support

- **U7 Mesh Wall and USW LR Switch 8 PoE** support.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview7

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent, unchanged in preview7):** if you skipped preview6, upgrade the On-Gateway Agent on a UCG-Fiber so LAN Health can read the Gateway's own LAN ports. It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview6, you're set.

Seventh preview of v2.12.0. See the [v2.12.0-preview6 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview6) for what came before.

Links to Client Performance now open the Client itself, asleep or long gone, its Network Path shows the Client's RTT live, and Port Statistics names a port's Client when UniFi Network stops listing it. Plus fixes for Firmware Rollout and the Live View sparklines.

## Client Performance

- **Links open the Client, not its old IP** - from the 2D and 3D maps, LAN Health, Port Statistics, and speed test results, an asleep or departed Client opens as itself, even after its IP went to another device.
- **Live ping on Network Path** - on the **Connection** tab, Network Optimizer pings the Client every 5 seconds while you watch, and its RTT shows next to the path's max speed. Hover it to see where the ping came from: the Network Optimizer server, or the Site's On-Site Agent.
- **Fix: Protect devices showing their name squashed together** - on the maps and Client Performance, a Protect device whose name reaches UniFi Network with its spaces and punctuation stripped ("[Camera] Front Door" as "CameraFrontDoor") shows the name you gave it again.
- Also: the "10/100 Mbps link detected" note on a Client's own port now shows only when that port linked faster with the Client in the last 30 days, so a device that only does 100 Mbps (an IoT hub, a smart TV) no longer gets it. On Client Performance and speed test results.

## Monitoring

### Live View

- **Port Statistics names an asleep or unlisted Client** - a port whose Client UniFi Network no longer lists (a TV in standby, a PC asleep behind a Wake-on-LAN port) shows it as LAN Health does, live and when you scrub back, linked to Client Performance even without a current IP. A port several Clients share shows how many.
- Also fixed: clicking a spike on a tile's sparkline (**WAN Download**, **Gateway RTT**, and the rest) moving Live View up to a minute away from it.

## Firmware Rollout

- **Fix: A rollout that changed the Site's update channel started minutes behind schedule** - it waited for the Console to stage a build it already had a download link for.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview6

> **On-Site Agent update (optional, the v2.12.0-preview6 Agent):** on a UCG-Fiber, upgrade the On-Gateway Agent so LAN Health can read the Gateway's own LAN ports (see **LAN Health** below). It also carries preview1's Agent changes if you skipped them. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Sixth preview of v2.12.0. See the [v2.12.0-preview5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview5) for what came before.

LAN Health gets a Mesh Backhaul card for mesh and UDB links, the speed tests that crossed each link, and a way in from the maps, Client Performance, speed test traces, and Port Statistics. It also sees a UCG-Fiber's own LAN ports and knows a sleeping client on a Gateway port. Plus a Security Audit false positive and a few fixes.

## Monitoring

### LAN Health

- **Fix: No Gateway port readings on a UCG-Fiber** - LAN Health got no link drops or CRC errors from the Gateway's own LAN ports; with the On-Gateway Agent upgraded, it does.
- **Fix: A client asleep on a Gateway port showed as Outages** - a console or PC that sleeps on one of the Gateway's own LAN ports now reads as asleep, not as Outages and Drops.
- **Fix: Capacity Trend reported growth on a mesh link** - weeks from before its traffic was measured counted as idle.
- **Mesh Backhaul** - a mesh link's page (UDB and UDB-Switch links too) shows each band's signal, link speed, and channel, the MLO links side by side, and the window's retries, drops, and re-associations.
- **Link ends open where you'd look next** - on a link page, a switch or Gateway opens its **Port Statistics**, an AP its clients, and a client **Client Performance**, now with the client's UniFi Network icon.
- **Speed Tests** - a link page lists the latest speed tests across the link, each against what similar paths normally get, with a jump to the result.
- **Open a link from anywhere** - double-click a link on the 2D or 3D map, or click one in **Network Path** or a speed test trace (or the path's max speed, for its bottleneck), to open its LAN Health page; a wired client's Client Performance header shows its port's LAN Health, and each **Port Statistics** row links to its port's.

### Live View

- **Fix: Opening one device in Port Statistics replaced your saved filter** - a jump from the map or a LAN Health link now lasts for that visit, as in **Device Stats**.
- **Client Performance opens on Speed from the maps** - double-clicking a client on the 2D or 3D map lands on **Speed**, not **Signal**.
- Also fixed: Port Statistics tooltips closing at each live update; and an armed map's ring covering the top bar on a phone.

## Adaptive SQM

- **Fix: Old dates on the Adaptive SQM card after a power cut** - the last speed test and ping adjustment could stay stuck from before the cut, and new errors went unshown (thanks Srinivas for the report).

## Security Audit

- **Fix: A false "Gateway Management Open to Internet" from Identity Sync** (#1429, thanks @PDubya56) - UniFi's predefined Identity Sync policy read as opening the Gateway's management ports.

## Fixes

- **Fix: LAN speed tests marked Teleport** - a Client Speed Test from a 192.168.x.x network the site no longer has showed **Teleport** in **Source**.
- **Fix: Back on Client Speed Test always went to LAN Speed Test** - it and **Client WAN Test** now use the app's Back button, so Back returns to where you came from.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview5

> **On-Site Agent update (optional, the v2.12.0-preview1 Agent, unchanged in preview2, preview3, preview4, and preview5):** if you skipped preview1, upgrade it so LAN Health can see link drops and errors on your Gateway's own LAN ports, and when each interface an Agent polls over SNMP last changed state. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview1, you're set.

Fifth preview of v2.12.0. See the [v2.12.0-preview4 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview4) for what came before.

A phone scrolls past maps now, LAN Health explains drops during a Gateway's UniFi OS update, and fixes for Live Traffic, Upstream Path Discovery, and Network Tools.

## Monitoring

### LAN Health

- **Fix: A Gateway's UniFi OS update left LAN Health drops unexplained** - drops on the links below the Gateway during a UniFi OS update from **Firmware Rollout** now show the update, and stored hours recompute.
- **Fix: Network Performance links opened beside the moment** - the **Timeline** links and the probe links now open **Network Performance** centered on the event.

### Network Performance

- **Fix: Two transit hops with the same name after a rediscovery** (also in v2.11.7) - in **Upstream Path Discovery**, a new hop with no reverse DNS could take a saved hop's name ("AT&T 1"); it now takes a suffix ("AT&T 1-1").

### Live Traffic

- **Fix: Live Traffic waited forever with Monitoring off** (also in v2.11.7, thanks Samfisher for the report) - it now says Monitoring is off and links **Monitoring - Setup**.

### Network Tools

- **Fix: No SFP data for a PPPoE WAN** (also in v2.11.7, #1434, thanks @Optic00) - **Inspect a Gateway Interface** now reads **SFP Module** from the port the PPPoE session runs over.

## Fixes

- **Fix: A phone could not scroll past a map** - one finger now scrolls the page on every map; a tap, a short hold, or a sideways swipe arms the map (it shows a ring) so that finger moves it, and two fingers always do.
- Also fixed: on a phone, page tab arrows that left a gap before the first tab; a tab strip that jumped while it scrolled; and a tapped tab that took up to a second to slide into view.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview4

> **On-Site Agent update (optional, the v2.12.0-preview1 Agent, unchanged in preview2, preview3, and preview4):** if you skipped preview1, upgrade it so LAN Health can see link drops and errors on your Gateway's own LAN ports, and when each interface an Agent polls over SNMP last changed state. Open **Settings - Multi-Site / Agents**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.12.0-preview1, you're set.

Fourth preview of v2.12.0. See the [v2.12.0-preview3 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.12.0-preview3) for what came before.

A fix for devices and SNMP data going missing with some switch firmware, and a Managed SSH Key that no longer takes your own key off the Gateway.

## Managed SSH Key

- **Fix: Remove from gateway took your own key with it** - with a key you already had on the Gateway as the managed key, **Remove from gateway**, or removing the stored key, took it out of authorized_keys too. A key that was there before Network Optimizer installed it now stays.

## Fixes

- **Fix: Device Status and SNMP charts empty with some switch firmware** - since v2.12.0-preview1, a site with those switches got no devices from the UniFi Console, so the Dashboard's **Device Status** and every SNMP chart stayed empty (thanks u/anwoke8204 for the logs).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.12.0-preview1

> **On-Site Agent update (optional):** for LAN Health, the Agent on your UniFi Gateway now reads link drops and error counters for the Gateway's own LAN ports, which UniFi Network doesn't keep, and an Agent that collects SNMP now sends when each interface last changed state (see **Monitoring - LAN Health** below). Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

First preview of v2.12.0, and its headline is LAN Health. UniFi Network tells you a port is up. It doesn't tell you that an AP's uplink has been dropping for three seconds at a time, a few times a day, since Tuesday, that the errors are only on the AP's end, or that a mesh backhaul is running soft. LAN Health scores every link between your UniFi Devices and every wired port, puts what the UniFi Console, SNMP, your fabric probes, the AP Agent, and the On-Site Agent each saw into one record per link, and tells you when the trouble started and which end it's on.

Normal things (a reboot, an upgrade, a Change Control Change, a PC asleep on its port) are explained instead of scored, and Site Health's LAN factor now comes from LAN Health. Also new: restart a Device from its Dashboard card, now, at a time you choose, or at the quietest hour in the next 24 hours.

## Monitoring

### LAN Health

- **Why it sees more than UniFi Network** - on one Site, an AP's uplink to its Gateway dropped for about three seconds a few times a day, while UniFi Network showed the port as up, with no drop count, no errors on screen, and no Port Anomalies or alerts. With the AP Agent and the On-Gateway Agent every drop is caught, and LAN Health matches them into one incident per drop, shows the impact since an attempted fix picked up by Change Control, and makes suggestions as to which actions to take next.
- **LAN Health** - a new tab right of **ISP Health** that scores every fabric link (wired uplinks and mesh backhauls) and every wired access port, weighted by the Clients behind each. **Findings** name the link, what was seen, and when it started, and **Explained** lists everything that looked wrong but has a cause.
- **What it catches** - a link that drops for seconds and comes back, errors on one end only, a speed downshift or duplex mismatch, a link whose speed keeps dropping, a broadcast storm or loop, a wired Client hopping between Switch ports, an SFP module losing light, a Device rebooting from PoE power loss, unusual load on a trunk, and a mesh backhaul running soft. It also checks STP, VLANs, Jumbo Frames and Flow Control, LACP, and multicast.
- **View Link** - **Both Ends** side by side, **What Each Source Saw**, a **Timeline**, and **Next Steps**, from a port swap test that tells a bad port from a bad AP or cable, and an EEE test when Energy Efficient Ethernet is on, to whether the drops stopped after a Change Control Change. A port UniFi Network flags with a port anomaly gets a note too.
- **Across Network Optimizer** - Site Health's LAN factor now comes from LAN Health, so expect it to move on a Site with a flapping link; Live View gets a **LAN Health** tile and score badges on the 2D and 3D maps; Firmware Rollout holds a start while a fabric link is far below its own normal score, and **Link Problems After Upgrade** fires when an upgrade leaves a clean link dropping (power cycle the Device before rolling back); and five new link Alerts cover flapping, speed downshifts, errors, broadcast storms (a loop raises a Critical **Network Loop**), and unusual utilization.
- **Exclusions** (Site Admin) - **Mute alerts** or **Exclude from score** for a port, its Port Profile, a Device, or every access port, for ports where churn is expected, like guest rooms.
- **What it needs** - the AP Agent's part needs AP Telemetry on. On first start LAN Health builds the last 14 days of history from what Network Optimizer already recorded, so expect InfluxDB to be busier while it does.

### Live View

- **Port Statistics** - a **PoE** column with each port's draw, matching UniFi Network, live and when you scrub back.
- **Gateway RTT and Gateway Loss** - hidden when the only Agent probing the Gateway runs on it.

## Dashboard

- **WAN Speed Test and LAN Speed Test cards update as tests finish** - a result shows as soon as it's saved, a Client Speed Test from your phone included, with no reload.

### Device Status - Restart a Device

- **Restart a Device** (Site Admin) - the button in each card's corner restarts it now, at a time you choose, or at the quietest hour in the next 24 hours, over SSH when it's set up, else through the UniFi Console. The same button sits beside each end on a LAN Health link page.
- **PoE power-cycle** - a Device powered from a Switch or Gateway port can be power-cycled instead, and a hung one gets a power-cycle as its last attempt.
- **Restarts that don't collide** - several close together run once each, top of the network first, and wait out firmware upgrades, provisioning, a Firmware Rollout, and a Change Control Plan being applied.
- **Restarting often?** - the restart sheet's link opens the Device's Health Check in Monitoring - Setup with **Reboot the device** as its remedy.
- **The restart reason says who and how** - a planned restart raises no offline Alerts, and **Device: Restart Failed** alerts when one doesn't complete.

## Change Control

- **UniFi Network 11.1** - an object a Site Manager Fabric pushes to your Site carries a **Fabrics** badge, and a Plan never edits a locked one or deletes one Site Manager would put back at the next sync; it says so instead. Port Automations are recorded, a change to a WAN's Passthrough VLANs counts as a possible lockout, and **Return to Baseline** from before 11.1 no longer stops on a WAN with Passthrough VLANs.
- **Fix: Your own edits after a Network app upgrade read as the upgrade's** - they, and the port profile updates UniFi makes when you add or remove a network, now go to whoever made them, and the upgrade's window is down to the 10 minutes its migration takes.
- **Fix: Add Network on UniFi Network 11.1** - a Network added in **Edit** applied as Partial ("Not applied by UniFi: DHCPv6, mDNS"); it now applies clean.
- **Fix: A false "still used by" warning when you delete a Network in Edit** - it named UniFi's own Etherlighting colors, which UniFi clears itself, and said Review Plan would refuse the delete when it didn't.
- **Fix: the Settings tab jumping around** - on laptop-width windows, the **On this page** links flipped between the two columns several times a second (#1427, thanks @bondskin for the video).

## Security Audit

- **WAN: Passthrough VLANs Bypass the Firewall** and **Port Automation: Trusted Network by Vendor or MAC OUI** - two Network 11.1 checks: ISP VLANs passed straight to your LAN, which UniFi's firewall doesn't filter, and a Port Automation that hands a trusted network to any device claiming a vendor or MAC OUI.

## Fixes

- Also fixed: Client names in the Security Audit, Threat Intelligence, the Wi-Fi Optimizer, and speed test results falling back to the hostname instead of UniFi Network's name for the Client; on a phone, network names and AS numbers in the traceroute tables breaking mid-word; and in **WAN Speed Test** and **Client WAN Test**, clicking a point on any Test History chart opens that result, not only on **Speed**.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.12 && git reset --hard origin/release/2.12 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.6-preview5

> **On-Site Agent update (optional; new in v2.11.6-preview5):** on the UDM-Beast, EFG, EF-Core, and UXG-Enterprise, the Agent on your UniFi Gateway builds on v2.11.5's out-of-memory mitigation (only the Agent is affected; your Gateway and UniFi OS keep running normally), so those errors should come far less often with Live Traffic open, and Automatic Blocking's public block lists no longer empty after one (see **Live Traffic** and **Threat Intelligence** below). It also carries preview1's Live Traffic round trips. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and press **Run It for Me**. If you installed v2.11.6-oomtest1, you're set.

Preview of what's coming in the next patch. See [v2.11.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5) for the latest release.

Fewer Agent out-of-memory errors on the UDM-Beast, EFG, EF-Core, and UXG-Enterprise, distant transit hops left out of your Transit figures, and fixes for Site Health and Roaming failures.

## Monitoring

- General navigation UX improvements.

### Live Traffic

- **Fewer Agent out-of-memory errors with Live Traffic open on the UDM-Beast, EFG, EF-Core, and UXG-Enterprise** (thanks @RichardD012 for the testing on a UDM-Beast) - the On-Gateway Agent (only the Agent is affected; your Gateway and UniFi OS keep running normally) does much less memory work as it samples connections, so the errors (and the restarts v2.11.5 added for them) should come far less often. We're still investigating the root cause, which is specific to these gateways' 64K memory page size. Needs the Agent update above.

### Latency Targets

- **Far transit Targets** - a Transit Target far beyond your others, such as a distant handoff, shows **Far** in **Latency Targets** and keeps its own chart line, but no longer lifts the Transit tiles, the WAN chart, or ISP Health's grades, so expect Transit Health to rise on Sites that have one.

## Site Health

- **Fix: a Gateway restart counted against your ISP in Site Health** - it scored as a WAN outage, and reads as a **LAN / Gateway outage** now; stored hours are rescored.

## Wi-Fi Optimizer

- General navigation UX improvements.

### Roaming

- **Fix: Roaming failures went Critical on one failed roam, or on one Client's** - one failure on an AP pair with few roams no longer counts, and failures that all come from one Client are a Warning that names that Client, so expect **Wi-Fi Health** to rise on Sites that had either.

## Threat Intelligence

- **Fix: Automatic Blocking's public block lists emptying on the UDM-Beast, EFG, EF-Core, and UXG-Enterprise** (thanks @RichardD012 for the report and the logs) - the out-of-memory error above stopped the Agent from applying them, so they emptied as their entries expired and the Security Audit reported **Automatic Blocking: Gateway Blocklist Empty**. The Agent now restarts itself when that happens and applies them again. Needs the Agent update above.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.6-preview4

> **On-Site Agent update (optional; the v2.11.6-preview1 Agent, unchanged in preview2-preview4):** if you skipped preview1, its Agent on your UniFi Gateway times each connection's round trip for Live Traffic. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and press **Run It for Me**. If you updated on v2.11.6-preview1, you're set.

Preview of what's coming in the next patch. See [v2.11.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5) for the latest release.

Your UniFi InnerSpace floor plans and LiDAR scans come onto the Signal Map, wall segments merge, and the Live View maps run edge to edge on a phone.

## Wi-Fi Optimizer

### Signal Map

- **Import from InnerSpace** - a LiDAR scan, a floor plan drawn in InnerSpace, or a Design Center project imported there comes in with its walls, windows, doors, floors, and APs, as a new building or as new or replaced floors of one you already have. Needs a UniFi Console connection with a username and password, and Full Admin access to InnerSpace for that account.
- **Merge** - select wall segments that run in one straight line and press **Merge** to make them one segment.
- Also fixed: a segment deleted from a building outline and drawn back the other way showed inside out in 3D; and a deleted floor left its floor plan image on the map.

## Monitoring

### Live View

- Also: on a phone, the maps run to the edges of their card, and the 2D map fits a portrait screen when you go fullscreen, no **Fit all** needed.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.6-preview3

> **On-Site Agent update (optional; the v2.11.6-preview1 Agent, unchanged in preview2 and preview3):** if you skipped preview1, its Agent on your UniFi Gateway times each connection's round trip for Live Traffic. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and press **Run It for Me**. If you updated on v2.11.6-preview1, you're set.

Preview of what's coming in the next patch. See [v2.11.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5) for the latest release.

How busy your whole PON is, read from an odi-oss stick, a Connection Check for every monitored ONT, a toolbox and multi-wall editing on the Signal Map, and clearer On-Site Agent installs.

## Monitoring

### ONT Stats

- **Whole-PON downstream load** (#1383, thanks @Optic00) - an odi-oss stick reads how busy your OLT port is for everyone on your splitter tree, with your own traffic beside it, and **PON Load by Hour** maps its busiest hours across the week. When the evening gets slow, you can see whether it's the whole neighborhood.
- **Path Loss, Link Downtime, and more for odi-oss sticks** (#1383) - **Path Loss**, **Link Downtime**, **Upstream Grants**, **Laser Bias Current**, **ONT CPU Load**, and **Provider Activity**, plus two opt-in path loss alerts. **ONT CPU Load** and the equalization delay need odi-sfp-exporter v1.10.0 or newer.
- **Connection Check** - a row of checks on **SFP Stats** and **ONT Stats** for every monitored ONT, from **Light** to **Traffic**, each read from the latest poll; hover one to see what it was read from.
- Also: a **Network Optimizer Custom (HTTP JSON)** endpoint can feed the same cards from any ONT, with the fields in [the contract](https://github.com/Ozark-Connect/NetworkOptimizer/blob/release/2.11/docs/features/netopt-custom-pon-contract.md#what-each-card-needs).

### Live Traffic

- Also fixed: on a phone, a tap held the rows in their old order until you tapped somewhere else; on a phone, an expanded row moved with every refresh; and an open row closed itself as its connections came and went, a ping for one.

### Network Performance

- Also fixed: a Device that changed address showed a second, empty row under its name in **Statistics**.

## Wi-Fi Optimizer

### Signal Map

- **Signal Map Toolbox** - **Pan**, **Select**, **Draw Layout**, **Undo**, and AP placement under the zoom buttons. With **Select**, drag a box over walls and click one to change all their materials at once; right-click an AP to **Move** or **Remove** it.
- **Draw Layout keeps your materials** - it starts on the building's outline material until the floor's outline closes, then on the last interior material you used in that building.

## On-Site Agent

- **Clearer installs** - the install scripts check the connection to your server before installing and name what is wrong; when the Gateway does not trust your server's certificate, **Run It for Me** offers **Accept a self-signed certificate (--insecure)**.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.6-preview2

> **On-Site Agent update (optional; the v2.11.6-preview1 Agent, unchanged in preview2):** if you skipped preview1, its Agent on your UniFi Gateway times each connection's round trip for Live Traffic. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and press **Run It for Me**. If you updated on v2.11.6-preview1, you're set.

Preview of what's coming in the next patch. See [v2.11.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5) for the latest release.

A much smoother Live View (most of all on phones), last-hour sparklines on the WAN tiles, a WAN Test and a new Connection History on Client Performance, and Device names that follow the UniFi Console.

## Monitoring

### Live View

- **Much smoother Live View** - the WAN chart and Client Performance's **Live Throughput** glide as time passes instead of stepping, live and in playback at any speed. On a phone the difference is biggest: the 2D map keeps its frame rate with the WAN chart on screen, and pages with tabs lose a once-a-second hitch.
- **WAN Download and WAN Upload sparklines** - the last hour behind both tiles: hover to read any moment, and click to take Live View there, from the Dashboard's **Live View** card too.
- Also: every tile's sparkline follows playback, ending at the playhead; the WAN chart's RTT line holds steady instead of rescaling at every spike; a click on the WAN chart in the Dashboard's **Live View** card opens Live View at that moment; and a Client's flows in **Bandwidth Hogs** carry the same Site, **Trusted**, and **ISP cache** tags as Live Traffic.

### Latency Targets

- **Device names follow the UniFi Console** - renaming a Device in the UniFi Console renames its Target in **Latency Targets**, **Device Stats**, and **Port Statistics**. **A name you gave a Device's Target in Network Optimizer is replaced by its UniFi Console name, once**; Targets you added yourself keep theirs.

## Client Performance

- **WAN Test** - with a WAN speed test server configured, the **Speed** tab runs a Client WAN Test from your own device, and every WAN test the Client ran lists in **Test Results** beside its LAN tests.
- **Connection History timeline** - a lane per Access Point, a bar for each stretch the Client spent on it in its band's color, and gaps where it was offline, with a count of disconnects, roams, and the longest time offline.
- Also fixed: the **Network Path** taking up to a minute to return after a Client reconnected; and **Back** after switching Clients showing the newer Client.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.6-preview1

> **On-Site Agent update (optional; new in v2.11.6-preview1):** the Agent on your UniFi Gateway now times each connection's round trip for Live Traffic (see **Live Traffic** below). Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and press **Run It for Me**.

Preview of what's coming in the next patch. See [v2.11.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5) for the latest release.

Round trips for every connection in Live Traffic, a Security Audit check for a Gateway open to the internet, quieter Change Control alerts, and fixes for Live Traffic, the LAN maps, and single sign-on.

## Monitoring

### Live Traffic

- **RTT** - a sortable **RTT** column on the **Flows** table (desktop) and a Client's **Live Traffic** shows each connection's round trip, timed at the Gateway. Needs the Agent update above, and Gateway firmware that reports connection events (the UDR7's does not).
- **Fix: long-running connections showing as just started** - a connection that opened while nobody had Live Traffic open, or one the Gateway briefly lost track of, showed a recent **Started** time. The first case needs the Agent update above.
- Also: **Where It's Going** draws larger on a narrow screen, like a phone in portrait.
- Also fixed: app icons in **Where It's Going** piled up in a corner on an iPhone or iPad.

### Live View

- **Fix: no ISP logo on a WAN globe** - on both maps, for a WAN with no traced route to its ISP or with its ISP Targets paused.

## Wi-Fi Optimizer

- **Speed Map or Signal Map on Overview** - switch between them in place below the cards.
- **Fix: Roaming failures suggested fast roaming on IoT SSIDs** - and where every SSID already had it on; it now names only the non-IoT SSIDs that have it off.

## Security Audit

- **Firewall: Gateway Management Open to Internet** - a new Critical Finding for **Direct Remote Connection**, or a Firewall Policy that opens the Gateway's management to the internet.

## Dashboard

- **Quicker cards** - the Dashboard's cards fill in without waiting on the **Wi-Fi Health** score, which could hold them for several seconds on a Site connected through an On-Site Agent.
- Also fixed: **Recent Security Findings** kept showing the previous Security Audit until you reloaded the Dashboard.

## Alerts & Schedule

- **Quieter Change Control alerts** - a Change and the Security Audit it triggers share one Incident, and notify you once per Finding.

## Single Sign-On

- **Fix: a misconfigured OIDC provider broke sign-in** (#1411, thanks @Optic00) - when an enabled provider's Authority was not an https:// URL, every page errored. Saving or enabling such a provider is now refused, and one already saved no longer blocks local sign-in.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.5-preview3

> **On-Site Agent update (optional; new in v2.11.5-preview3):** adds telemetry and a mitigation for an out-of-memory error on EFG and UDM-Beast class gateways while feeding Live Traffic. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Preview of what's coming in the next patch. See [v2.11.4](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4) for the latest release.

A signal meter and smoother layout changes on the Live View map, plus Recent columns and a couple of fixes in Live Traffic.

## Monitoring

### Live View

- **Signal meter on mesh APs, Device Bridges, and cellular modems** - on the 2D map, a meter down the right edge of the card shows a mesh AP's or UniFi Device Bridge's uplink signal (not a Building Bridge's 60 GHz link), and a UniFi cellular modem's Signal Quality with the modem set up in **Cellular Stats**. It follows playback, and an MLO mesh AP's tooltip lists the signal on each link.
- **Layout changes slide into place** - a client joining, leaving, or roaming, a device added or removed, or a filter toggled now moves the 2D map smoothly instead of jumping. After you pan or zoom, the map fits itself to the layout again once it has been left alone for 30 seconds and still shows nearly all of it.
- **Double-click an Access Point or a cellular modem** - on both maps, an Access Point opens Wi-Fi Optimizer's **Client Stats** filtered to its clients, and a cellular modem set up in **Cellular Stats** opens its charts there.
- Also fixed: double-clicking a Switch or Gateway on the Dashboard's **Live View** card doing nothing (it now opens **Port Statistics** on Monitoring - Live View with that device picked); a client's rate label covering its name on the left-to-right layout when the client has a device icon; and client names sitting a few pixels low under their icons on an iPhone.

### Live Traffic

- **Recent ↓ and Recent ↑** - each flow's data in each direction over the last 5 minutes, on the **Flows** table (summed per group when grouped) and on a client's **Live Traffic** in Client Performance. Click either one to list the busiest flows first.
- **Fix: Live Traffic stopping with an error** - when a flow the Gateway's conntrack reads had missed came back and then ended again. Seen on a UDR7.
- **Fix: "Reconnecting often" while Live Traffic is open on EFG and UDM-Beast class gateways** - after about a day of uptime, the On-Gateway Agent hit out-of-memory errors until it was restarted by hand. It now restarts itself when that happens, and logs the detail needed to find the cause. Needs the Agent update above.

### ISP Health

- Also fixed: a long place name with the **Set** pill running into the Loss column of an episode's hop table.

## Dashboard

- Also fixed: issues on the **Wi-Fi Optimizer** card sitting in a box with no padding, with the description running under the icon.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.5-preview2

> **On-Site Agent update (optional; the v2.11.3 Agent, unchanged in v2.11.4, v2.11.5-preview1, and v2.11.5-preview2):** if you skipped v2.11.3, its Agent fixes Upstream Path Discovery coming back mostly "No reply" on a Site served by an On-Site Agent on Linux. It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.11.3-preview1 or later, you're set.

Preview of what's coming in the next patch. See [v2.11.4](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4) for the latest release.

A fix for a UniFi Express used as an Access Point, and some Change Control fixes for new WLANs and Re-address Networks.

## Monitoring

- **Fix: a UniFi Express used as an Access Point showing up as a second Gateway** (thanks @micallan17 for the report and the captures) - behind another UniFi Gateway, it was badged Gateway on **Setup**, left WAN Download and Upload blank on the Dashboard's **Live View**, and sat under the WAN globe on the map.

## Change Control

- **Fix: a WLAN on an AP Group showing no Broadcasting APs in UniFi Network** - when Change Control created it (from the **Edit** tab or a Roll Back) on any AP Group other than All APs. **If you created one before this build, choose Group under Broadcasting APs for it in UniFi Network.**
- **Fix: "overlaps 192.168.0.0/16, reached over the Vpn zone" in Re-address Networks** - a Firewall Policy matching a private range from the VPN or External Zone refused every pattern into that range (and a move out of it could leave addresses behind).
- **Fix: Automatic Blocking exceptions left behind by Re-address Networks** - an exception for a Device on a moved Network stopped applying after the move.
- Also fixed: "Partial: Not applied by UniFi: PMF, Security, Security" on a new WLAN with WPA3 or 6 GHz, though the WLAN ended up exactly as planned.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.4-preview1

> **On-Site Agent update (optional; the v2.11.3 Agent, unchanged in v2.11.4-preview1):** if you skipped v2.11.3, its Agent fixes Upstream Path Discovery coming back mostly "No reply" on a Site served by an On-Site Agent on Linux. It also carries every Agent fix and improvement since v2.11.0. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you). If you updated on v2.11.3 or v2.11.3-preview1, you're set.

Preview of what's coming in the next patch. See [v2.11.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.3) for the latest release.

Traceroutes that place each hop in a city and draw the route on a map, a much smoother 2D map, hover cards on the external addresses in Network Performance and Threat Intelligence, and fixes for Channel Recommendation, an impossible ping time, and a false Critical in the Security Audit.

## Monitoring

### Live View

- **A much smoother 2D map** - it runs at a higher frame rate now, without skipping as you pan and zoom. The Dashboard's **Live View** card and the **Firmware Rollout** map get it too.
- **Scrolling past a map** - the mouse wheel zooms a map only after the pointer rests on it for a moment, or after a click, so a page scroll no longer stops at a map and zooms it. Every map has it; a fullscreen map zooms right away.

### Network Performance

- **Hover cards on external hosts** - hover a host's chip on the chart or in the statistics table, a **Latency Targets** address, or an **Upstream Path Discovery** hop for the card Live Traffic shows for a destination: the address to copy, and **Trace**. The hop table in an ISP Health episode has it too.
- **Fix: a Target's RTT Mean and Max reading an impossible round trip** - one corrupted ping reply can print a time of years, and it set the Target's RTT Mean and Max in the statistics table (and scaled its chart) for every window that included it. It's dropped now, whether an On-Site Agent or the server sent the ping (no Agent update needed); a value already stored stays.

### Network Tools

- **Location on each traceroute hop** - the **Traceroute Result** table shows each hop's flag, city, and country. A transit router is placed by the city its name gives (Dallas for `dllstx14`), where an IP location database would put it wherever its network is registered; other hops are placed by a hop a few ms away, or by GeoLite2 City when installed. Hover a location for where it came from.
- **Route Map** - below the **Traceroute Result** table, the path is drawn on a map, city to city, starting from your WAN's location when its address is public. Each point is marked by what placed it (hostname, nearby hop, or GeoLite2). Click a hop to find it on the map, or a point on the map to find its hops.

### ISP Health

- **Location in the hop table** - on desktop, an episode's hop table shows each hop's location, read the same way as in Network Tools, and an open hop table now uses the full width of the event.

## Threat Intelligence

- **Hover cards on external addresses** - hover an address or host name anywhere in Threat Intelligence, the blocked sources and public block list drops, or a Web Application Firewall event's source IP for the address to copy, and **Trace**.

## Wi-Fi Optimizer

- **Fix: Channel Recommendation counting one neighbor's SSIDs as several interferers** - a neighbor radio broadcasting several SSIDs (hidden ones included) weighed once per SSID on its channel, and counts once now. RF Environment's **Neighboring Networks** and **Channel Density** still list each network.
- **SSID in Client Stats** - each Client's SSID, as a sortable column in the table (on desktop) and in the Client details.

## Security Audit

- **Fix: a WAN on a disabled port flagged Critical** - **Gateway Firewall: WAN Not in External Zone** flagged a WAN still assigned to a port you disabled in UniFi Network, which carries no traffic. A disabled port the Gateway still puts in the wrong Zone is still flagged.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.3-preview1

> **On-Site Agent update (optional):** Upstream Path Discovery on a Site served by an On-Site Agent on Linux (every On-Gateway Agent included) could come back with most traces as "No reply" and every hop Unreachable; the v2.11.3-preview1 Agent fixes it (see **Network Performance** below). Skipped v2.11.1? The same upgrade brings Live Traffic's live flows and Live DNS on the On-Gateway Agent, plus its Tailscale paths. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Preview of what's coming in the next patch. See [v2.11.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.2) for the latest release.

An Upstream Path Discovery that proposes far fewer wrong hops (and no longer comes back "No reply" on Sites served by an On-Site Agent), cleaner SNMP interface rates, and a Transit RTT that one noisy router no longer drags around.

## Monitoring

### Network Performance

- **Fix: Upstream Path Discovery came back mostly "No reply"** - on a Site served by an On-Site Agent on Linux, with every hop Unreachable. It needs the v2.11.3-preview1 Agent.
- **Fix: ISP RTT near 0 ms, or ISP Health's Packet Loss and ISP Network scores pulled down by the wrong hops** (thanks @micallan17 for the report) - **Upstream Path Discovery** proposed the container's own bridge as an ISP hop on a Docker install with bridge networking, and the whole path (CDN, DNS, and AWS endpoints included) on a run whose network lookups failed. **If your ISP RTT reads near 0 ms, or Access ISP hops lists CDN or DNS hosts, re-run discovery and commit:** the wrong Targets are paused or moved to the right type, keeping their history.
- **Upstream Path Discovery proposes fewer wrong hops** - your ISP's gateway in IP passthrough or router mode comes up unchecked as **Customer premises** instead of as an ISP hop (re-run and commit to pause one you already monitor). A transit router far slower than the rest (200+ ms among routers at 20 to 30 ms) comes up unchecked too, and an access hop you uncheck, or pause in **Latency Targets**, stays that way on the next run.
- Also fixed: a Target discovered on a WAN whose discovery you later removed listing under your primary WAN unlabeled (**Latency Targets** now shows a badge naming that WAN); and a reload after picking LAN as the scope opening an empty chart.

### ISP Health

- Also fixed: one dark Target reading as its whole network going unreachable ("AT&T went fully unreachable" when only one AT&T Target did); and a degraded Target's hop table on an Agent Site reading "0 traces from this server" before its first trace.

### Live View

- **One noisy router no longer drags Transit RTT** - a transit router answering pings slowly counts less in the **Transit RTT** tile and its sparkline, and a real slowdown on any hop still shows.

### SNMP

- **Fix: a few hundred Mbps on a quiet Gateway port after its SNMP service restarted** - seen after turning SNMP off and on, or a Gateway re-provision.
- **Fix: a phantom multi-Gbps rate on a WireGuard, GRE, Smart Queues shaper, or Access Point `wifi0` interface** - the interfaces UniFi reports no link speed for.
- **Fix: a line-rate transfer charted a dip at its peak** - a 10 Gbps transfer on a 2-second SNMP poll.

## Alerts & Schedule

- **Fix: a "Device Restarted" alert for a device that never restarted** - turning SNMP off and on, or a Gateway re-provision, restarted its SNMP service and alerted "Power loss" with the reason from its last real reboot. A device Network Optimizer reaches over SSH (as reboot reasons already do) is checked now; one without SSH can still alert.

## Multi-Site

- Also fixed: the Dashboard's Sites panel drawing a degraded stretch of the 24-hour health line green.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.2

> **On-Site Agent: you can disregard this one.** These notes first said the SNMP fix below needs the v2.11.2 Agent, and Network Optimizer offers that Agent as an update. Both were mistakes: the fix runs in Network Optimizer itself, so you can ignore the Update available notice. Skipped v2.11.1? Upgrading the Agent brings Live Traffic's live flows and Live DNS on the On-Gateway Agent, plus its Tailscale paths. Open **Settings - Multi-Site**, expand your Site, and press **Upgrade**.

A refreshed look across the whole app that's a lot easier on the eyes, faster first page loads after a restart, a Wi-Fi Optimizer shortcut from signal strength to the Clients behind it, and fixes for SNMP readings, Change Control Snapshots, and the Dashboard's Sites panel. See the [v2.11.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1) and the [v2.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0) for what's new in v2.11.0+.

## A Refreshed Look

- **Easier on the eyes, and one design language throughout** - the bright solid fills and gradients on bars, buttons, and selected tabs are toned down, and the grays lean toward a slate that sits better with the brand blue. The gauges, score rings, and meters on the Security Audit, the Wi-Fi Optimizer, ISP Health, and everywhere else now share one style, numbers read in one typeface with figures that line up, and the font-based glyphs left in the app are consistent drawn icons now.

## Traceroute on On-Gateway Agents

- **Workaround: traces from an On-Gateway Agent coming back empty** - UniFi OS ships without `traceroute`, so an ISP Health incident on a Site served by an On-Gateway Agent showed no completed trace, and a Traceroute in Network Tools from that Agent came back empty. Re-run the Agent install script (**Settings - Multi-Site**, expand your Site, press **Upgrade**), or SSH in to the gateway and run `apt-get update && apt-get install -y traceroute`.

## Faster First Page Loads

- **Pages open faster the first time after a restart** - Network Optimizer ships precompiled now, so the first visit to each page after a restart or upgrade no longer waits on the server to compile it (Settings was the one you'd notice). That covers Docker, the Windows MSI, and native macOS installs. On a native Linux install, the publish command in the [Native Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/NATIVE-DEPLOYMENT.md) carries the change. The Windows MSI grows from 175 MB to 230 MB.

## Monitoring

### SNMP

- **Fix: a false rate spike or a stopped fan after a Gateway re-provisions** - the Gateway restarts its SNMP service, which answers zeros for a few polls, and those zeros could read as a multi-Gbps spike on a WireGuard, GRE, or Smart Queues shaper interface (Adaptive SQM uses the same one), or as a fan at 0 rpm. A single 0 rpm after a spinning fan now waits for the next reading to agree. It's a server fix, so it covers a Site whose SNMP is collected by an On-Site Agent too, with no Agent upgrade.

### Live View

- **Every interface behind a shared switch port** - a hypervisor or server with several interfaces on one switch port shows each interface on its own row in the **Live Traffic** card's WAN view, which opens to its flows, instead of one row for the port. It needs the On-Gateway Agent, which measures WAN per interface.
- Also fixed: the **Live Traffic** card truncating Client names on a phone once a Client dropped off the list.

## Wi-Fi Optimizer

- **Signal Strength Distribution opens the Clients behind it** - on **Power & Coverage** (formerly Power / Coverage), click a bar and **Client Stats** opens filtered to that signal range, online Clients only, as the chart counts them.
- Also fixed: **Band Steering** and **Airtime** showing a Client's raw protocol code (ng) instead of its Wi-Fi protocol name.

## Change Control

- **Client custom icons** - the custom icon you give a Client in UniFi Network, generated or uploaded, is part of its configuration in Change Control now. It's captured in Snapshots, **Edit** can copy it to another Client (which UniFi Network has no way to do) or clear it, and a Change to it reads as one **Custom Icon** row.

## Multi-Site

- **Fix: the Dashboard's Sites panel counted a reachable Site as down** - a Site with a low health score read as "1 down". Down now means unreachable, and a low score on a reachable Site counts as unhealthy.

## Fixes

- **Fix: the macOS installer failing after an earlier install run with sudo** (native macOS installs) - the Go build stopped with "permission denied" under `~/Library/Caches/go-build`, and a user with a NOPASSWD sudo rule failed the cleanup step without being asked for a password.
- Also fixed: the Client Performance **Connection** tab's Network Path showing only the band and signal for a Wi-Fi Client, and its Wi-Fi tooltip closing on every refresh; the speed test path trace running past its card at tablet widths; and Steam traffic in Live Traffic reading as HTTPS (it's named **Valve Steam** now).

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Need a hand with an install or upgrade, or something not working right? Ask on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.1-preview6

> **On-Site Agent update (optional, the v2.11.1-preview5 Agent, unchanged in preview6):** With the Tailscale connection configured, an On-Site Agent whose host runs Tailscale reads that host's Tailscale too (see the [v2.11.1-preview5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview5)). It also carries preview4's Live Traffic and Change Control Agent changes. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Sixth preview of v2.11.1. See the [v2.11.1-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview1) for all of the details on Live Traffic, and the [v2.11.1-preview5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview5) for what came before this one.

A per-Site switch to turn off Live Traffic's flow and DNS capture, with the Live Traffic card in Live View still ranking Clients by usage, and filters that take more than one Client, App, or Destination at a time. Plus Flows and Live DNS as tabs on a phone, firewall blocks counted on the page, Wi-Fi Optimizer Health Issues that link to the AP, Radio, or Client they name, and a Firewall: Rule Order Issue that no longer scores a one-port exception like a broad hole.

## Monitoring

### Live Traffic

- **Enable Live Traffic flow and DNS capture** - a per-Site switch on the new **Live Traffic** card in **Settings - Monitoring**, on by default. Turned off, the On-Gateway Agent sends no flows or DNS lookups, Monitoring - Live Traffic offers History from UniFi Network's own flow records, and the **Live Traffic** card in Live View still ranks Clients by usage. Either way, Network Optimizer keeps flows, apps, and DNS lookups in memory only: see [What Live Traffic Stores](https://github.com/Ozark-Connect/NetworkOptimizer/blob/release/2.11/docker/DEPLOYMENT.md#what-live-traffic-stores).
- **Coming back to Live Traffic** within a minute of leaving picks up where it left off, instead of waiting on the Gateway's first samples again. For that, the On-Gateway Agent keeps sending for up to a minute after you leave (turning capture off still stops it immediately).
- **Filters with more than one value** - values of one kind share a chip ("Client Laptop or TV") and match any of them. Click a chip to tick more from a list with counts, which also lists what's quiet (offline Clients, unused routes, values your other filters hide), or start one with **+ Filter**. Presets now go to **5** on a desktop.
- **Clients bypassing** on the **DNS** tile - a click shows only those Clients, with Live DNS on **Bypass**.
- **Flows and Live DNS are tabs on a phone**, with the tab bar above and below, so Live DNS no longer moves while the Flows list grows.
- **Firewall blocks** on the **Active flows** tile - your Clients' connections the Gateway blocked in the last 10 minutes, which Live never sees. A click opens History filtered to **Blocked**.
- **Hover cards** - only one shows at a time now, and a card with links to click has a small X to close it.
- **Open in Client Performance** - the magnifier on an expanded flow opens its Client there.
- Also fixed: a port cut off under a Client or Destination with no ellipsis, so UDP 41641 could read as UDP 4164; an expanded History row closing when History refreshed; Tailscale's direct traffic (UDP 41641) reading as STUN, WireGuard, or a bare port in History; a second, whole-page scrollbar appearing while a hover card stayed open; UniFi Devices (an Access Point, a Switch) showing their address in History instead of their name; STUN on UDP 3478 reading as a bare port when DPI did not name it; DNS over HTTPS to a NextDNS server reading as plain HTTPS; the Gateway's own DNS over HTTPS or TLS upstream (Cloudflare, for one) counting as a bypass; and SSL/TLS on a named port other than 443 reading SSL/TLS instead of its service (IMAPS on 993, RDP on 3389).

## Wi-Fi Optimizer - Overview

- **Health Issues link to what they name** - each AP, Radio, or Client under **Affected** opens where you'd look next: High TX Retry Rates opens that AP's Clients on that band in Client Stats, Co-Channel Interference opens Channels on that channel, Raised Noise Floor opens that Radio's Metrics, and a Client opens in Client Stats.
- **Fix: High 2.4 GHz Concentration recommended what you already have** - it suggested Band Steering on an SSID that has it, or an IoT SSID when the Site has one, and its count of Clients that support higher bands included 5 GHz Clients that could use 6 GHz.

## Security Audit

- **Fix: Firewall: Rule Order Issue on a one-port exception** - an allow rule that carves one port out of a deny (TCP/UDP 53 ahead of an all-protocol block, for one) read as "may subvert" the deny and scored like a broad hole. The finding now names the traffic the allow takes, or says it covers the whole deny, and an exception of up to three ports no longer costs points.
- **Fix: a cellular WAN listed as a Network** - on a UDR 5G Max, the built-in cellular WAN showed in **Network Reference** as a VLAN 1 Network and was audited like one, which lowered the score (#1384, thanks @twolf218 for the report).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.1-preview5

> **On-Site Agent update (optional, the v2.11.1-preview5 Agent):** With the Tailscale connection configured, an On-Site Agent whose host runs Tailscale reads that host's Tailscale too (see **Tailscale** below). It also carries preview4's Live Traffic and Change Control Agent changes. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Fifth preview of v2.11.1. See the [v2.11.1-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview1) for all of the details on Live Traffic, and the [v2.11.1-preview4 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview4) for what came before this one.

Tailscale support: connect your tailnet (Tailscale or Headscale) and its devices are named in Client Performance, Live Traffic, and speed test results, along with whether each one connects directly or through a DERP relay. Plus a top-destinations card on **Where It Goes**, UniFi app sessions named in Live Traffic, and a fix for WAN speed tests marked Invalid still raising a degradation alert.

## Tailscale

- **Tailscale (Optional)** card in **Settings - Connection** - reads your tailnet from Tailscale, with an OAuth credential that has Devices Core read (made under Settings - Trust credentials in the Tailscale Admin console), or from a Headscale server. It's read-only: Network Optimizer never changes the tailnet.
- **Client Performance** - a Tailscale Client shows its tailnet name, OS, and owner (or its tags), and whether it connects Direct or Relayed through a DERP region. The client selector lists the Site's Tailscale devices, the **Open in Live Traffic** button opens Live Traffic filtered to the device, and a LAN Client that is the tailnet's exit node or subnet router is labeled as one.
- **Live Traffic** - Tailscale Clients and flows are named by the device, and a device's busiest flow reads **Direct** (the rest read **Path probe**). Flows to Tailscale's relay servers are named by region, such as Tailscale DERP (Dallas), and read **DERP relay** or **STUN**. Filtering to the Tailscale app keeps everything Tailscale devices send or receive, along with the tunnel itself.
- **Speed test results** - Client Speed Test, LAN Speed Test, and the **Speed / Coverage Map** name Tailscale results by the device's tailnet name, earlier results included, and the path trace's Tailscale hop says Direct or Relayed. A Client on tailnet IPv6 now reads as Tailscale instead of a LAN Client, with or without the Tailscale connection configured.
- **On-Site Agent** - with the Tailscale connection configured, an On-Site Agent whose host also runs Tailscale (a Linux server or Raspberry Pi that is your subnet router or exit node, for example) adds the exact path to each device and its traffic counters, and, when that host routes for the tailnet, Live Traffic shows the Tailscale device behind each connection instead of the host. Needs the preview5 Agent.

## Monitoring

### Live Traffic

- **UniFi WebRTC** - a UniFi app's live session to a UniFi Console on your LAN (Protect live view, for one) is named UniFi WebRTC instead of a bare UDP port.
- **Top destinations** on **Where It Goes** - hover a route node for its busiest destinations (**Top LAN hosts** on the LAN route), with the same site and ISP cache badges as the **Flows** table.
- **Trace** - the destination hover card has a **Trace** link beside **Threats** that opens Network Tools with the address filled in.
- Also fixed: a flow to a Client showing its address instead of its name, whether the Client was offline or on (an LG TV, for one); an amazonaws.com host reading Amazon.com instead of AWS; a flow to tailscale.com reading DNS over HTTPS; DNS over QUIC (UDP 853) reading DNS over TLS; and UniFi Network's long names for web protocols (World Wide Web HTTP, for one) and SSL/TLS on port 443, which read HTTP, HTTPS, or HTTP/3 now.

## Multi-Site

- **Rename an On-Site Agent** - in **Settings - Multi-Site**, with the same pencil as the Site name.

## Fixes

- **Fix: "Speed tests aren't available at this site" on the main Site** (Client Performance, Client Speed Test) - with an On-Site Agent collecting for the main Site and none hosting the LAN speed test, the main Site lost its own speed test.
- **Fix: a WAN speed test marked Invalid still raised a WAN degradation alert** - and an incident on Change Control's Site Health chart. Invalid results no longer count toward the degradation average either.
- **Fix: "Gateway Firewall: Zone Policies Not Reached" on a Zone with no Networks** (Security Audit) - the finding told you to restart the Gateway, for a Zone nothing can reach.
- Also fixed: an edit to Teleport's server_ip on Change Control's **Edit** tab being refused, and one to subnet_cidr doing nothing (both are read-only now); and the Security Audit's DNS over HTTPS checks reading a CleanBrowsing, Twingate, or Vercel address as ControlD.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.1-preview4

> **On-Site Agent update (optional, the v2.11.1-preview2 Agent, unchanged in preview3 and preview4):** Live Traffic's live flows and Live DNS come from the On-Gateway Agent, so upgrade it to see them (History works without it). It only sends flow detail while someone has Live Traffic open. It also carries what Change Control needs from the Agent: it can automatically roll back a Change that inadvertently cuts the Site off. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Fourth preview of v2.11.1. See the [v2.11.1-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview1) for all of the details on Live Traffic, and the [v2.11.1-preview3 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview3) for what came before this one.

Custom Apps lets you name the traffic UniFi Network's DPI only knows by its port, the **PON Status** table shows whether your OLT encrypts your downstream traffic, odi-oss GPON stick support, and a round of security fixes. Plus Live Traffic no longer locks up when you come back to a tab left in the background for a long time.

## Monitoring

### Live Traffic

- **Custom Apps** - name the traffic UniFi Network's DPI does not recognize, by protocol and port, and optionally where it goes or a remote domain or address (Site Admin). An App that is only a bare port, like UDP 21324, is drawn dotted: hover it and **Name This App** fills in the form from that flow.
- **AirPlay** - live flows on TCP 7000 to a Device whose MAC vendor is Apple are named AirPlay.
- **Fix: Live Traffic locking up when you came back to it** - after its tab sat in the background for a long time.
- Also fixed: a **Where It Goes** node moving out from under the pointer before you could click it; the **Flows** card jumping up and down while **Live DNS** filled in; the WAN cards reading 0 bps until the first rates arrived; History naming every Device's mDNS answer to the Gateway "OTHER"; a destination or Client card left at the top left of the next page after following its **Threats** or Client Performance link; a filter preset left unlit when the filters matched it, such as from a link; and a Client's History on Client Performance's **Data / Apps** taking a long time to load on a Site without an On-Gateway Agent.

### ONT Stats

- **AES DS** on the **PON Status** table (SFP Stats and ONT Stats) - whether the OLT encrypts the downstream traffic to your ONT, with two new Alert rules for when that changes: **ONT: AES Encryption Enabled** (Warning) and **ONT: AES Encryption Disabled** (Error). It needs a **Network Optimizer Custom (HTTP JSON)** endpoint that reports AES state.
- **odi-oss GPON firmware (ODI DFP-34X-2C2, Luleey LL-XS2510, and other RTL9601/RTL9602 sticks)** support (#1372, thanks @Optic00). It reads the stick's own Prometheus exporter, so it needs only the stick's address, and it brings in the GPON line counters (BIP, FEC, and HEC) as well as the optics.

## Multi-Site

- **Removing a Site also deletes its floor plans, report PDFs, and InfluxDB buckets** (not a custom bucket name you gave it), and the **Remove** dialog lists them. Anything left behind by a Site removed before this build stays where it is, so remove it by hand.

## Fixes

- **Security hardening** - several fixes in On-Site Agent requests, InfluxDB queries, sign-in sessions, and floor plan images.
- **Fix: "Connection reset by peer" in the log every hour for a UPS Tower, USP-Plug, or USP-Strip** (#1240, thanks @jakerobb for the report) - Network Optimizer kept trying to SSH into these power Devices, which have no SSH, for a reboot reason.
- Also fixed: a chart for an interface or port whose name has a parenthesis in it drawing empty.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.1-preview3

> **On-Site Agent update (optional, the v2.11.1-preview2 Agent, unchanged in preview3):** Live Traffic's live flows and Live DNS come from the On-Gateway Agent, so upgrade it to see them (History works without it). It only sends flow detail while someone has Live Traffic open. It also carries what Change Control needs from the Agent: it can automatically roll back a Change that inadvertently cuts the Site off. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Third preview of v2.11.1. See the [v2.11.1-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview1) for all of the details on Live Traffic, and the [v2.11.1-preview2 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview2) for what came before this one.

More of your traffic named in Live Traffic: the video your ISP serves from its own caches, HomeKit to an IKEA hub, and a WireGuard VPN Client's route from the start. Plus fixes to Change Control's schedule setting, decimal readings on systems set to a comma-decimal region, and Client Performance.

## Monitoring - Live Traffic

- **More ISP cache traffic named** - a stream to a cache node your device looked up before Live Traffic was open reads as its app (YouTube on a Google Global Cache) with the **ISP cache** badge, rather than HTTPS.
- **HomeKit** - a home hub's (Apple TV, HomePod) session to an IKEA DIRIGERA hub reads HomeKit, where UniFi Network's DPI called it Web File Transfer.
- **Fix: a VPN Client route showing as `wgclt1`** - on a Site with a WireGuard VPN Client, until UniFi Network reported one of the tunnel's flows.
- Also fixed: an app UniFi Network's DPI names two ways, like "Apple" and "Apple.com" (Akamai, Adobe, and MSN too), showing as two apps in App and as two rows in Client Performance's **Applications** table; and no Client hover card on **Live DNS** rows.

## Client Performance

- **Live DNS** on **Data / Apps** shows the filters it is narrowed by, and a **Live DNS** link beside the **Live Traffic** card's title jumps down to it.
- Also fixed: on **Data / Apps**, the **Live Traffic** card cutting the rank to "..." from 10 up, and the **Live Traffic** and **Live DNS** cards staying tall with blank rows after a burst; and on **Connection**, roams in the same minute reading out of order (the Time column now shows seconds).

## Change Control

- **Fix: Schedule applies in showed blank and would not save "A time I choose"** (#1376, thanks @Mancolt for the report and the diagnosis) - on **Settings**. The setting is now **Default schedule time**, with **None, I pick a time per plan**, since all it does is pre-fill the **Time** field in Review Plan.
- Also fixed: pressing **Schedule** in Review Plan with a time in the past incorrectly applying the Plan immediately; and date and time fields, like **Daily full snapshot at**, running past the card's edge on an iPhone.

## Fixes

- **Fix: decimal readings wrong on a system set to a comma-decimal region** (#1375, thanks @Bastika07) - on a Windows or macOS install whose region writes decimals with a comma (Germany, for one), Cellular Stats signal values, **Float** Custom OIDs, Client Speed Test results, Cloudflare WAN Speed Test latency, Adaptive SQM's status readings, and **Usage Adjustment (GB)** on Data Usage read wrong. Readings already stored keep the values they were saved with.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.1-preview2

> **On-Site Agent update (optional):** Live Traffic's live flows and Live DNS come from the On-Gateway Agent, so upgrade it to v2.11.1-preview2 to see them (History works without it). It only sends flow detail while someone has Live Traffic open. It also carries what Change Control needs from the Agent: it can automatically roll back a Change that inadvertently cuts the Site off. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Second preview of v2.11.1. See the [v2.11.1-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.1-preview1) for all of the details on Live Traffic.

More of your traffic named in Live Traffic, including the long streams UniFi Network's DPI leaves unnamed and the content your ISP serves from caches inside its own network, plus a hover card for every Client and filter presets you can come back to.

## Monitoring - Live Traffic

- **ISP cache** - a destination served from a content cache inside your ISP's network (Google Global Cache, Netflix Open Connect, Meta FNA, Akamai) carries a badge naming the ISP and its ASN, and searching "ISP cache" lists all of it. It needs the MaxMind GeoLite2 databases (**Settings - Security & Alerts**, **MaxMind GeoIP**), except for Netflix, whose embedded nodes name themselves.
- **More of your traffic named** - a long stream UniFi Network's DPI never named takes the name it gave other connections to the same address, so a YouTube stream reads YouTube rather than HTTPS. Clients on your UniFi VPN Server or on Tailscale read as **VPN Client** or **Tailscale**, and Claude, Backblaze, Ookla Speedtest servers, ICMP, LG webOS TV control, and Network Optimizer's own traffic are recognized.
- **Client hover card** - hover a Client in **Flows**, **Where It Goes**, or a Client filter chip for how it connects, its address, and a link to its Client Performance page.
- **Filter presets** - save the filters, search, and grouping to **1 2 3** beside the filter chips, and the last one you loaded comes back the next time you open Live Traffic.
- **HTTPS keeps its apps** - filtering App to HTTPS keeps the flows on 443 that are named for their app (Apple, Netflix), and takes in QUIC.
- **Fix: a burst of inflated WAN rates right after opening Live Traffic** - on Gateways that don't track connection start times (the On-Gateway Agent update above).
- Also fixed: an empty refresh when you came back to Live Traffic; a Site switch from Live Traffic bringing back a filter you had already cleared, or carrying one that named the old Site's Clients, WANs, or LAN devices; YouTube, FaceTime, Xbox, WoW, AirPlay, and SharePoint spelled as their owners spell them (Client Performance's **Applications** table too); and the **Right Now** app chips on Client Performance - Data / Apps running off the card's edge.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.11.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.1-preview1

> **On-Site Agent update (optional):** Live Traffic's live flows and Live DNS come from the On-Gateway Agent, so upgrade it to see them (History works without it). It only sends flow detail while someone has Live Traffic open. It also carries what Change Control needs from the Agent: it can automatically roll back a Change that inadvertently cuts the Site off. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

**This build also carries Change Control, coming in v2.11.0.** Every configuration Change on your Sites is recorded as it happens, with who made it, which fields moved, and what it did to your Security Audit, and any one of them can be rolled back. The Networks, Wi-Fi, and firewall you got right save as a Template you can roll out to your other Sites. If you're coming from v2.10, start with the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1).

Preview of what's coming in the next patch. See [v2.10.7](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7) for the latest release.

UniFi Network writes a flow's record when the flow ends, so its traffic log can tell you what used your internet, but not what's using it right now. Live Traffic does: every flow through your Gateway, ranked by what's moving now, with where it's going, the DNS lookup behind it, and the Firewall Policy that let it through. Client Performance gets the same view for one Client on a renamed **Data / Apps** tab.

## Monitoring - Live Traffic

- **Live Traffic** - a new page under Monitoring for every flow through your Gateway, traffic between your VLANs included. **Where It Goes** follows each Client to its apps and out its WAN or VPN, and **Flows** opens any connection to a two-minute chart and the DNS lookup behind its destination; click any Client, app, route, or destination to filter the whole page to it. Where UniFi Network's DPI has no name for a flow, the app is named by the domain it went to, and a phone's Wi-Fi Calling, Google Cast, and Midea appliances are recognized from their traffic.
- **Allowed by** - the Firewall Policy that let a flow through. UniFi Network names it once the flow ends; for a flow that is still live, Network Optimizer works it out from your Site's Firewall Policies, domain, Client, and region policies included, and says it can't tell rather than guess when a policy ahead of the match can't be judged.
- **Live DNS** - lookups as they happen, with blocked answers (NXDOMAIN, or the 0.0.0.0 a DNS blocker returns) called out. A Client that goes around your DNS to an outside resolver, DoH, or DoT is flagged as a bypass, and one your Gateway redirects back to your own resolver shows the attempt and where it ended up. **Hide Local** leaves out lookups for names on your own Networks.
- **History** - UniFi Network's own flow records for about the last hour, with a **Timeline** of allowed and blocked flows to pick a window from. It works without the On-Gateway Agent.
- **Live View** - the Bandwidth Hogs card is now **Live Traffic**. With the On-Gateway Agent, **By** splits your WAN by Client, App, Destination, or Route, and a Client's row opens to its flows.

## Client Performance

- **Data / Apps** - the Data tab is now **Data / Apps**, with the Client's own **Live Traffic**, the apps it's using right now at the top of **Applications**, and its **Live DNS**. Without the On-Gateway Agent, Live Traffic shows the Client's History from UniFi Network.
- **Speed** - **Live Throughput** says what the Client is moving through your Gateway, with a link to Data / Apps.

## Threat Intelligence

- **Fix: busy Sites missed flows past the first 1,000 in each collection** - also after downtime, when one collection catches up on many minutes. You may see more blocked flows now, and on a busy Site each collection asks your Console for more.

## Fixes

- **Fix: a stream of lookups for names with your search domain appended** - Network Optimizer's reverse DNS lookups sent them to your resolver, where they showed in its logs.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview21

> **On-Site Agent update (optional, the v2.11.0-preview19 Agent, unchanged in preview20 and preview21):** on an On-Gateway Agent, it hooks Automatic Blocking's rules into the Gateway's firewall exactly once (an older Agent could add a second copy; blocking still worked). It also carries every Agent fix and improvement since v2.10.0. Open **Settings - Multi-Site**, expand your Site, press **Upgrade**, and run the command for your install (on an On-Gateway Agent, **Run It for Me** runs it for you).

Twenty-first preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview20 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview20) for what came before this one.

Re-address Networks now gets Network Devices back to the Console after a move, and the Add a site wizard can connect a Console through an On-Site Agent. Also in this one: Peter-Pon GPON stick support, and fixes for Firmware Rollout's SSH installs, AP Telemetry on a new Site, and the Netgear CM1000.

## Change Control

### Re-address Networks

- **Network Devices that don't reconnect get set-inform over SSH** - after the move, and an Alert gives the command for any Network Optimizer could not reach. The dry run names the Devices that may need it, where it used to ask you to point the Inform Host first.
- **A UniFi OS Server's Inform Host override follows the Console** - with the override off, the Plan turns it on at the Console's new IP, just before the Console's Network moves.
- Also fixed: the Default Network showed as "Untagged" where it is VLAN 1.

### Snapshots

- **Fix: with the Console unreachable, Compare against Now showed every object deleted** - Compare, Take Snapshot, a Template from the live config, and every other action that reads it (Re-address Networks and Set Up Zones included) now say "Could not read the live config." instead.
- Also fixed: an action's error showed at the bottom of the tab or in the error bar, where it now shows next to its button; and on UniFi Network 11.1 the YAML view showed an unchanged value as removed and re-added.

### Review Plan

- Also fixed: switching Sites on Review Plan opened a different Plan, or none, where it now opens Change Control on the new Site.

## Multi-Site

- **Connect Through an Agent** - the Add a site wizard's Console step can set up the Site's On-Site Agent first and then sign in to the Console through it, for a Console Network Optimizer cannot reach directly.
- **Fix: "The SSL connection could not be established"** (Multi-Site Agent) - while a Site's Agent tunnel was reconnecting, which takes a second or two.

## Firmware Rollout

- **Fix: an SSH install recorded the UniFi Network update as refused while it installed** - every SSH start waited out its 60-second timeout. The page now shows **Rollout Starting** once the start passes its checks, where it sat on **Clear to Deploy?**.
- Also fixed: when the backup before an SSH install failed, the rollout's note promised UniFi's own backup, which an SSH install skips.

## Monitoring

### ISP Health

- Also fixed: the **Tracing now** banner showed for an Acknowledged finding's Target while it traced.

### Cable Modem Stats

- **Fix: "Could not reach" on a Netgear CM1000 with firmware V7.01.01** - that firmware signs in through the Netgear Genie form, so the modem's username and password are needed now (#1369, thanks @tweexter for the traces).

### ONT Stats

- **Peter-Pon GPON firmware (FS.com GPON-SFP-ONT-MAC-I, Huawei MA5671A, and other Lantiq PEB98035 sticks)** support (#1368, thanks @micallan17 for the provider spec and the web UI capture, and turboleak1482 for the firmware).

## AP Telemetry

- **Fix: AP Telemetry saved no per-client Wi-Fi data on a Site whose InfluxDB buckets were never set up** - turning it on now creates them, or AP Telemetry and Wi-Fi Optimizer warn with a link to Monitoring.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview20

> **On-Site Agent update (optional, the v2.11.0-preview19 Agent, unchanged in preview20):** for an On-Site Agent on a UniFi gateway, upgrade it so Automatic Blocking's rules are hooked into the gateway's firewall exactly once (an older Agent could add a second copy; blocking still worked). From before preview18 it also lets traces from each WAN vantage on a Multi-WAN site run (Path Localization's included) without traceroute installed on the gateway. On an Agent older than preview11 the update also gives Path Localization's traces 5 probes per hop (an older Agent still traces, at 3), and from before preview6 it lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command.

Twentieth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview19 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview19) for what came before this one.

This one is mostly Wi-Fi Optimizer: recommendations that say what to do about a busy radio and are fair to a 2.4 GHz band that is busy everywhere, and your own APs moved out of Neighboring Networks onto a card of their own. Upstream Path Discovery stops pausing good targets after a run on a busy WAN, and a route change no longer scores as Path Congestion.

## Wi-Fi Optimizer

### Overview

- **One busy-radio issue per radio, judged on the last hour** - it says how busy the radio was on average and at its peak, how much of that was other networks and how much its own clients, and gives one action for the cause: a quieter channel from the Channel Recommendation, or moving fixed devices to a less busy AP with **Lock to AP** in UniFi Network. A radio with no clients raises none, and it links to that radio's utilization for the hour.
- **Channel Health scores a radio against the quietest channel it could use** - a 2.4 GHz band that is busy on every channel no longer costs points, so expect **Wi-Fi Health** to rise on sites where it is. Co-channel overlap on 2.4 GHz counts only past what three channels force.

### Channel Recommendation

- **Score colors are set per band** - a score that is ordinary on a crowded 2.4 GHz band no longer reads as poor, 5 GHz turns yellow later, and 6 GHz is held to a stricter bar. Each color matches the score as shown.

### RF Environment

- **Site Access Points** - your own APs as your other APs hear them, on a card of their own, with mesh backhaul and UniFi Auto-Link named; they no longer show in Neighboring Networks or count toward channel load. A neighbor's UniFi AP now counts as a neighbor, so Channel Recommendations can change where one is in range.
- **Click an AP name to see only what that AP hears** - in Neighboring Networks and Site Access Points, with a chip on the card to clear it.
- **Recommendations count what your AP on that channel hears** - **Channel {ch} is congested** counts only networks that AP hears loud enough to slow it, and names a quieter channel only when one exists; **Wide channel usage detected** shows only for one of your 80 MHz or wider radios that strong neighbors overlap, and links to the Channel Recommendation.
- Also fixed: the Overview's **Channel Recommendations** card kept the plan from before **Apply Recommended Channels**.

## Monitoring

### Network Performance

- **Fix: Upstream Path Discovery paused good targets after a run on a busy WAN** - automatic runs now wait for a quiet WAN, and a manual run warns first ("The WAN is busy right now ...") with **Run Anyway**. A target that stops answering is paused only after three automatic runs, and resumes when it answers again.

### ISP Health

- **Fix: a route change scored as Path Congestion** - a rise in RTT with no loss and steady jitter is a **Path shift** now, with no score impact, including a second target whose step came later in the episode. Path shifts shade blue on the charts and hide with the **Path shift** filter.
- **Acknowledge a recurring path finding that can't be pinned on a hop** (Site Admin, one destination network) - it moves to an **Acknowledged** tab on **Findings** and stays scored, and its episodes stop raising the banner at the top of ISP Health and leave **Path & Congestion Events** and the chart for an **Acknowledged** filter. It shows again if another target joins it, its last clean router changes, or it starts costing points; degradation across several networks never offers it.
- **Fix: heavy WAN load blamed on your ISP's nearest hop** - when every path slowed together under your own load but one far path slowed more, ISP Health showed **Congestion** on the ISP's nearest hop and said other paths "stayed clean". It reads as **Loaded Latency** now.

## Firmware Rollout

- **Fix: a UniFi Network update failed with "curl: (22) The requested URL returned error: 404"** - on a Console not itself offering that Early Access build. A Network update is planned only when a download for that Console's platform is known, and otherwise ends as not installed, which the **Firmware Rollout Complete** alert now says.
- **History pages** - every rollout is listed, 20 to a page, where it stopped at the newest 20. A rollout you stopped reads **Stopped** there and on its steps, and its report says so instead of claiming it is still soaking.

## Change Control

- **Site Health weighs Wi-Fi by the hour's wireless clients** - one poor client among four costs about half what it did, and stored hours are rescored.

### Review Plan

- **A WAN change on a site without an On-Site Agent is a possible Lockout** - its type, address, VLAN, zone, or whether it carries traffic shows on the Impact card and asks for the site's name, where it read "No security regressions or lockout risks". A plan that moves a WAN out of the External zone is refused.
- Also fixed: renaming a network listed each of its Security Audit issues as a fix and a regression to accept; **No gateway provision** shown on every network write; labels that read "Lte" or "Ssid" where UniFi Network says LTE and SSID; a template, restore, or Migrate from another site could write that site's LTE/5G backup modems; and the **WAN Latency** and **WAN Loss** lanes broke on windows between idle and loaded.

## Date & Time

- **ISO 8601 dates** - 2026-11-03 is a third choice under **Your date format** and **Default date format**, and tables, alerts, charts, and PDFs follow it.

## Security Audit

- **Fix: firewall checks on a WAN whose zone does not exist** - where a WAN's UniFi Network settings name a firewall zone that does not exist (the **Gateway Firewall** check notes it), the firewall checks now treat that WAN as External.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview19

> **On-Site Agent update (optional, the v2.11.0-preview19 Agent):** for an On-Site Agent on a UniFi gateway, upgrade it so Automatic Blocking's rules are hooked into the gateway's firewall exactly once (an older Agent could add a second copy; blocking still worked). From before preview18 it also lets traces from each WAN vantage on a Multi-WAN site run (Path Localization's included) without traceroute installed on the gateway. On an Agent older than preview11 the update also gives Path Localization's traces 5 probes per hop (an older Agent still traces, at 3), and from before preview6 it lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command.

Nineteenth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview18 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview18) for what came before this one.

Signal history is new in this one: the last 24 hours behind the Dashboard's Cable Modem, ONT, and Cellular Stats readings, and the last hour behind Live View's tiles. Live View's ISP numbers now read the access floor, as ISP Health does, and the Security Audit checks that your gateway enforces the firewall configuration UniFi Network shows.

## Dashboard

- **Signal history behind Cable Modem Stats, ONT Stats, and Cellular Stats** - the last 24 hours of downstream SNR, Rx optical power, or signal quality sits faintly behind the reading, on the gauge's own scale and colors. Hover the card and the gauge slides right, with the line running into it at the reading's level.
- **RSRP history in the 5G NR and LTE boxes** - hover either box for that connection's last 24 hours of RSRP.
- **Cellular Stats' lit signal bars take the signal's grade color** - where they were always green.
- **The ONT Stats gauge spans the readings a working link shows** - -28 to -6 dBm on PON (was -34 to -2), so a change of under a dB shows on the gauge and in its history. The colors sit where they did, and a reading past either end pins there.

## Monitoring

### Live View

- **Last-hour history behind the ISP, Transit, and Gateway tiles** - RTT, loss, CPU, memory, and temperature sit faintly behind each tile's value; hover to bring the line forward. The RTT and loss tiles also open Network Performance on the last hour now, where they opened on 15 minutes.
- **ISP RTT and ISP Loss read the access floor, as ISP Health does** - the lowest RTT across your access hops, so one hop's slow replies no longer raise them. The WAN live chart's RTT and Loss lines take the same floor for their ISP half.

### ONT Stats

- **Fix: an ONT reboot left no mark on the ONT Stats charts** - nor on SFP Stats for that ONT's module.

## Security Audit

- **Gateway Firewall** (Gateway SSH) - the audit reads the gateway's own firewall and checks it against UniFi Network: each WAN and network sits in its zone, every enabled firewall policy is on the gateway, and disabled ones are gone. It also notes a WAN whose UniFi Network settings name a firewall zone that does not exist, and says whether the gateway still treats it as External.
- **Automatic Blocking on the gateway** - where an On-Site Agent on the gateway runs Automatic Blocking, the same check confirms its rules are hooked in once, unchanged, and holding the blocklist.

## Fixes

- **Fix: Review Plan showed "WAN ... changes on a site reached through the On-Site Agent" for a WAN that carries no traffic** - editing UniFi Network's unused default WAN profile on an agent site asked you to confirm a Lockout it cannot cause. A change that can move traffic onto that WAN (enabling it, its failover priority or load balancing) is still a Lockout.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.7 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.7)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview18

> **On-Site Agent update (optional, the v2.11.0-preview18 Agent):** for a Multi-WAN site with an On-Site Agent on its UniFi gateway, upgrade it so traces from each WAN vantage run (Path Localization's included) without traceroute installed on the gateway. On an Agent older than preview11 the update also gives Path Localization's traces 5 probes per hop (an older Agent still traces, at 3), and from before preview6 it lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command.

Eighteenth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview17 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview17) for what came before this one.

Date & Time is new in this one: pages read each site's own time zone, you can pick your own zone and format, and alerts carry the site's time, labeled. It also picks up the fixes coming in v2.10.7.

## Date & Time

- **Times on each site's own clock** - pages read each site's time zone from its UniFi Console, where before they followed the server's. Charts follow it too, with time axes labeled at an even spacing that always names the day or month change.
- **Your own time zone and format** - choose a time zone, 12- or 24-hour time, and month or day first on your account's **Security** page. A Global Admin sets the **Default time zone**, **Default time format**, and **Default date format** for everyone in **Settings - Application**.
- **Alerts carry the site's time, labeled** - alerts, digests, Firmware Rollout alerts, and the stored Security Audit PDF name the zone they print, and alerts and digests use the default time and date format.
- **Fix: site schedules ran on the server's clock** - on an install whose time zone differs from a site's, Adaptive SQM's scheduled speed tests counted against ISP Health, and Data Usage billing cycles started at the server's midnight.

## Firmware Rollout

- **Clear to Deploy?** (also coming in v2.10.7) - while a rollout waits for its start, who is using the WAN right now, across every WAN, so you can decide on **Deploy Now** right there.
- **Fix: the Firmware Rollout Scheduled alert kept the original start after Postpone 24h or Set Time** (also coming in v2.10.7) - and so did an open Firmware Rollout Starting Soon alert.
- **Fix: a critical alert already open when a rollout was scheduled postponed it every window** (also coming in v2.10.7) - until someone acknowledged or resolved it.

## Monitoring

### Device Stats

- **WAN Throughput** - select only your gateway and a **WAN Throughput** chart appears below Memory, with download and upload summed across every WAN.

### ISP Health

- **Access latency reads every access hop** (also coming in v2.10.7) - one access hop's slow replies no longer dip your ISP score, and **ISP Network** shows the result as an **Access floor** row. Site Health takes the same floor, so its past hours rescore once.
- **Fix: a route change showed twice in Path & Congestion Events** (also coming in v2.10.7) - as its Path shift and as a Congestion row that lowered Transit Health.
- Also fixed (also coming in v2.10.7): a long Path & Congestion Events episode opened again after a restart; and an episode that only got slower read as lost packets.

### SFP Stats

- **Device events on the charts** (also coming in v2.10.7) - with only one device's modules shown, the charts mark its reboots, health check actions, and alerts, as on Device Stats.

### Starlink Stats

- **Fix: "dish reports a fault" alerts for lower_signal_than_predicted long after the weather had passed** (also coming in v2.10.7) - while loss, outages, obstruction, and signal all read normal. A Starlink alert you had resolved also came back as new after every Network Optimizer restart.

### Traceroute

- **Fix: "Source-bound traceroute needs the native traceroute binary (Linux/macOS)"** (also coming in v2.10.7) - on every trace from a Multi-WAN vantage on a UniFi gateway's On-Site Agent, Path Localization's included. It needs the v2.11.0-preview18 Agent.

## Threat Intelligence

### Blocking

- **Fix: a Critical "reached a listed address" alert for traffic an exception allows** (also coming in v2.10.7) - a connection that an Automatic Blocking exception lets through to an address on a public block list still raised the Critical Public Block List alert.

### Web Application Firewall

- **Fix: a page sometimes stayed blank behind the Web Application Firewall in Block** (also coming in v2.10.7) - for example right after switching sites. netopt-waf 1.0.4 fixes it, and the Web Application Firewall page offers the update.

## UniFi Console Connection

- **Fix: a UniFi Console that stopped answering stayed disconnected until Network Optimizer restarted** (also coming in v2.10.7) - on a site with Monitoring turned off, connected directly rather than through an On-Site Agent.

## AP Telemetry

- **AP Agent updates go out across a large site in one pass** (also coming in v2.10.7) - several access points at a time, and a busy site no longer holds up the others.

## Performance Tweaks

- **UniFi OS 6.0.17 EA on the UXG line** (also coming in v2.10.7) - supported, live-verified on a UXG-Fiber and verified against the UXG-Max 6.0.17 firmware image.

## Fixes

- **Fix: password managers filled your login into Settings forms** (also coming in v2.10.7) - such as the InfluxDB, modem, and sign-in provider fields, and Identity's add-user and reset-password fields.
- **Go and Alpine security updates** (#1345, also coming in v2.10.7) - the Go binaries we ship move to Go 1.27, and the speed test image picks up Alpine's brotli, curl, and expat fixes. Your access points get the rebuilt AP Agent once after the upgrade.
- Also fixed (also coming in v2.10.7): **Disconnect** in UniFi Console Connection left its session open on a UniFi OS Console until it expired; a reload or a site switch brought back the time window or investigation a Network Performance link had opened, after you had moved off it; switching sites (Multi-Site) carried the old site's WAN, device, or client selection onto the new one; a server restart during an AP Agent update left that access point without its AP Agent until the next pass; and alert times in a **Webhook** digest carried no UTC marker, so a receiver could read them as local time.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview17

> **On-Site Agent update (optional, the v2.11.0-preview11 Agent, unchanged in preview12-17):** upgrade it so that Path Localization's traces from an On-Site Agent use 5 probes per hop (an older Agent still traces, at 3): open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you haven't updated since before preview6, this one also lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection.

Seventeenth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview16 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview16) for what came before this one.

A fast follow to preview16: the update notice named v2.11.0-preview9 as the newest preview, and On-Site Agents on preview9 or preview10 were never offered their upgrade. Below are preview16's notes with that fix added, plus a clearer Security Audit finding for an allow matched only by its source port.

## Fixes

- **Fix: "Preview Available: v2.11.0-preview9" on newer builds** - with **Receive pre-release update notifications** on (the default), preview9 read as newer than preview10 and every preview after it.

## Multi-Site

- **Fix: an On-Site Agent on v2.11.0-preview9 or preview10 was never offered the upgrade** - **Settings - Multi-Site** shows **Update available** for it now.

## Monitoring - ISP Health

- **Fix: Path Localization episodes opened on a Starlink WAN's own swings** (also in v2.10.6) - when the Starlink link itself rose (peak load, a PoP change), a few targets crossed their line before the access hop did, and an episode opened as though the problem were out on the path.
- **The hop table reads each trace** (also in v2.10.6) - **RTT (normal → during)** has a bar per trace, amber where the hop was slower, so a slowdown that comes and goes shows where it starts instead of reading as no change. When only hops slowing in the same traces as the destination place the start, the verdict says it could be on the return path.
- Also fixed: on a site with an On-Site Agent, a restart during an episode's first minutes traced from the Network Optimizer server instead of the Agent (#1343); a hop's normal RTT could read above most of its own traces on a jittery link; and an episode that had used its traces still said it was tracing.

## Security Audit

- **Fix: false firewall findings from a Block Invalid rule or an ICMP-only allow** (also in v2.10.6) - a block on invalid packets only made every allow below it between the same zones a **Firewall: Ineffective Allow Rule** finding, and one toward the internet could raise the **Firewall: Missing** findings for UniFi cloud, firmware download, and AFC access. An ICMP or ICMPv6 allow into the Gateway zone above a broader block also read as a **Firewall: Rule Order Issue**.
- **Fix: a scheduled Security Audit saved a low score when the UniFi Console connection dropped partway through** (also in v2.10.6) - the firewall rules and port profiles it couldn't read were scored as missing, so the score stayed down until the next run. An audit that loses the connection now saves nothing, and a scheduled one tries again a few times before it reports a failure.
- **A Firewall: Rule Order Issue on an allow matched only by its source port says what it lets past** (also coming in v2.10.7) - such as an mDNS reply rule from port 5353 into the Gateway zone, which admits any port and protocol from that port. It now says to set the allow's protocol and destination port (UDP, destination port 5353 for mDNS), and costs 2 points instead of 5, since the sender has to know the port.

## Performance Tweaks

- **UniFi OS 6.0.17 EA on the UCG line** (also in v2.10.6) - supported, verified against the UCG-Fiber 6.0.17 firmware image.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview15

> **On-Site Agent update (optional, the v2.11.0-preview11 Agent, unchanged in preview12-15):** upgrade it so that Path Localization's traces from an On-Site Agent use 5 probes per hop (an older Agent still traces, at 3): open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you haven't updated since before preview6, this one also lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection.

Fifteenth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview14 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview14) for what came before this one.

A search for Change Control - Edit that covers every collection and takes the names you'd use for a setting, not only UniFi's field names. Plus a fix for a false **Possible lockout** on some gateway blocks.

## Change Control

### Edit

- **Search** with the icon beside **Collections**: it finds field names and values in every collection as you type, shows each collection's matches in the list, and steps through them across collections, opening any folded object a match sits in.
- **Search by the names you use**: VLAN finds networks, SSID finds WLANs, 5 GHz finds UniFi's na radio settings, DHCP reservation finds fixed_ip, and bw160 finds a 160 MHz channel width.

### Review Plan

- **Fix: "Possible lockout" on a block into the Gateway zone from a zone Network Optimizer doesn't manage from** (IoT or Cameras, say), sourced every address except a group. Set Up Zones' copies of such a block raised it, and so did a rename in Edit, including when the Network Optimizer host has an address on that zone's network.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview13

> **On-Site Agent update (optional, the v2.11.0-preview11 Agent, unchanged in preview12 and preview13):** upgrade it so that Path Localization's traces from an On-Site Agent use 5 probes per hop (an older Agent still traces, at 3): open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you haven't updated since before preview6, this one also lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection.

Thirteenth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview12 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview12) for what came before this one.

Change Control's editor marks your edits and can forget a client, and its safety checks and Restore get fixes. Plus the v2.10.6 work so far: a Console Access check in Security Audit and a Client Speed Test fix.

## Change Control

### Edit

- **Edited lines are marked** in the gutter and along the scrollbar, and the **N edited** badge steps through them.
- **Removing a client forgets it in UniFi Network**, and so does a Roll Back or Return to Baseline to before it had a name, note, or fixed IP. Restore never forgets a client.
- **Fix: Back from Review Plan lost every edit** in the editor.
- Also fixed: Tab below a Read-only object pulled the line into it, with no Shift+Tab to undo it.

### Review Plan

- **Type the site's name to confirm a lockout**, once per plan, instead of every device's name.
- **A firewall change that cuts a network off the internet needs acknowledging**, since the commit-confirmed watch can't catch it.
- **Fix: "Commit-confirmed: 5 minutes" with only non-WAN items ticked** - an unrelated internet blip could revert the apply.
- Also fixed: a false "Firewall: Ineffective Allow Rule" regression when a plan added a policy next to an allow, such as Threat Intelligence's exceptions; "Partial: Not applied by UniFi: Dev ID Override, Fingerprint Override" when a plan set a client's device type; networks set to Auto in UniFi Network turning Manual after a plan that wrote a firewall zone (Set Up Zones, Roll Back, Return to Baseline); and "Network X: Setting Preference did not land" after a Roll Back recreated a network.

### Migrate / Restore

- **Fix: Re-address Networks reverted itself while network devices moved** to their new management network addresses. It alerts instead now, as it already did for the UniFi Console's own network.
- **Fix: "api.err.NetworkCantBeRemovedFromDefaultZone"** when a Restore or Return to Baseline ran on a site with a network added since the snapshot.

### Changes

- Also fixed: "No incidents in the 2 hours after" above a listed WAN incident; a change made in UniFi Network minutes after a Network Optimizer apply could go unrecorded; and a plan's policy delete or client edit was credited to "Network Optimizer", not the plan.

### Overview

- Also fixed: a deleted network kept a DNS: Inconsistent Configuration regression in Needs Attention.

## Security Audit

- **Console Access** (also coming in v2.10.6, #1342) - flags API Keys and Local Admin accounts unused for 7+ days, Critical after 30. It runs only when your UniFi Console Connection can read them.

## Client Speed Test

- **Fix: a false New High Score after a device's IP address changed** (also coming in v2.10.6).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview12

> **On-Site Agent update (optional, the v2.11.0-preview11 Agent, unchanged in preview12):** upgrade it so that Path Localization's traces from an On-Site Agent use 5 probes per hop (an older Agent still traces, at 3): open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you haven't updated since before preview6, this one also lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection.

Twelfth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview11 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview11) for what came before this one.

Change Control fixes for YAML uploads: a download uploaded back unchanged, or a file saved before the site's zones changed, no longer fails with errors that block Review Plan. Plus the v2.10.6 work so far: Throughput history on Client Performance.

## Change Control

### Edit

- **Fix: errors blocked Review Plan on a Download YAML uploaded back unchanged** - 242 on one site.
- **Fix: "managed by UniFi", "built into UniFi", or "creates return traffic only with action ALLOW" refused an older file** when the site's zones or subnets had changed since it was saved.
- **Fix: "Port: None to <profile>" on every switch port with a port profile** after an unchanged upload, which also marked Settings, Devices, and Clients edited.
- Also fixed: a port profile reference written as `port`, which read as the port number (it is `port_profile` now, and older files still upload); a plan that failed at apply with no reason given when a custom DoH server name had a space; and "still used by" warnings when one upload deleted a zone and the policies in it.

### Review Plan

- **Fix: "Partial: Not applied by UniFi" on a change that did apply**, such as a switch port rename.

### Changes

- **Fix: empty WAN Latency and WAN Loss lanes** on a site where Upstream Path Discovery found no ISP hop, such as behind CGNAT.
- **Fix: hovering or clicking a Timeline marker in a tight bunch picked the one to its left.**

## Client Performance - Speed

- **Throughput history** (also coming in v2.10.6) - the Throughput card gets its own range next to Live, from 1h to 30d: average and peak, the measured WAN share, and the client's speed tests as marks that open their result in **Test Results**. **WAN** shows the WAN traffic alone. The page's time filter now heads **Speed Tests**, the only thing it ever applied to, and follows the card's range.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview11

> **On-Site Agent update (optional, the v2.11.0-preview11 Agent):** upgrade it so that Path Localization's traces from an On-Site Agent use 5 probes per hop (an older Agent still traces, at 3): open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you haven't updated since before preview6, this one also lets the agent automatically roll back a Change Control change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds behind a reverse proxy that closes its connection.

Eleventh preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview10 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview10) for what came before this one.

Path Localization on ISP Health, which traces the route to a degrading destination while it happens and says where the problem first shows up, and top issues on the Dashboard's Sites panel that open the page to investigate them. Adaptive SQM gets an experimental CAKE download shaper (thanks @Optic00). Plus the v2.10.6 work: a sign-out that ends the login on the server, and ControlD detection in Security Audit.

## Monitoring - ISP Health

- **Path Localization** (also coming in v2.10.6, #1334) - when one destination degrades while the rest of your connection stays clean, Network Optimizer traces the route to it every minute from the vantage that measures it, and says where the problem first shows on the way there, or that it's most likely on the return path into your ISP. A banner at the top names it while it's tracing and gives the verdict after. Each one is a **Path & Congestion Events** row with a hop table, a **Re-run** in Network Tools, and a link to the target on Network Performance, and the PDF carries them too.
- **Path Congestion lowers Transit Health** (also coming in v2.10.6) - an episode across two or more destination networks now costs Transit Health by how long, how broad, and how deep it ran, and when. A nightly two-hour episode across half your networks costs about 15 to 18 points of Transit Health (about 6 overall), so a site with evening congestion will see its score drop. It shows as a **Path Congestion** row under Transit Health.
- **Traceroute Result** in Network Tools reads like the hop table (also coming in v2.10.6): Network (the hop's ASN), Loss, RTT min / avg, and Return hops when the vantage reports them.

## Dashboard

- **Sites** (Multi-Site) - a site's top issue opens the page to investigate it, on that site: Internet issues on ISP Health, Wi-Fi on the Wi-Fi Optimizer, offline devices on Device Stats, and LAN loss on Network Performance with the LAN scope on.

## Adaptive SQM

- **CAKE download shaper (experimental)**, per WAN - replaces UniFi's download queue with CAKE for fair shares per device: in testing, a 1-flow device next to an 8-flow device went from 10% of the link to 37%. UniFi QoS rules don't apply to that WAN's download (its upload and other WANs keep them). (#1335, thanks @Optic00, who also worked out the CAKE options that let it run at full rate with hardware offload on.)
- **Fix: Adaptive SQM's last rates kept shaping after Remove Adaptive SQM**, until UniFi happened to rebuild its queues. **Remove Adaptive SQM**, or a deploy that turns CAKE off or drops a WAN, now puts UniFi's own Smart Queues back. That drops packets on every WAN for about a second, and the first deploy after upgrading does it once.
- **Steadier rate at a line's limit** - the latency loop no longer cuts and recovers every minute when the line is at its ceiling. A one-off spike still recovers on the next run.

## Security Audit

- **Fix: ControlD on the gateway was never detected** (also coming in v2.10.6, #1330, thanks @truffshuff), so the DoH finding didn't give it ControlD's neutral treatment.

## Identity

- **Signing out ends that login on the server** (also coming in v2.10.6), so a copy of the cookie stops working too. **Keep me signed in** now stays signed in while you use it, and ends after 30 days unused (was 14).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.5 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.5)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

Something broke on this preview, or need a hand switching to it? Tell me in `#previews` on the [Network Optimizer Discord](https://discord.gg/pHrmzbBCY3). Confirmed bugs and feature requests go to [GitHub Issues](https://github.com/Ozark-Connect/NetworkOptimizer/issues).

## 2.11.0-preview10

> **On-Site Agent update (optional, the v2.11.0-preview6 Agent, unchanged in preview7-10):** if you'll apply Change Control plans on a site behind an On-Site Agent, or the agent sits behind a reverse proxy that closes its connection, upgrade it so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on an earlier preview, this one only adds the faster reconnect (and the IPv4 fallback, if you updated on preview1 or preview2).

Tenth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview9 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview9) for what came before this one.

DNS checks per network in Security Audit, with guest networks held to the same bar as the rest, zone plans that apply more cleanly on sites behind an On-Site Agent, and each site's Firmware Rollout on the Dashboard's Sites panel. Plus the v2.10.5 work: UDR-5G-Max cellular support, speed test alerts that watch both directions, and a fix for Settings going blank on some Consoles.

## Change Control

### Review Plan

- **A Reorder step shows where policies move** - the same before-and-after neighbors **Changes** shows, and a policy the plan adds is shown where it lands. Plans saved before this build show the step as before.
- Also fixed: no plan could be built on a UniFi Console whose firewall policy list repeats a policy; a reorder refused with "api.err.FirewallPolicyNotFound" when the plan also moved one of its policies; a **Return to Baseline** right after a zone apply that never finished its reorders; and a **Roll Back** built while the gateway was still provisioning (a plan that writes to the gateway waits for it now, and says so when it stays busy).

### Migrate / Restore

- **Set Up Zones mutes device offline and reboot alerts** while its zone writes apply. The Console's own alerts still come through.
- **Fix: Set Up Zones read every per-zone copy of a gateway block as a lockout** on a site with an On-Site Agent on its gateway.
- **Fix: the Re-address dry run left out a quiet client with its address set on the device** when it also had a reservation, so the plan never told you to change it.

### Site Health

- **Fix: a few minutes of packet loss sank Site Health for the whole hour** - during a big download, or when your LAN lost packets too, which was blamed on the ISP. Past hours recalculate in the background after the upgrade.
- **Loss while your gateway is maxed out is the gateway's**, not the ISP's: the top issue names the WAN rate and the gateway's CPU at the time.

### Changes

- Also fixed: the timeline stopped at the moment you opened it instead of following Site Health as the current hour updated; and the **WAN Latency** and **WAN Loss** lanes put a full-rate download on the idle line.

## Dashboard

- **Sites** (Multi-Site) shows each site's Firmware Rollout - a pill ("Rollout running", "Rollout paused", "Rollout complete") on any site with a rollout scheduled or in progress, or one that finished in the last 24 hours. It opens Firmware Rollout on that site, or the finished rollout's report. A site with a rollout running or starting within 24 hours sorts above degraded sites.

## Security Audit

- **DoH is checked per network**, like DoT and DoQ - a block on one zone no longer counts for the whole site, the DoH row reads **Partially Blocked** with the networks it misses, and **Fix it for me** covers the gap.
- **Guest and Hotspot networks get DNS control like any other network**, in the audit and in **Fix it for me**. UniFi's own Hotspot blocks only hold until a guest is authorized, so they don't count as DNS coverage. To leave guest networks out, turn on **Allow Guest / Hotspot Public DNS** in the **Security Audit** settings.
- **Fix: Firewall: Gateway Management Exposed with no reason given** (also coming in v2.10.5) when a block rule covered the gateway's management ports on that network's own gateway address only (#1329, thanks @PDubya56). The finding names that rule and counts as Recommended with a smaller score impact.
- Also fixed: **Fix it for me** added a redundant DNS block for a network with Internet Access off; and a network merely named like a guest network was treated as one.

## Monitoring - Cellular Stats

- **UDR-5G-Max** support (also coming in v2.10.5, #1336) - **Scan for Modems** finds its built-in modem, which polls with your **Gateway SSH** credentials. We built it from the UniFi OS firmware image rather than a live unit, so it hasn't been tested on real hardware yet: if you have one, please let us know how it goes on #1336.

## Alerts & Schedule

- **Fix: speed test regression alerts only watched one direction** (also coming in v2.10.5) - a To Device or upload drop never raised one.
- **WAN Speed Test: Degradation turns itself on** at a site's first successful WAN speed test (also coming in v2.10.5), unless you turned it off or edited it. A **Client Speed Test: Regression** rule joins the defaults, off.

## Multi-Site

- **Fix: saw-tooth latency charts after every restart** (also coming in v2.10.5) on a site with two On-Site Agents, which both collected for about a minute. When the collecting Agent dropped, the other also took up to a minute to take over.

## Fixes

- **Fix: Settings went blank right after opening** on a UniFi Console whose firewall policy list repeats a policy (also coming in v2.10.5, #1333, thanks @chewthrudacord).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview9

> **On-Site Agent update (optional, the v2.11.0-preview6 Agent, unchanged in preview7-9):** if you'll apply Change Control plans on a site behind an On-Site Agent, or the agent sits behind a reverse proxy that closes its connection, upgrade it so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on an earlier preview, this one only adds the faster reconnect (and the IPv4 fallback, if you updated on preview1 or preview2).

Ninth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview8 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview8) for what came before this one.

Two Change Control attribution fixes after UniFi OS upgrades, plus the v2.10.4 fixes that landed after preview8: Security Audit and monitoring checks for a site behind an On-Site Agent run through the Agent now.

## Change Control

### Changes

- **Fix: after a UniFi OS upgrade, a change on the gateway showed another network's CIDR, DHCP range, and VLAN**, with nothing changed in any network.
- **Fix: what UniFi changed on a device during its firmware upgrade read Unattributed**, where it now reads "UniFi (likely)".
- **Fixed and improved several cases around Set Up Zones** - now ready for real world testing, tested in a production environment with fairly complex Zones/Network segregation. Feature now correctly splits and migrates firewall rules and their destinations and sources to the new Zones, instead of just pausing them like in UniFi Network. Now also eliminates redundant firewall block rules that aren't needed after Zone segregation.
- **Attribution of "Who"** on Changes is now correct on all tested UniFi Network updates, instead of leaving Unattributed.
- **YAML downloads** now work from iOS / PWA

## Security Audit

- **Implement fixes with two clicks** - right from Security Audit results, now there's the option to make quick fixes for DNS blocking/redirection issues, taking you right to a Change Control plan with the fix, tailored to match your existing firewall rules if applicable.
- **Fix: third-party DNS went undetected on a site reached through its On-Site Agent** (also in v2.10.4) - Pi-hole, AdGuard Home, Technitium, a custom management URL, and the NextDNS and ControlD checks run through the site's Agent now.

## LAN Speed Test

- **Fix: a device added by hostname kept showing an older failed test** in **Other Device Speed Test** after a newer test passed.

## Multi-Site

- **Fix: some checks ran from the Network Optimizer server instead of the site's On-Site Agent** (also in v2.10.4) - a custom OID's **Test** on a main site whose Agent handles its collection, and hostname lookups for a speed test's network path and a latency target's LAN check.

## Monitoring - Setup

- **Fix: a Monitoring Interfaces deploy blocked because the address was already in use gave no reason** (also in v2.10.4), and on a site reached through its On-Site Agent the check never blocked at all.

## Wi-Fi Optimizer - Client Stats

- **Fix: Client Stats broke on the 1W and 1M filters** (also in v2.10.4).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview8

> **On-Site Agent update (optional, the v2.11.0-preview6 Agent, unchanged in preview7-8):** if you'll apply Change Control plans on a site behind an On-Site Agent, or the agent sits behind a reverse proxy that closes its connection, upgrade it so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on an earlier preview, this one only adds the faster reconnect (and the IPv4 fallback, if you updated on preview1 or preview2).

Eighth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview7 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview7) for what came before this one.

Mostly Edit: add objects right in the editor, firewall policies grouped by zone pair with their order, and templates that apply to each site as a delta. Long pages also get an **On this page** index.

## Change Control

### Edit

- **+ Add** for WLANs, networks, port profiles, firewall policies and zones, groups, and Local DNS records.
- **Firewall policies grouped by zone pair**, each showing its place in the pair, with arrows to move it.
- **Read-only** labels on UniFi's predefined objects and Network Optimizer's own, which can't be edited here.
- Also fixed: a Firewall Policies edit on a large site never counted; Edit froze for seconds after an upload far down a large collection; and a subnet written as the network's own address (192.168.30.0/24) failed at apply.

### Snapshots + Templates

- **Templates apply as a delta**, matched to each site's own objects (a network by name before VLAN ID).
- **Replace each site's PPSKs**, or add the template's PPSKs alongside each site's own.
- **Fix: a template, or a Restore from another site, copied the source site's identity** (Site Magic keys, Console name).
- Also fixed: a template failed on UniFi's predefined policies ("... share the name"); creating a WPA3 or 6 GHz WLAN failed; and **Compare**'s YAML view showed a one-field change as two WLANs swapped.

### Changes

- **Change detail** shows moved firewall rules with their neighbors, Security Audit impact first, and **Made by**.
- **Fix: changes made in UniFi Network read Unattributed** - creating an SSID, or reordering firewall policies. An edit made there right after a plan was credited to the plan.
- Also fixed: main-site alerts arrived twice; and a site with only firmware changes read "No changes recorded".

### Migrate / Restore

- **Fix: Replace Device was slow to open**, most of all on a UCG or UDR.

### Review Plan

- **The Security Audit runs after a plan applies**, so its page and score show the new config without a **Run Audit**.
- **Set Up Zones' exceptions allow only their ports**, and IoT, Cameras, and Printers are blocked from the gateway's SSH and web UI, so its plan no longer flags "Firewall: Overly Permissive Rule" or "Firewall: Gateway Management Exposed".
- **Fix: Set Up Zones failed with "NetworkCantBeRemovedFromDefaultZone"** when a network left Internal, and its Roll Back was refused ("cannot be deleted while it is still referenced by").
- **Fix: a plan built right after a restart read "Nothing to write"** while the console was still reconnecting.
- Also fixed: deleting or reordering a firewall policy could fail on its zone pair; a new policy with an ANY match, and Set Up Zones' policies, applied as Partial; Set Up Zones failed "IoT networks isolated from Internal" with IoT in its own zone; and a plan left open across a restart needed a refresh once the console was back.

## On this page

- **An index of the cards on long pages** (also coming in v2.10.4). Click a name to jump to its card.

## Multi-Site

- **Fix: Site Health read "No issues" through a short WAN outage** on a few targets.

## Alerts & Schedule

- **Fix: a WAN outage alert's link opened a Network Performance view where every target was up** (also coming in v2.10.4).

## Monitoring - Cable Modem Stats

- **Fix: Vodafone Station sign-in failed** (native macOS installs, also coming in v2.10.4, thanks @nexusct for the report).

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview7

> **On-Site Agent update (optional, the v2.11.0-preview6 Agent, unchanged in preview7):** if you'll apply Change Control plans on a site behind an On-Site Agent, or the agent sits behind a reverse proxy that closes its connection, upgrade it so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on an earlier preview, this one only adds the faster reconnect (and the IPv4 fallback, if you updated on preview1 or preview2).

Seventh preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview6 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview6) for what came before this one.

This build carries the v2.10.4 work: LAN Speed Test results under each device, with search and batch runs, a setting for a main site with no UniFi Console of its own, Managed SSH Key sign-in for cellular modems, and Firmware Rollout fixes for offline and re-meshing access points.

## LAN Speed Test

- **Results under each device** in **UniFi Device Speed Test** and **Other Device Speed Test**, with how long ago the test ran (also coming in v2.10.4, thanks @suburbazine for the suggestions and report). A result older than a day drops off its row.
- **Search, a model filter, and Run Selected** in **UniFi Device Speed Test** (also coming in v2.10.4, thanks @suburbazine for the suggestions and report) - **Run Selected** tests the checked devices one after another.
- **Fix: a failed test filled the alert with raw iperf3 output** (also coming in v2.10.4). It shows the error on one line now, with the raw output under **Raw output**.
- Also fixed: the **USW-Pro-48-PoE** listed as a speed test target, though it ships without iperf3 (thanks @suburbazine); and both device tables scrolled sideways on a phone.

## Multi-Site

- **No UniFi Console at this site** (also coming in v2.10.4, thanks @suburbazine) - for an install whose main site only hosts your other sites, under the main site in **Settings - Multi-Site**. That site stops showing as disconnected or down, drops off the Dashboard's **Sites** card and its Site Health average, and leaves Change Control's **Overview** and **Needs Attention**.
- **Fix: the On-Site Agent update banner offered v2.11.0, a release that doesn't exist** (installs built from source between previews, thanks @suburbazine), and upgrading never cleared it. It offers this preview line's Agent now.
- **Fix: settings saved to the wrong site** (also coming in v2.10.4) - for a user with access to only some sites, or in a tab left on one site after another tab switched sites, Security Audit settings, the client speed test target, and the Dashboard layout saved against another site, usually the main site.
- **Fix: a Site Admin couldn't save the Dashboard layout** (also coming in v2.10.4) from **Edit Layout** or Live View's **Add to Dashboard**, unless they were also an Admin of the whole install.

## Monitoring - Cellular Stats

- **Sign in with the site's Managed SSH Key** (also coming in v2.10.4) - tick **Use for this modem** under **Managed SSH Key** in a GL-iNet or MikroTik router's form (Settings - Monitoring - **Cellular Modem (5G/LTE)**), and install the public key on the router.

## Firmware Rollout

- **Fix: an offline device failed as Device Stuck Offline After Upgrade and dropped the rest of its model** (also coming in v2.10.4, thanks @suburbazine). A device still offline at its turn is skipped now, and each model's canary is a device that's online.
- **Fix: a mesh access point that changed uplinks during the rollout failed its upgrade** (also coming in v2.10.4, thanks @suburbazine).
- **Fix: a model could upgrade without its canary passing** (also coming in v2.10.4) - a second color of a model whose canary failed, or every device of a model whose canary was skipped.

## Threat Intelligence

- **Fix: ICMP traffic showed as port 0** (also coming in v2.10.4) in an IP's **Destinations Accessed** and **Sources Targeting This IP**. **Port Ranges** and **Services** name the protocol now, and so do GRE and other protocols without ports.

## Fixes

- **`:preview` pulled v2.10.3 instead of preview6** if you pulled after v2.10.3 shipped. A v2.10.x patch no longer moves `:preview` while a v2.11.0 preview is out.

## Installation

Preview builds use a rolling `:preview` tag that always gets the latest features and fixes. Set it once and future builds arrive on pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview6

> **On-Site Agent update (optional, the v2.11.0-preview6 Agent):** if you'll apply Change Control plans on a site behind an On-Site Agent, or the agent sits behind a reverse proxy that closes its connection, upgrade it so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer, and reconnect within seconds: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on an earlier preview, this one only adds the faster reconnect (and the IPv4 fallback, if you updated on preview1 or preview2).

Sixth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview5) for what came before this one.

This build mostly carries the v2.10.3 fixes forward: On-Site Agents behind a reverse proxy and sites with two Agents, fewer false partial outage alerts, MikroTik cellular and Richerlink ONT support, and incidents that list their alerts. Change Control - Edit also gains a **Collection YAML** download, and an upload that would delete objects now says so first.

## Change Control

- **Collection YAML** on Edit downloads the open collection with your edits (secrets masked) to edit and upload back. An upload that leaves objects out of a collection warns in **Problems** that they will be deleted.
- **Fix: AP Agent data stopped after Re-address Networks** (also in v2.10.3) - an access point whose IP address changed without a reboot left its AP Agent unreachable, so Client Performance, Live View, and the Wi-Fi Optimizer lost its data.
- Also fixed: on Snapshots + Templates, a long trigger pushed a snapshot's actions out of line.

## Multi-Site

- **Fix: the UniFi Console sat "awaiting the agent" after a reverse proxy dropped the On-Site Agent's connection** (also in v2.10.3) - the faster reconnect needs this preview's Agent.
- **Fix: a site with two On-Site Agents lost its UniFi Console when one Agent went dark** (also in v2.10.3), even with the other one healthy.

## Monitoring

### Network Performance

- **Multi-WAN Monitoring - Vantages** follow your gateway's Agent (also in v2.10.3) - a vantage whose Agent is removed, or offline for 15 minutes, moves to the gateway's Agent on that WAN, and goes back when its Agent returns.
- **Fix: Upstream Path Discovery marked transit hops "Different route"** on a Docker On-Site Agent (also in v2.10.3). Pull the new Agent image too.

### ISP Health

- **ISP Network score on regional ISPs** (also in v2.10.3) - a hop past where your ISP hands off to transit no longer costs the full distance penalty.

### Cellular Stats

- **MikroTik LTE routers on RouterOS 7** support (also in v2.10.3, #1271, thanks @kongkr-code for the output).

### ONT Stats

- **Richerlink RL821GWV-D (Airtel India FTTH)** support (also in v2.10.3, thanks Srinivas for the traces and his bridge script), not yet run against a live ONT.

## Alerts & Schedule

- **Fix: a Partial internet outage alert when a few endpoints of one provider went dark** (also in v2.10.3). A small, scattered partial outage now has to last a few minutes before it alerts.
- **Incidents list their alerts** (also in v2.10.3) - an open alert opens on Active Alerts, ringed, and a resolved one shows its message in place; the Dashboard's **Active Alerts** card opens a clicked alert the same way, and links in alert messages are clickable.

## Performance Tweaks

- **UniFi OS 6.0.16 EA on the UCG line** (also in v2.10.3) - supported, verified against the UCG-Fiber 6.0.16 firmware image.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview5

> **On-Site Agent update (optional, the v2.11.0-preview3 Agent, unchanged in preview4 and preview5):** if you'll apply Change Control plans on a site behind an On-Site Agent, upgrade the agent so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on preview1, you need this one only if your agent never comes online on a host whose IPv6 doesn't work.

Fifth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview4 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview4) for what came before this one.

This build is mostly the Re-address Networks feature, after I moved my own home network onto a new IP scheme with it and it tripped over UniFi Network in more places than I'd like to admit. Those are fixed, along with a few that would have bitten the next run. Change Control also shows Network Optimizer's own changes by default now, and there's a Firmware Rollout fix and a WAN rate spike fix that will be in v2.10.3 too.

## Change Control

### Migrate / Restore

- **Fix: Re-address Networks stopped part way, leaving the gateway half-moved** - on a site with honeypots ("api.err.HoneypotIpNotWithinSelectedNetwork", "api.err.HoneypotIpOutOfRange") or the built-in RADIUS profile ("api.err.CannotModifyDefaultRadiusProfile"). A re-address that fails now names the networks that moved.
- **Re-address Networks keeps client reservations and their Local DNS names**, which UniFi Network drops when a subnet changes. A reservation UniFi Network refuses is listed for you to set by hand instead of failing the plan.
- **Fix: a re-address that moved the UniFi Console's own network was rolled back** by the commit-confirmed watch. It alerts with "Devices offline after: ..." now and keeps watching.
- Also: devices are written leaves first with the gateway last, and a network holding a device's static address moves after that device; a Roll Back of a re-address takes the same order; and the WAF URL, and on the main site the InfluxDB URL, now move with the site along with Network Optimizer's other settings.

### Review Plan

- **Fix: a plan writing two or more NAT rules failed at the second** with "api.err.NatRuleInvalidParameters", in an Edit, a Restore, a Roll Back, or a re-address.
- **Fix: Review Plan showed Security Audit regressions a plan wouldn't cause**, such as **DNS: Invalid DNAT Translated IP** on every DNS DNAT rule and **Wired Subnet Mismatch** on every client for a re-address. A plan that edits a network is now audited against the network as the plan leaves it.

### Changes

- **Network Optimizer's own changes show by default** - **Show Network Optimizer's own changes by default** in Change Control - Settings is on for every site now, and each person follows it until they pick a **Source** filter themselves. The Settings tab also asks before you leave with unsaved edits.
- **Fix: a switch left down by an aborted or failed Firmware Rollout counted as offline in Site Health** every hour since, as its Top issue.

### Overview

- **Fix: the Security regressions tile and the Dashboard's Sites panel kept counting a regression** after it was fixed or dismissed.

## Firmware Rollout

- **Fix: a device mid-upgrade when a rollout was aborted showed as Upgrading on that plan for good** (also in v2.10.3). It settles as **Aborted mid-upgrade** now.

## Monitoring

### SNMP

- **Fix: a WAN rate spike just under link speed after Network Optimizer restarted** (also in v2.10.3), such as 2.3 Gbps on a 2.5 Gbps WAN.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview4

> **On-Site Agent update (optional, the v2.11.0-preview3 Agent, unchanged in preview4):** if you'll apply Change Control plans on a site behind an On-Site Agent, upgrade the agent so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on preview1, you need this one only if your agent never comes online on a host whose IPv6 doesn't work.

Fourth preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview3 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview3) for what came before this one.

Change Control now catches switch port edits UniFi Network doesn't log, reads every change in UniFi Network's own setting names, and shows plans under the person who applied them. A change's Security Audit effect is fixed for switch ports and for sites with Threat Intelligence blocking, Site Health runs up to the current hour, and two device replacement fixes land in Migrate / Restore.

## Change Control

### Changes

- **Fix: switch port edits UniFi Network doesn't log were never recorded** - such as Port Mode or Tagged VLAN Management on UniFi Network 11, which applies them with no entry in its audit log. They're recorded now, as **Unattributed** (formerly No admin recorded).
- **Changes read in UniFi Network's own names** - every setting and value as the port panel shows it (Port Mode: Infrastructure to Edge, Tagged VLAN Management: Allow All to Block All, Operation: Switching), including changes recorded before this build. A port moved onto a port profile shows the **Port Profile** change alone, not every setting the profile now covers.
- **Plans show under the person who applied them**, and the **Network Optimizer** source filter now covers only its automatic changes.
- **Fix: a change's Security Audit effect missed a switch port change's issues**, and on a site with Threat Intelligence blocking rules it listed **Firewall: Broad Rule** and **Firewall: Ineffective Allow Rule** issues the Security Audit doesn't show.
- **Site Health runs to now** - the timeline and the latest health include the current hour, where the line used to end an hour or more behind.
- **Fix: Site Health fell sharply during a Firmware Rollout**, even with clients still connected.
- Also fixed: the **Clients** lane dropped to zero between readings on the 24h view; a Network app or Cloud Gateway UniFi OS upgrade run by Firmware Rollout showed as UniFi; a Roll Back or Return to Baseline that wrote a device showed as a person; and an unlogged edit on a client port raised a Critical management-path alert.

### Snapshots + Templates

- Also fixed: a snapshot taken by hand, around a plan or a Firmware Rollout, or daily showed no issue count, and **Now** went blank when one was the newest.

### Migrate / Restore

- **Fix: a device replacement onto a different switch model could swap two ports in a run**, when the later port was in use and the earlier one idle. On the same model, the run showed as "Ports 5, 4".
- **Fix: Download PDF on the Re-cabling Sheet failed** with a QuestPDF license notice.

## Threat Intelligence

- **Fix: the Trusted Sources Network Lists were rewritten on every sync** on a site upgraded to UniFi Network 11 (also in v2.10.3). Their contents were always correct, and the rewrites didn't reprovision your gateway.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview3

> **Change Control is experimental at this point. Make a separate UniFi Network backup before you use any of its features.** If anything comes up during a migration, a config change, a roll back, or anything else, please report it in a [GitHub issue](https://github.com/Ozark-Connect/NetworkOptimizer/issues/new).

> **On-Site Agent update (optional, the v2.11.0-preview3 Agent):** if you'll apply Change Control plans on a site behind an On-Site Agent, upgrade the agent so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on preview1, you need this one only if your agent never comes online on a host whose IPv6 doesn't work.

Third preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control, and the [v2.11.0-preview2 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview2) for what came before this one.

Change Control on UniFi Network 11 upgrades, a way to leave items out of a plan, and fixes for restoring onto another site, sites with no UniFi gateway, and editing and uploading YAML, plus the v2.10.3 On-Site Agent fix for hosts whose IPv6 doesn't work. The Snapshots tab is now **Snapshots + Templates**, and Migrate is **Migrate / Restore**.

## Change Control

- **Network 11 upgrades** - an upgrade to UniFi Network 11 now records what it actually changed, not the new IDs and fields Network 11 writes into every object, and Needs Attention lists anything the upgrade deleted. We ran a real 10.6.109 to 11.0.97 upgrade through Firmware Rollout to get here: the record went from 376 changed objects to 38, and it caught Network 11 quietly dropping two disabled static routes whose WAN no longer existed.

### Review Plan

- **Untick any item to leave it out of the apply** - every row has a checkbox, ticked by default, and anything that uses an object an unticked item would create is left out with it.
- **Fix: "Plan reverted" on a site with no UniFi gateway**, after a plan that touched the WAN path.
- Also fixed: applying a plan waited on the Security Audit, most noticeably on a site with no UniFi gateway; and a list inside an object (a WLAN's mDNS proxy, a speed limit's targets) showed as "1 items to 1 items" here and in Changes.

### Migrate / Restore

- **Fix: "16 on one side and 16 on the other share the name"** on a Roll Back or Restore of a snapshot from before a Network 11 upgrade. Those plans now also leave alone what the older snapshot can't express on 11, such as client groups and a WAN's uplink password.
- **Fix: a Restore or template dropped a WLAN's 6 GHz band**, and one onto another site overwrote that site's device management key.
- **Re-address Networks** lists every address that moves as you type, asks you to lower lease times before Review Plan, and Reconnect Clients names the move it's for.
- Also fixed: a Restore or template onto another site cleared settings its source never had; a restored object pointing at a deleted network failed with "api.err.IdInvalid"; and Re-address subnets typed on one site showed up on another.

### Snapshots + Templates

- **Set as Baseline** on any snapshot, and **Return to Baseline** applies in one click when there's nothing to review.
- **Client groups** are now in snapshots, so a Restore or Roll Back brings a deleted group back with its members.

### Changes

- **Recompute** rebuilds a change from its two snapshots with the current version, for one an earlier preview recorded, such as a Network 11 upgrade.
- **Fix: plans you applied were hidden** (the Network Optimizer filter started off). Filters now start with everything on and are kept per user.
- Also fixed: a RADIUS profile change was recorded twice; editing a firewall group in UniFi showed a "source" change; Compare's YAML view ran onto one line; and Change Control alerts showed their source as "change_control".

### Overview

- **Needs Attention** items show when they happened and can be dismissed, a fixed regression clears itself, and saved drafts are listed under Plans.
- Also fixed: a restart filled Needs Attention with console-offline items.

### Edit

- **Fix: "nothing is named ..." for an object the same edit creates**, such as a WLAN on a new network.
- Also fixed: "Network Default is built into UniFi and cannot be deleted" after Upload YAML; "cannot be deleted while it is still referenced by: Setting ether_lighting" when deleting a network; and a "Setting super_identity: hostname" change after every UniFi OS Server container recreate.

## Multi-Site

- **Fix: "HttpClient.Timeout of 15 seconds elapsing" in an On-Site Agent's log** - the agent's host had IPv6 that doesn't work, and the agent never tried IPv4 (also in v2.10.3, thanks u/AggravatingBig6751 for the logs).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview2

> **Change Control is experimental at this point. Make a separate UniFi Network backup before you use any of its features.** If anything comes up during a migration, a config change, a roll back, or anything else, please report it in a [GitHub issue](https://github.com/Ozark-Connect/NetworkOptimizer/issues/new).

> **On-Site Agent update (optional, the v2.11.0-preview1 Agent, unchanged in preview2):** if you'll apply Change Control plans on a site behind an On-Site Agent, upgrade the agent so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on preview1, you're set.

Second preview of v2.11.0. See the [v2.11.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.11.0-preview1) for all of the details on Change Control.

Wi-Fi metrics on UniFi Network 11, three more cable modems, and the Wi-Fi lanes on the Change Control timeline read correctly when a site has no clients.

## Change Control - Changes

- **Fix: the Clients lane skipped hours with no Wi-Fi clients** - it drew a line straight across them, and a 7-day range that opened with none was blank on the left. Those hours plot as zero now, and the **Wi-Fi PHY** lane breaks where a band had no clients.
- Also fixed: a change under two hours old said "No incidents in the 2 hours after"; it now says it's still watching, and until when.

## Wi-Fi Optimizer

- **Fix: no Wi-Fi metrics on UniFi Network 11** - **Metrics**, **Environment**, Client Performance's signal history from UniFi Network, and the history Channel Recommendation learns from were empty. Network 11 serves about the last month of this history.
- **Metrics** charts now use the same hover as Monitoring.

## Monitoring - Cable Modem Stats

- **FRITZ!Box 6690 Cable** support (#1299, thanks @gmdfalk).
- **ARRIS SURFboard SB6141** support (thanks Conlan for the HAR).
- **Xfinity XB7 (CGM4331)** support (thanks @papisosa for the HAR), and port 443 now connects to the Xfinity, Comcast Business, and Cox gateways over HTTPS.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.11.0-preview1

> **Change Control is experimental at this point. Make a separate UniFi Network backup before you use any of its features.** If anything comes up during a migration, a config change, a roll back, or anything else, please report it in a [GitHub issue](https://github.com/Ozark-Connect/NetworkOptimizer/issues/new).

> **On-Site Agent update (optional):** if you'll apply Change Control plans on a site behind an On-Site Agent, upgrade the agent so that it can automatically roll back a change that inadvertently cuts the site off from Network Optimizer: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. An older agent still works; Network Optimizer reverts while it can reach the site, and **Review Plan** says when it couldn't.

First preview of v2.11.0: Change Control. Every configuration change on your sites is recorded as it happens: who made it (an admin, Network Optimizer, or UniFi on its own), exactly which fields moved, what it did to your Security Audit, and what latency, throughput, and Wi-Fi clients did in the hour after. When something breaks, the incident lists the changes from the two hours before it, any one of them rolls back, and a change you apply that knocks a device offline reverts itself.

On top of that history, edit any site's config in one place, save the networks, Wi-Fi, and firewall you got right as a template, and roll it out to your other sites or a brand new one, with the Security Audit impact shown before anything is written.

## Change Control

- **Change Control** - a new page that snapshots each site's configuration whenever UniFi Network's audit log or a device's provisioning shows a change, plus once a day. Each change names who made it: an admin, Network Optimizer, or UniFi itself after a Network app upgrade, and "No admin recorded" when nobody did.
- **Site Health** - one hourly score per site: the share of user-time with good service across internet, device availability, Wi-Fi, and LAN, naming the top issue and what it cost. It backfills 90 days from history, alerts when it falls after a change, and shows on the timeline and each change.
- **Overview** covers every site you can see: changes in the last 24 hours and 7 days, **Needs Attention**, plans in progress, and the last UniFi Network upgrade.
- **Change Alerts** - a change that adds a Security Audit issue, a change with no admin recorded to the management path or other sensitive settings (Wi-Fi security, DNS policy, multicast), a Console admin added or removed, and one summary per UniFi Network upgrade.
- **Alerts & Schedule - Incidents** lists the config changes from the two hours before an incident a config change could cause (a device offline, a reboot, Wi-Fi congestion), each with **Roll Back**.
- **Firmware Rollout** pins a snapshot before every rollout and pauses one when the UniFi Network upgrade leaves a new Security Audit issue or a change with no admin recorded. After a firmware rollback, **Compare Config Snapshot** shows what moved.
- **Snapshots and Retention** on the Settings tab sets how long snapshots and copies of UniFi's .unf backups are kept, and shows the disk space they use in Network Optimizer's data folder.

### Changes

- **A timeline per site** with loaded latency, change markers by who made them, and incident bands. Expand a site for WAN latency and loss, throughput, gateway CPU, and Wi-Fi clients and PHY rate by band, all on one time axis.
- A change opens to what changed, the hour before and after it, and the incidents that followed, with **Roll Back**. Firmware and UniFi Network upgrades are on the timeline too, past ones from Firmware Rollout and reboot history included.

### Snapshots

- **Compare** two snapshots, or one against live: the Security Audit impact first, then field-by-field differences or a YAML diff, with **Roll Back To**, **Accept as Baseline**, and **Download Diff**. Drift from the Baseline is flagged.
- **Templates** - save part of a site's config (networks, Wi-Fi, firewall), from live or from any snapshot, then apply it to another site or a new one, or make it that site's Baseline. A template apply creates and updates, never deletes.
- **UniFi Console Backups** - hourly copies of UniFi Network's own autobackups, for Site Admins to download. Restoring one stays UniFi's job.

### Edit

- **A YAML editor for every config collection**, in UniFi's field names and a logical order with section headings, with completion from the site's own config (networks, zones, AP groups) and problems shown as you type. **Review Plan** turns the edit into a plan.
- **Secrets stay masked** (Wi-Fi passphrases, PPSK, VPN keys): a Site Admin can **Show** one, which is audited, and anyone who can edit can type or generate a replacement.
- **Templates are edited here too** - pick one under **Editing** for the same editor and checks, and **Save Template** in place of **Review Plan**.

### Review Plan

- **Every apply is a plan** (a roll back, an edit, a template, a migration): Security Audit impact first, the changes grouped with an acknowledgement for deletes, passphrase, and WAN changes, a lockout check for anything on a device's management path, and **When to Apply** with the quietest hour from the last 14 days of WAN traffic.
- **Commit-confirmed** - a plan that touches the management or WAN path is watched after it applies. If a device that was online drops off, or the Console loses internet, the plan reverts on its own and the alert carries the recovery step. With **Approvals** on, a plan waits for a Site Admin.

### Migrate

- **Restore a Snapshot** from any of your sites onto this one, optionally removing what the snapshot lacks. **Write Device Config** covers devices adopted afterwards.
- **Replace Device** - moves a device's config to new hardware, a different model included: ports mapped (uplink, LAG, PoE, and SFP first), AP radios fitted to the new model, a re-cabling sheet PDF, and **Forget Old Device** once the plan is confirmed. A replacement on older firmware links to Firmware Rollout's **Deploy Known Firmware** for that build.
- **Set Up Zones** - group LAN networks into firewall zones by trust level from their Security Audit purposes, with named exceptions (casting, NVR access, printing), checked live by the Security Audit. Isolation findings in the Security Audit link here with **Fix with zones**.
- **Translate Legacy Rules** - after UniFi Network moves a site to zone-based firewall, turns its legacy firewall rules into zone policies and lists any it can't translate for you to accept by name.
- **Re-address Networks** - move LAN networks to new subnets by a pattern (`10.42.{vlan}.0/24`) or per network. Every address in them moves too (reservations, Local DNS, port forwards, firewall groups and policies, routes, device static IPs, and Network Optimizer's own settings); WAN and VPN far-side addresses stay put.
- The Re-address dry run lists clients with their address set on the device and devices that need a new inform address. **Lower Lease Times** ahead of the move and **Reconnect Clients** after it get clients onto their new addresses within minutes.

## Dashboard

- **Sites** (Multi-Site) now says which site needs you and why: average Site Health and its trend, attention chips for unreachable sites, regressions, and approvals, and sites worst first. **More** adds a 24-hour sparkline and top issue per site.

## Monitoring - Live View

- **Fix: double-clicking a client on the map opened nothing** until a reload, for a client that appeared before its DHCP lease or from the AP Agent's live overlay.

## Alerts & Schedule

- **Device offline is confirmed by ping first.** A device that stops reporting to UniFi Network but still passes traffic (a Network restart, an inform URL change) raises **Device Not Reporting** after 5 minutes, not an offline alert. When most of a site's devices do it together, you get one **UniFi Network Not Hearing From Devices** alert instead.
- **Fix: an alert open across a restart of Network Optimizer never closed** - a device, monitoring target, WAN, or On-Site Agent that came back while it was down stayed offline in Alerts and Site Health.

## UniFi Console Connection

- **Fix: a UniFi Console behind a reverse proxy showed as connected while it was down** - every page signed in to it again, enough to hit the Console's login attempt limit.

## Security Audit

- **Fix: acknowledging a firewall, DNS, or network finding hid every finding with that title** (#1314, thanks @Mancolt). Those dismissals come back once, to be acknowledged again one by one.
- Also fixed: a network read as DHCP off on a console that stores the setting as text, which skipped its DHCP checks.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.10.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.1)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. The branch is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.11 && git reset --hard origin/release/2.11 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.10.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.1)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.1

> **On-Site Agent update (optional):** if the On-Site Agent on your UniFi Gateway enforces Automatic Blocking, update it to apply Exceptions. Until then, it keeps dropping the traffic an exception allows. If you skipped v2.10.0, its Agent also adds WAN Flood Protection (UniFi OS 6.0.x EA), blocking without reprovisioning, and LAN speed test hosting on the gateway, plus link speeds that follow a renegotiation (SNMP) and packet loss testing (WAN Speed Tests) on any Agent. Press **Run It for Me** under your site in **Settings - Multi-Site**, or run the upgrade command yourself.

Exceptions to the public block lists for Automatic Blocking, a working ThreatFox list again, Performance Tweaks unlocked on UniFi OS 6.0.15 EA, and passwords an administrator sets for someone else now have to be changed at the next sign-in. Also fixes for Site Admins who could change settings for every site, the main site's Monitoring tabs blanking whenever its On-Site Agent reconnected, Xfinity gateway signal stats, and a handful of multi-site and per-user fixes. See the [v2.10.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0) for what's new in v2.10.0+.

Our hosted Network Optimizer service is live for beta testers. If you're interested in taking it for a spin, email me at tj@ozarkconnect.net.

## Threat Intelligence

### Automatic Blocking

- **Exceptions** - let specific traffic through when a public block list catches something a site needs: Outbound or Inbound, narrowed to a device, a listed address, a protocol, and a port or range, with an optional expiry. Add one in **Settings - Security & Alerts - Automatic Blocking**, or press **Allow** on the new **Public Block List Drops** card on **Threat Intelligence - Blocking**, on an address's details, or on a device's drill-down. Exceptions cover the public lists only, so anything Automatic Blocking blocks on its own evidence stays blocked. In UniFi Network they show up as Allow policies named **Net. Opt. Exception**.
- **Fix: abuse.ch ThreatFox stopped updating** - abuse.ch moved its ThreatFox export around October 21, so every download failed and the list kept its last copy. It now downloads from the new address with your existing Auth Key (#1312, thanks @ok2sh).
- **Fix: ThreatFox left out servers for malware with more than one name** - Cobalt Strike, PureRAT, and other families ThreatFox lists under several aliases were dropped while reading the list, which was over 40% of what it should have blocked. They're all in now.
### Client Names

- **Fix: threat events on other sites showed the main site's client names** (Multi-Site) - or no names at all when the main site had no Console connected. Each site now names clients from its own Console.

### WAN Flood Protection

- **WAN Flood Protection is for UniFi OS 6.0.x EA** - UniFi OS 5.x is missing a kernel module it relies on, so a gateway on 5.x can't run it. The card said only "This gateway can't run WAN Flood Protection", and now names the version it needs and the one your gateway runs (#1300, thanks @RichardD012 for the report).

## Performance Tweaks

- **UniFi OS 6.0.15 EA on the UCG line** - supported, verified against the UCG-Fiber 6.0.15 firmware image and live-verified on a UCG-Fiber.

## Settings

### Identity

- **Fix: a password an administrator set for someone else never had to be changed** - a password set in **Settings - Identity** for a new user, or a reset of someone else's, stayed valid indefinitely. That user now has to replace it on the **Security** page at their next sign-in, and the **Users** card marks them **Must change**.
- **Fix: the password change named the wrong problem** - on the **Security** page, a mistyped current password could be answered "has to be different" on every attempt. Each refusal now names the field that is wrong.

### Site Admin Permissions

- **Fix: a Site Admin could change settings that apply to every site** (Multi-Site) - the iperf3 defaults and **External Speed Test Servers** on **Settings - Speed Tests**, the Threat Intelligence collection interval and retention, the MaxMind and Mapbox credentials, and pre-release update notifications all saved for the whole install, with no Audit Log entry. They now need the Admin role and are audited, and a Site Admin sees them read-only. A custom InfluxDB bucket name in **Settings - Monitoring** is also checked against every site now, so one site can't take another site's bucket.

## Security Audit

- **Fix: Device fingerprint database unavailable on every site but the main one** (Multi-Site) - the audit always loaded the fingerprint database through the main site's UniFi Console. With that Console disconnected, every other site's audit raised this Critical issue, even with its own Console connected. Each site now loads it through its own Console.

## Monitoring

### On-Site Agent

- **Fix: ISP Health and Network Performance went blank every time the main site's On-Site Agent reconnected** - each reconnect swapped the tabs for a "No agent for this site" banner, even though the Agent was only away for a moment. The tabs now keep their data through a reconnect (#1309, thanks @HirschBerge for the report).
- **Reconnecting often** - an Agent whose tunnel keeps dropping and reconnecting (a reverse proxy's read timeout can do this) is now flagged in **Settings - Multi-Site** and **Monitoring - Setup**, with a link to the Agent README's reverse proxy section. A new **On-Site Agent: Connection Unstable** alert rule carries the same hint.

### Cable Modem Stats

- **Fix: Xfinity gateways showed the upstream OFDMA channel as SC-QAM and counted OFDM codeword errors twice** (XB8, XB10, CGA4332, and CGM4981) - the double count could pin billions of correctables on one SC-QAM channel. ISP Health now always scores these modems against DOCSIS 3.1 thresholds, and codeword totals drop once after the upgrade, with no spike or false alert.

## Alerts & Schedule

- **Fix: one On-Site Agent going offline read as the whole site going down** (Multi-Site) - with another Agent still connected, the alert said the site's monitoring, speed tests, and Console connection were all unavailable. It now names the Agent that went down and what runs on it, and mentions the Console only on a site that reaches its Console through the Agent.

## Fixes

- **Fix: one person's choices changed the page for everyone** - the **Did you know?** app-install banner on the **Dashboard**, the intro card in **Settings - Identity**, the channel disclaimer on **Wi-Fi Optimizer - Channels**, and the plan-speed hint on **Monitoring - ISP Health** each remembered a dismissal for the whole install, and so did the 2D/3D map order on **Monitoring - Live View** and the noise filters toggle on Threat Intelligence. Each user now keeps their own (the noise filters toggle per site), and whatever was set before upgrading stays in place until someone changes it.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview9

> **On-Site Agent update (optional):** the v2.10.0-preview8 Agent, unchanged in preview9. It brings WAN Flood Protection to your UniFi Gateway. If you skipped earlier previews, the same upgrade covers three more cases. On your UniFi Gateway with Automatic Blocking on, it applies blocks without reprovisioning the gateway and feeds device block events to Threat Intelligence (preview5). On an Agent that runs WAN Speed Tests, it adds packet loss testing (preview3). On an Agent that collects SNMP, it keeps a port's link speed current when the link renegotiates (preview1). Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.10.0-preview8, you're set.

Ninth preview of v2.10.0. See the [v2.10.0-preview8 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview8) for what came before.

Follow-ups from preview2 feedback on Realtek ONT sticks attached to their SFP module, and a WAN detection fix for Adaptive SQM and WAN Speed Test.

## Monitoring

- **Fix: SFP Temp and ONT Temp showed the same reading** (Realtek ONT sticks attached to an SFP module) - the stick is its own SFP module, so both rows read one sensor. The Dashboard's ONT Stats card shows one temperature now, and **SFP Alert Thresholds** no longer offers a choice between the two (#1273, thanks @gpborges).
- **Attached ONTs marked in ONT Device Monitoring** - in **Settings - Monitoring**, an ONT attached to an SFP module shows an **SFP** badge next to its provider, and its tooltip names the module and port (thanks @gpborges).

## Threat Intelligence

### Public Block Lists

- **Fix: Public Block List alerts for your own latency targets** - a target in a listed range, such as an ISP transit hop on Spamhaus DROP, raised alerts, and with gateway blocking on its probes were blocked too (#1293, thanks @Don2349 for the report).

## Multi-Site / On-Gateway Agent

- **LAN speed test on your UniFi Gateway's Agent** - add `--lan-speed-test` to the **On a UniFi gateway** command under **Set up agent** in **Settings - Multi-Site** to host the LAN speed test on the gateway itself: up to 10 Gbps on the EFG and UDM-Beast, 2.5-5 Gbps on the UXG/UCG-Fiber class with IPS on, and 1-2.5 Gbps on the UDR7 and other IPQ5332 gateways. Put `AGENT_ASSETS_REF=release/2.10` before `bash` for the faster test below. If you run it on a UDM-series gateway, let us know what LAN speed test throughput you see.
- **Faster Agent speed tests** - the page takes your location over HTTPS, then runs the test over plain HTTP on port 24080, which roughly doubles throughput on less capable hosts. Open 24080 alongside 24443 if the host has a firewall.

## Fixes

- **Fix: "No WAN Connections Detected" in Adaptive SQM** - on a site where two WAN networks in UniFi Network have the same WAN IP stored, Adaptive SQM found no WANs, and WAN Speed Test's gateway test said the UniFi Console was unreachable (#1291, thanks @silkybf for the report and logs).
- **Fix: "failed to download Ookla speedtest (HTTP 000)" in Adaptive SQM** - when the gateway could not reach Ookla's download site, Adaptive SQM deployed without its speed test instead of trying the backup download. If you saw it, press **Deploy Settings** once (#1295, thanks @eroc1990 for the report).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview8

> **On-Site Agent update (optional):** the v2.10.0-preview8 Agent brings WAN Flood Protection to your UniFi Gateway. If you skipped earlier previews, the same upgrade covers three more cases. On your UniFi Gateway with Automatic Blocking on, it applies blocks without reprovisioning the gateway and feeds device block events to Threat Intelligence (preview5). On an Agent that runs WAN Speed Tests, it adds packet loss testing (preview3). On an Agent that collects SNMP, it keeps a port's link speed current when the link renegotiates (preview1). Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself.

Eighth preview of v2.10.0. See the [v2.10.0-preview7 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview7) for what came before.

WAN Flood Protection keeps a flood of unsolicited traffic from taking your gateway down. Your sites share ThreatFox, Q-Feeds, and CrowdSec lookups now too, plus fixes for Trusted Sources lists that stopped updating, backups that failed on a large install, and a UniFi Network that stayed down after a UniFi OS update.

## Threat Intelligence

### WAN Flood Protection

- **WAN Flood Protection** - a flood of unsolicited traffic can max out your gateway's CPU, stalling internet access, inter-VLAN traffic, and the UniFi apps it runs. The On-Site Agent on your gateway now finds a flood's sources within seconds and drops them at the WAN, before the firewall touches them. In testing on a UXG-Fiber, a 1 Gbps flood pushed latency past 3 seconds. With WAN Flood Protection on, latency stayed normal and CPU load dropped by about three quarters.
- **What it covers** - UDP and TCP SYN floods from one source or many, reflection floods off DNS, NTP, memcached, and other amplification services, and floods aimed at a port forward, which are held back before they fill the gateway's connection table. Each drop lifts on its own once the flood stops, and a flood raises an alert that opens the **WAN Flood Protection** card on the **Blocking** tab.
- **Start in Detection Only** - turn it on in **Settings - Security & Alerts**, and the **Blocking** tab shows what it would have dropped. Switch to **Protecting** once you're happy with it. **Protection Setup** on the Overview counts it as a step on sites with an On-Site Agent on the gateway.
- **Leaves UniFi Network alone** - your firewall rules are untouched, it survives a provision (Smart Queues included), and it runs alongside Adaptive SQM. Anything that legitimately sends you a lot of traffic goes on the **Never limit or drop** list.
- **A limit worth knowing** - a flood from a very large number of sources can still make the gateway refuse new connections from sources it hasn't seen before, until the flood drains.

### Multi-Site

- **ThreatFox and Q-Feeds without a key on every site** - when one of your sites has the key, the others can turn the list on without one, and it downloads once for all of them.
- **CrowdSec CTI lookups shared between your sites** - an address looked up at one site shows its badge at all of them, using your daily quota once.
- **Fix: "UniFi Network refused the request" under Trusted Sources** - a site whose gateway runs a VPN client stopped the Network Lists updating on your other sites.

## Firmware Rollout

- **Fix: UniFi Network stuck starting after a UniFi OS update** (sites with Gateway SSH) - some UniFi OS updates bring the Console back without UniFi Network, and starting it from the Console does nothing. Firmware Rollout now restarts UniFi Network, and reboots the Console only if that doesn't bring it back.
- **Fix: a rollout stuck on Upgrading after the Console reconnected** - when a site's Console connection dropped and came back mid-rollout, the rollout stopped moving until Network Optimizer restarted, and Threat Intelligence stopped collecting for that site the same way.

## Security Audit

- **Fix: "Firewall: Missing 5G/LTE Access" with an internet allow for the modem** - a rule letting your 5G/LTE modem out to the internet by its MAC or IP only counted if it named carrier domains (#1283, thanks @jimstrang).

## WAN Steering

- **Fix: WAN Steering stopped right after deploying on the UDM line, EFG, and UDM-Beast** (thanks @fidiiioo for the platform dumps) - those gateways lack the kernel match our rules used. Rules at 100% now run on every gateway, and a Ratio below 100% uses the match UniFi's own load balancing uses. The page will ask you to redeploy once. **Running natively on Linux from source?** Rebuild the WAN Steering binary before that redeploy; the [Native Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/NATIVE-DEPLOYMENT.md) has the step.

## Settings

- **Fix: a large backup failed** - **Full Export** in **Data Management** stopped with "The JSON value ... is too large", and both buttons paused before their spinner showed.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview7

> **On-Site Agent update (optional):** the v2.10.0-preview5 Agent, unchanged in preview6 and preview7. On your UniFi Gateway with Automatic Blocking on, it applies blocks without reprovisioning the gateway and feeds device block events to Threat Intelligence. If you skipped earlier previews, the same upgrade covers two more cases. On an Agent that runs WAN Speed Tests, it adds packet loss testing (preview3). On an Agent that collects SNMP, it keeps a port's link speed current when the link renegotiates (preview1). Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.10.0-preview5, you're set.

Seventh preview of v2.10.0. See the [v2.10.0-preview6 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview6) for what came before.

Live View playback shows a mesh access point's roam to another parent, Performance Tweaks support UniFi OS 6.0.13 EA on the UCG line, Security Audit stops recommending Lock Port to UniFi Device on switches that don't offer it, and the U7 Industrial and USW Industrial DIN switches are supported.

## Monitoring - Live View

- **Fix: playback didn't show a mesh access point moving to another parent** - its link speed followed the playhead, but the access point stayed under the parent it has now. On both maps it now follows the playhead to the parent it was on.

## Firmware Rollout

- **Fix: End Soak Early dropped after-upgrade numbers it could have had** - a device or Console whose comparison window had already closed showed a dash in the report's **CPU** and **Mem** columns.

## Security Audit

- **Fix: Lock Port to UniFi Device recommended on switches that don't offer it** - the US-16-XG, USW-Mission-Critical, and US-8 models, and a USW-Flex before switch firmware 7.6.7.

## Performance Tweaks

- **UniFi OS 6.0.13 EA on the UCG line** - supported, verified against the UCG-Fiber 6.0.13 firmware image.

## Device Support

- **U7 Industrial, USW Industrial DIN 8, USW Industrial DIN 8 PoE, and USW Industrial DIN 2.5G 8 PoE** support.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview6

> **On-Site Agent update (optional):** the v2.10.0-preview5 Agent, unchanged in preview6. On your UniFi Gateway with Automatic Blocking on, it applies blocks without reprovisioning the gateway and feeds device block events to Threat Intelligence. If you skipped earlier previews, the same upgrade covers two more cases. On an Agent that runs WAN Speed Tests, it adds packet loss testing (preview3). On an Agent that collects SNMP, it keeps a port's link speed current when the link renegotiates (preview1). Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.10.0-preview5, you're set.

Sixth preview of v2.10.0. See the [v2.10.0-preview5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview5) for what came before.

netopt-waf fixes for two false positives (one could keep Network Optimizer itself from connecting) and for a detection the Windows build missed, the Firmware Rollout Started alert resolves itself, and Re-pair Uplink works on MLO mesh links.

## Threat Intelligence - Web Application Firewall

- **Fix: Network Optimizer couldn't connect through a WAF in Block when your browser fell back from WebSockets** - netopt-waf refused that fallback connection as a content type it doesn't allow, and lets it through now on every router.
- **Fix: JSON keys such as `profileId` read as OS file access** - Seerr media requests carrying a quality profile raised an event, and a WAF in Block would refuse them. netopt-waf stops reading JSON key names as file names on every router; the values are still checked.
- **Fix: the Windows WAF missed `/etc/passwd` and other OS file paths** - an upstream bug in the WAF engine on Windows only.
- **All three fixes are in netopt-waf 1.0.3, which this build's MSI ships. If you run netopt-waf on Docker or macOS, update it on its own:** it doesn't update with Network Optimizer. The [NetworkOptimizer-Proxy README](https://github.com/Ozark-Connect/NetworkOptimizer-Proxy#updating) has the commands.

## Firmware Rollout

- **The Firmware Rollout Started alert resolves itself** when the rollout completes, so you don't have to.

## Wi-Fi Optimizer - Overview

- **Fix: Re-pair Uplink on an MLO mesh link said "Already on the best parent (signal unknown)"** - it never read the link's signal, and it stopped watching before the access point finished moving to a better parent. It now waits for the move and shows the signal it lands on.
- **Fix: an access point with several mesh children crammed them side by side on its card** - they stack now, with arrows (or a swipe) to page through them.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview5

> **On-Site Agent update (optional):** if your On-Site Agent runs on your UniFi gateway and you use Automatic Blocking, upgrade it so blocks apply on the gateway without reprovisioning it, and devices it stops from reaching a public block list show up in Threat Intelligence. If you run WAN Speed Tests from an On-Site Agent and skipped preview3, the same upgrade adds packet loss testing; if it collects SNMP and you skipped preview1, it keeps a port's link speed current when it renegotiates. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command.

Fifth preview of v2.10.0. See the [v2.10.0-preview4 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview4) for what came before.

Automatic Blocking stops reprovisioning your gateway with every block and picks its public block lists for what your site exposes, devices reaching a botnet's command server now raise an alert, and fewer false attack chains.

## Threat Intelligence

### Automatic Blocking

- **Fix: every block and expiry reprovisioned the gateway** - Automatic Blocking rewrote its Network List in UniFi Network each time, so on a busy site (and on every site sharing its blocks) the gateway reprovisioned every few minutes and lost a round of SNMP polling each time. With an On-Site Agent on your gateway, blocks now apply there in seconds without a reprovision, and the Network List catches up overnight, or right away when you release a block or change a setting. If that agent goes offline, the Network List takes over.
- **Blocking profiles** - **Turn On Recommended** now picks **Home** or **Self-Hosting** from your port forwards and turns on the public block lists that fit, with command servers blocked outbound. **Business** and **Lockdown** are in the picker beside **Public Block Lists**, which applies any profile to a site's lists.
- **Fix: a source flagged in Detection Only wasn't blocked after switching to Blocking** - Automatic Blocking skipped it until its Detection Only entry ran out, even while it kept attacking. It gets a real block the next time it's flagged now.
- Also fixed: saving one site's settings rewrote the Network List of every site sharing its blocks.

### Public Block Lists

- **More lists** - abuse.ch ThreatFox and Q-Feeds (each with your own free key), CINS Army, IPsum, and Tor exit relays, the attacker lists blocking inbound only. Without an On-Site Agent on your gateway, UniFi Network holds only part of the larger lists, and the card marks which.
- **Public Block List alerts** - a device on your network reaching an address on a command-server list (Spamhaus DROP, ThreatFox, Q-Feeds, or Feodo Tracker) raises an alert: Critical if it connected, Warning if the attempt was blocked. A CyberSecure alert for the same device and address counts as the same contact, **Attack Sequences** lists every contact under **Public Block List Contacts**, and a listed address's details name its list.
- **Outbound blocking in about a minute** - with **Also block devices from reaching the public lists (outbound)** on, the gateway's On-Site Agent blocks a newly listed address within a minute rather than at the next Network List update.

### Attack Sequences

- **Fix: late replies from servers your devices were using raised "Attack chain" alerts** - QUIC from Google and Facebook especially. On consoles that log allowed traffic, those replies no longer fill the timeline either.

## Settings

- **Save follows you down the page** - on desktop, a card's Save stays in view while you work through a long card, and shows whether the save went through. Leaving Settings with unsaved changes asks first.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview4

> **On-Site Agent update (optional):** the v2.10.0-preview3 Agent, unchanged in preview4. If you run WAN Speed Tests from an On-Site Agent, upgrade it to get packet loss testing. If your On-Site Agent collects SNMP and you skipped preview1, the same upgrade keeps a port's link speed current when it renegotiates. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on v2.10.0-preview3, you're set.

Fourth preview of v2.10.0. See the [v2.10.0-preview3 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview3) for what came before.

Automatic Blocking stops mistaking content networks and upstream routers for port scanners, a new alert catches a gateway WAN port that drops below its usual speed, and a Firmware Rollout fix for small sites, which could take every access point down in the same wave.

## Threat Intelligence

- **Blocking tab** - **Blocked Sources** moves off the bottom of Overview to its own tab, and each source links to its IP details.
- **Fix: Automatic Blocking blocked content networks and ISP routers as port scanners** - late replies from servers your devices were using (Amazon, Google, Facebook, Microsoft) and traceroutes at your WAN address from nearby ISPs read as scan sweeps. Neither counts toward scan detection now, so they stop showing up in **Attack Patterns** and stop getting blocked.
- **Fix: a LAN device read as a brute force** - a device whose connections to several web servers were blocked showed up as a brute force on port 443. A brute force now has to target a few hosts, as a real one does.
- **Fix: a blocked address couldn't answer your own devices** - a gateway block now stops only new connections from it, so replies to connections your devices opened get through. Your existing blocklist policies are updated automatically; the optional outbound block still keeps devices from reaching the public lists.
- **Fix: LAN devices filled Threat Intelligence with "outgoing blocked" flows** - those were UniFi Network's predefined **Block Invalid Traffic** dropping stray packets on connections that had already closed, and they're no longer collected. Internet traffic dropped at your gateway counts as incoming now too, where UniFi Network labeled some of it outgoing.
- Also fixed: switching Automatic Blocking to **Detection Only** left the blocks it made in Blocking mode on your gateway until they expired; on a Multi-Site install, **Trusted Sources** in **Settings - Security & Alerts** showed a Site Admin every site and its public addresses, including sites they have no role on; and **Shared From Other Sites** named a site the viewer has no role on, along with who blocked the address there if it was blocked by hand (those blocks now read "Other site").

## Alerts & Schedule

- **WAN: Link Speed Degraded** - fires when a gateway WAN port negotiates below its usual speed or at half duplex (a gigabit line stuck at 100 Mbps), and **WAN: Link Speed Recovered** closes it when the port is back. Both are on by default. The usual speed is the fastest the port reached over the past week, or what your plan speed needs if that's higher.

## Config Optimizer

- **WAN Link Speed Keeps Dropping** - a WAN port that keeps falling below its usual speed gets a recommendation to set its link speed manually in UniFi Network, or to check the cable if it's already set. It reads the port's link speed history, which starts with this build, so it shows up once the port has dropped more than once since.

## Monitoring

- **Speed test history in InfluxDB** - with InfluxDB connected in Monitoring, saved WAN and LAN speed tests now go to your site's long-term bucket for Grafana, WAN packet loss included. Existing history is copied in once after the upgrade, so expect a short burst of InfluxDB writes; the [Storage README](https://github.com/Ozark-Connect/NetworkOptimizer/blob/release/2.10/src/NetworkOptimizer.Storage/README.md#speed-test-export) has the tags and fields (#1264, thanks @jimstrang).

### Live View

- **Fix: a client on a gateway port showed 10 Gbps in playback**, and Port Statistics showed today's link speed at every past instant.

## Firmware Rollout

- **UniFi auto-update warning on the Autopilot Configuration card** - the warning the wizard shows when UniFi Network's own auto-update can collide with a rollout now shows there too, with its **Turn Off** button.
- **Fix: a small site could upgrade every access point at once** - a site with a few APs could put them all in one wave and lose Wi-Fi until they came back. A rollout now always leaves an access point up, even when one fails to come back.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview3

> **On-Site Agent update (optional):** if you run WAN Speed Tests from an On-Site Agent, upgrade it to get packet loss testing. If your On-Site Agent collects SNMP and you skipped preview1, the same upgrade keeps a port's link speed current when it renegotiates. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command.

Third preview of v2.10.0. See the [v2.10.0-preview2 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview2) for what came before.

WAN Speed Test now measures packet loss, idle and under load, and calls out a test that other traffic on your WAN spoiled. Also, deleting a monitored device in Settings - Monitoring asks first.

## WAN Speed Test

- **Packet loss** - every test measures loss with the line idle and while it's saturated in each direction, on the new **Packet Loss** chart tab and on each result next to the latency. Tests take about 12 seconds longer for the idle measurement.
- **Not a valid test** - when a test lands well under your plan and Monitoring saw enough other traffic on that WAN to explain the gap, the result says so and ISP Health leaves it out.
- **Fix: loaded latency and jitter could read the test server's own congestion** - they're now checked against a separate host, so a busy server no longer shows up as bufferbloat on your line.

## Monitoring

- **Delete asks first** - in **Settings - Monitoring**, deleting a cellular modem, cable modem, ONT, or Starlink terminal takes a second click to confirm. Deleting the one open in **Edit** also closes its form instead of leaving it open.

### ISP Health

- **WAN Speed Tests feed Packet Loss and Loaded Loss** - each test's loss joins what Monitoring measures, which fills in Loaded Loss on a line Monitoring rarely catches under load.
- **Smaller path shifts** - a routing change that moves several hops at once is now reported even when each hop only moves a little. One hop moving on its own still needs a bigger step.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview2

> **On-Site Agent update (optional):** the v2.10.0-preview1 Agent, unchanged in preview2. If your On-Site Agent collects SNMP and you skipped preview1, upgrade it so a port's link speed keeps up when it renegotiates: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on v2.10.0-preview1, you're set.

Second preview of v2.10.0. See the [v2.10.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.10.0-preview1) for what came before.

Fixes from preview1 feedback for Automatic Blocking and Cloudflare Edge Blocking, and Realtek ONT sticks on SFP Stats.

## Threat Intelligence

- **Fix: Turn On Recommended for All Sites looked stuck** - in **Settings - Multi-Site** the banner stayed up after it had worked, with "Enforcing on 2 sites." under the button. It now goes away once every site you administer is Blocking (#1272, thanks @KittyFarts for the report).
- **Fix: no Automatic Blocking for the main site in Settings - Multi-Site** - its **Configuration** panel now has the same Automatic Blocking section as your other sites.
- Also fixed: a site's count of blocked sources in **Settings - Multi-Site** left out blocks shared from your other sites and public list entries; **Check** under Gateway said to connect a UniFi Console that was only reconnecting; and **Cloudflare Edge Blocking** kept warning that no rule used the list after you had added one (Cloudflare does not report custom rules there, so the rule steps are now an **Add the rule to each domain** guide, which opens after **Set Up Cloudflare**).

## Monitoring

### SFP Stats

- **Attach a Realtek ONT stick to its SFP module** - **Settings - ONT Device Monitoring** offers **Attach to SFP Module** for **Realtek ONT Stick (HTTP)**, merging the stick's PON state, ONU ID, registration, and OLT into its module's card (#1274, thanks @gpborges).
- **Both temperatures** - an attached ONT with its own sensor shows **SFP Temp** and **ONT Temp**, and **SFP Alert Thresholds** picks which one the PON temperature alert checks.
- **Refresh works for SFP ONTs** - on the Dashboard's ONT Stats card it reads the module and its attached ONT right away, and an attached one gets **ONT Settings** next to **SFP Monitoring** (thanks @gpborges for the layout).

### ONT Stats

- **Fix: Realtek ONT sticks never showed their PON status** - no **PON Status** row, an orange dot on a healthy stick, and no **ONT: PON Link Down** (#1273, thanks @gpborges).
- **Uptime and firmware from Realtek sticks** - read from the stick's `admin/status.asp`: **ONT Uptime** fills in and a new **Firmware** column shows the version.
- **Registered and OLT** in the **PON Status** table (OLT vendor decoded) and on the Dashboard card. On Realtek sticks they need the DFP-34X-2IY3 SFU firmware.
- **Network Optimizer Custom (HTTP JSON)** - optional `olt_vendor_id` and `sfp_fw_version` fields fill the same OLT and Firmware columns, and `olt_model` and `olt_version` add the OLT model ("Calix E7 (CALX)") and an **OLT Version** column.

## Alerts & Schedule

- **ONT: Management Unresponsive** - an attached ONT's page stops answering while its SFP module still reads light. On once an ONT is attached.
- **ONT: Rebooted** - an ONT's uptime went backwards. Off by default; Realtek sticks and Network Optimizer Custom report uptime.

## Multi-Site

- **Fix: Run It for Me popped in late** - the space under the gateway command now shows a spinner while Network Optimizer checks it can reach the gateway over SSH, then the button or nothing.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.10.0-preview1

> **On-Site Agent update (optional):** if your On-Site Agent collects SNMP, upgrade it so a port's
> link speed keeps up when it renegotiates: open **Settings - Multi-Site**, expand your site, and
> press **Run It for Me** under the upgrade command.

First preview of v2.10.0. Threat Intelligence goes from watching to blocking: a Web Application
Firewall for your self-hosted apps, and Automatic Blocking on your gateway, the WAF, and Cloudflare.

## Threat Intelligence

### Web Application Firewall

- **Threat Intelligence - Web Application Firewall** - a page for netopt-waf, the OWASP CRS firewall in [NetworkOptimizer-Proxy](https://github.com/Ozark-Connect/NetworkOptimizer-Proxy), the Traefik reverse proxy in front of Network Optimizer and whatever else you self-host. Its events feed Threat Intelligence and alerts like IPS events do. On Docker, turn it on with the `waf` compose profile.
- **Windows** - the MSI ships netopt-waf with its Traefik. Set `TRAEFIK_WAF_MODE` to `detect` under `HKLM\SOFTWARE\Ozark Connect\Network Optimizer` and restart the service.
- **Add Exclusion** on a false positive applies without a restart, and the **Mode** card switches between Detection Only and Block.
- **Uploads over 10 MB get a 401** from Traefik before the WAF sees them, so a photo sync or a backup on a route behind `waf` fails with no event. The proxy README's [Large uploads](https://github.com/Ozark-Connect/NetworkOptimizer-Proxy#putting-your-own-apps-behind-it) shows the `waf-uploads` middleware with a bigger cap for those routes.

### Automatic Blocking

- **Automatic Blocking** - blocks sources the WAF and attack pattern detection flag, on your gateway, the WAF, and optionally Cloudflare. **Every site starts in Dry Run, which writes nothing to your gateway;** **Turn On Recommended** switches it to Enforce.
- **Public Block Lists** - Spamhaus DROP and abuse.ch Feodo Tracker by default, with an optional outbound block so your devices can't reach listed addresses.
- **Block** and **Release** in a public IP's details, and blocks shared between your sites (**Settings - Multi-Site** sets each site, or all of them at once).
- **Protection Setup** on the Overview walks a site through it in order.

### Trusted Sources

- **Trusted Sources** - your sites' own public addresses are never blocked, become the WAF's `trusted` allow list, and can be kept as Network Lists in UniFi Network for your port forwards.

### Top Sources

- **Fix: internal hosts showed up as Google, Cloudflare, and the like** - existing events are corrected on upgrade (#670, thanks @jedis00).
- **Noise filter categories** - Noise, Infrastructure, or Trusted User; only Noise is hidden, and the Security Audit PDF lists the other two in their own tables (#670, thanks @jedis00).

### Multi-Stage Attack Sequences

- **Fix: clients hitting your own egress block policies read as attack chains** - they're Monitored now, and alerts name an internal source by its client name and network.

## Security Audit

- **Firewall: Gateway Management Exposed** - flags networks that can reach the gateway's SSH or web UI, which UniFi Network's predefined Internal to Gateway policy allows from every VLAN. **If you manage UniFi from a dedicated network, give it the new Management Access purpose** so every other network is checked against it.

## Monitoring

### Network Tools

- **Other sites as targets** (Multi-Site) - **Run a Probe** lists each of your other sites' latest WAN address under **Other Sites**, taken from Trusted Sources, so you can ping or traceroute between sites to trace an inter-site problem without looking up and pasting the address.

### Live View

- **Fix: Live View drained phone batteries** - the maps and the WAN chart kept drawing off screen and in background tabs.
- **Fix: Bandwidth Hogs lost rows on a quiet network**, and the map below it jumped.
- Also fixed in playback: an offline wired client showed "Port N" and a rate that barely moved; wired link speed showed today's value at every instant; and a client stayed on the map after its port went down.

### SNMP

- **Fix: a port's link speed lagged up to 5 minutes after it renegotiated** (a PC waking on LAN), and faster traffic was thrown out meanwhile.

### On-Site Agent

- **Fix: an On-Site Agent on a UniFi gateway that stopped reporting took three minutes to restart itself** - about a minute now, and the restart no longer raises a **UniFi Console: Connection Failed** alert for a Console that was fine.

## Client Performance

- **Fix: application icons never loaded**, and some applications (GeForce Now, Discord, DNS over HTTPS, and more than 200 others) showed as "Application N".

## Firmware Rollout

- **Fix: no Early Access in the wizard** when **Early Access Release Channels** was off in UniFi Network's **Device Updates & Settings**, even with UniFi OS and the UniFi Network application on Early Access.
- **Fix: a UniFi OS install over Gateway SSH died with the SSH session** (On-Site Agent sites) - an agent tunnel drop mid-install stopped the write, and the step read Refused with no reason. The install now runs on the gateway on its own, a dropped session is checked against the gateway's own log, a chosen build the Console offers itself falls back to the Console's update command, and the report says why when it does fail.
- **Fix: a Console that would not change channel was planned from the wrong channel** - with a Console account that cannot change update channels, Autopilot set to Release Candidate planned the UniFi Network application from the Early Access offer. That surface is now left out of the plan with a note saying why, and the UniFi Network step declines a build from another channel, as UniFi OS already did.

## Fixes

- **Fix: the `./logs` folder every compose file mounts stayed empty** - the daily log file Windows installs always had lands there now (and in the install folder on macOS and native Linux), seven days kept, so a log outlives a container rebuild. On macOS the unrotated `stdout.log` is no longer written; `tail` the dated file instead.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.10` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.10 && git reset --hard origin/release/2.10 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.3-preview3

> **On-Site Agent update (optional):** if your site uses only SNMPv3, upgrade your Agent so it polls over v3: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command. If you updated on v2.9.3-preview2, you're set.

Preview of what's coming in the next patch. See [v2.9.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2) for the latest release.

Roam for clients on a UniFi gateway with built-in Wi-Fi, plus fixes for Roam and AP Telemetry, a Custom Health Checks restart of UniFi Network that was reported as failed when it worked, a UniFi Console connection that stayed down behind the Console's login attempt limit, and ISP Health grading the first device upstream of your gateway on ping jitter your traffic never sees.

## AP Telemetry

- **Roam for clients on a UniFi gateway with built-in Wi-Fi** - **Roam** on Client Performance now works for a 5 GHz client on one of these (verified on a UX7 adopted as an AP). It asks rather than disconnects, so the client can decline and stay; MLO clients and **Change Band** aren't supported there (#1265, thanks @tempeduck).
- **Fix: Roam wasn't offered for clients that stay put** - a client that sat on one Access Point for more than half an hour before moving was never recorded as having roamed (#1265, thanks @tempeduck).
- **Fix: one incomplete reading paused an Access Point's client data** for about five minutes. It now re-reads once and carries on (#1265, thanks @tempeduck).

## Monitoring

### ISP Health

- **Fix: the first device upstream of your gateway was graded on jitter your traffic never sees** - ISP Health clears an ISP router's own ping jitter when the paths past it measure smooth, but that first device was left out, so it could grade well below the rest of your ISP. It now gets the same treatment.

### Custom Health Checks

- **Fix: a service restart was reported as failed when it worked** - when the unifi service's first start attempt failed, the check alerted that the action failed, though systemd's automatic retry brought UniFi Network up seconds later. It now checks the service's state before reporting a failure (thanks @jakerobb for the report and timeline).

## UniFi Console Connection

- **Fix: the Console connection stayed down behind the Console's login attempt limit** (username and password connections) - once the UniFi Console refused logins for its login attempt limit, Network Optimizer kept retrying, and each retry kept the limit in force. It now backs off and reconnects within a minute of the limit clearing.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.3-preview2

> **On-Site Agent update (optional):** if your site uses only SNMPv3, upgrade your Agent so it polls over v3: open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command.

Preview of what's coming in the next patch. See [v2.9.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2) for the latest release.

SNMPv3 polling now works, and the Dashboard's ONT and cable modem error counters cover the last 24 hours, plus two Channel Recommendation fixes (a faster Apply Recommended Channels, and plans that move several access points together) and a fix for the speed test page looping on redirects.

## Monitoring

- **Fix: SNMPv3 never polled** (consoles with only SNMPv3 enabled) - UniFi Network's SNMPv3 user encrypts as well as authenticates, and Network Optimizer only authenticated, so every v3 poll failed. It polls now, on On-Site Agent sites after the Agent update above (thanks u/kronikwombat for the report).
- **Fix: SNMP polling failed with no explanation on a View Only account** - UniFi Network withholds the SNMPv3 password from View Only accounts, and on Network 11 it also withholds the Community String from View accounts. Monitoring - Setup now says so and names the fixes, instead of reporting SNMP as not enabled (thanks u/kronikwombat for the report).

## Dashboard

- **Error counters cover the last 24 hours** - the **ONT Stats (GPON / XGS-PON)** and **Cable Modem Stats (DOCSIS)** cards count errors over the last 24 hours instead of since the device last rebooted, and a standalone ONT's card now shows them too. For the cumulative counts, uncheck **Limit error counters on Dashboard Cards to last 24 hours** in **Settings - Monitoring**.

## Wi-Fi Optimizer - Channel Recommendation

- **Fix: Apply Recommended Channels waited about a minute at every step** - each access point moves within seconds, but the run held the next ones until UniFi Network's live radio stats caught up. It now moves on as soon as the access point has taken the change.
- **Fix: Channel Recommendation missed some plans that move several access points together** - when one access point barely gained from its own move, it was held in place, and the moves that needed its channel fell through with it, so the plan showed no change. Those plans now show when the site as a whole gains enough.

## Fixes

- **The speed test page looped on redirects** (Docker, speed test served without a TLS proxy) - with a capital letter in `HOST_NAME` or `OPENSPEEDTEST_HOST`, the browser stopped with `ERR_TOO_MANY_REDIRECTS`. The hostname now matches regardless of case.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.3-preview1

> **On-Site Agent update (optional; the v2.9.0 Agent, unchanged in v2.9.1, v2.9.2, and v2.9.3-preview1):** if you skipped v2.9.0, its Agent reads a UniFi Cable Internet's signal levels. It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.9.0-preview9, or on v2.9.0, v2.9.1, or v2.9.2, you're set.

Preview of what's coming in the next patch. See [v2.9.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2) for the latest release.

A fix for the speed test container failing to start on Synology.

## Fixes

- **The speed test container would not start on Synology** (or any host on a Linux kernel older than 4.15) - Docker stopped it with `open /proc/sys/net/ipv4/tcp_rmem: no such file or directory`. Its TCP buffer settings now come from the host rather than the compose file, so it starts everywhere. If your `docker-compose.yml` predates this, delete the `sysctls:` block under `network-optimizer-speedtest`. To keep single-stream speed tests over long internet paths at full rate, raise the buffers on the host per [Speed Test Server Tuning](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md#speed-test-server-tuning); the speed test container's log shows the values in effect.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.2-preview4

> **On-Site Agent update (optional; the v2.9.0 Agent, unchanged in v2.9.1, v2.9.2-preview1, v2.9.2-preview2, v2.9.2-preview3, and v2.9.2-preview4):** if you skipped v2.9.0, its Agent reads a UniFi Cable Internet's signal levels. It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.9.0-preview9, or on v2.9.0 or v2.9.1, you're set.

Preview of what's coming in the next patch. See [v2.9.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1) for the latest release.

More control over what and when Firmware Rollout runs, Channel Recommendation applying its own plan, and a fix for a changed Console password locking the account.

## Firmware Rollout

- **Deploy Known Firmware** - beside Deploy Firmware by URL, pick any build your sites have seen by device, model, or build, with no download link to find. That includes an Early Access build installed on one site going to a site that isn't on Early Access. **Plan Rollout Now** plans it exactly as a pasted link would.
- **End Soak Early** - builds a soaking rollout's report from what has been measured so far, so you can plan the next one right away.
- **Deploy Firmware by URL takes the UniFi Network links in Ubiquiti's community release notes** (`dl.ui.com/unifi/<version>-<id>/...`), which it turned away before.
- **Fix: a UniFi Network update that did not install read Completed** - the rollout's report now shows it as Failed, with the reason.
- **Preferred start time for Autopilot** - set a day and hour in the wizard's Schedule step and Autopilot starts its rollouts there. Tick **Flexible** and it can move up to 3 hours either side to a quieter hour.
- **Autopilot stays out of Sunday evening and Monday morning** - on a site with more than 3 UniFi devices, Autopilot no longer starts a rollout between Sunday 5 PM and Monday 9 AM, or one it expects to still be running after Sunday 7 PM. A preferred time that isn't **Flexible** is used as you set it. A business site with no usage history yet now defaults to Saturday early morning instead of Sunday.
- **Advance 24h and Set Time** - a scheduled rollout can now move a day earlier, or to any time you pick, alongside **Postpone 24h**.
- **Turn off UniFi's own auto-updates** - the warning about UniFi updating devices, the UniFi Network application, or UniFi OS on its own schedule now names only what this rollout covers, and **Turn Off** switches those schedules off for you. The UniFi Network application and UniFi OS need a Console connected with an account rather than an API key.
- **Fix: Autopilot settings changed in the wizard were ignored** - on a site that had run Autopilot before, turning Autopilot on from the wizard kept it planning from its earlier settings. What you set in the wizard now takes effect.

## Wi-Fi Optimizer

### Channel Recommendation

- **Apply Recommended Channels** - moves your access points to the recommended channels, never two that hear each other at the same time, and shows each radio landing on its new channel. Like spectrum scans, it needs **Network: Full** (**Site Admin** in older versions) on the UniFi account Network Optimizer signs in with or an API Key.
- **Fix: a stale-scan prompt that Re-scan could not clear** (AP Telemetry) - on an access point running the AP Agent, every spectrum scan was dated 1970, so the Channels tab could ask for a re-scan that never made the prompt go away. The scan's age now reads as unknown.

### Site Health Score

- **Fix: an access point with no clients pulled Client Satisfaction down** - UniFi scores an idle access point -1, and that counted as a real score, so a site with no Wi-Fi clients showed -1. It now counts as no score.

## UniFi Console Connection

- **Fix: a changed password locked the UniFi Console account** - after the account's password was changed on the Console, Network Optimizer kept signing in with the old one until the Console locked the account, and then the new password could not be saved either. It now waits several minutes between retries of a rejected password, and saving the new one in Settings connects right away.
- **Fix: switching between an API key and a username and password could switch back** - a moment after the new sign-in was saved, the live connection could reconnect with the old one, while Settings showed the new one. It now reconnects with what you saved.

## Fixes

- **Coming back to Network Optimizer on a phone or tablet put you back at the top of the page** - it now opens where you were scrolled, and so does the reload after a restart.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.2-preview3

> **On-Site Agent update (optional; the v2.9.0 Agent, unchanged in v2.9.1, v2.9.2-preview1, v2.9.2-preview2, and v2.9.2-preview3):** if you skipped v2.9.0, its Agent reads a UniFi Cable Internet's signal levels. It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.9.0-preview9, or on v2.9.0 or v2.9.1, you're set.

Preview of what's coming in the next patch. See [v2.9.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1) for the latest release.

Performance Tweaks' database tweaks no longer set off alerts while UniFi Network is stopped, a UniFi OS console that lost power no longer reads as an old firmware upgrade, **Roam** is no longer offered where the AP Agent can't steer, and Network Optimizer keeps your place on the page when it reloads on a phone.

## AP Telemetry

- **Fix: Roam failed for a client on an Express adopted as an AP** - the Express gives the AP Agent no way to steer clients, so Client Performance no longer offers **Roam** for a client on one.

## Dashboard

- **Fix: a power loss read as an old firmware upgrade** - when a UniFi OS console lost power, the restart reason on its Dashboard device card could name a firmware upgrade from weeks before (seen on an Express adopted as an AP). That old upgrade no longer explains a later restart (#1221, thanks @tempeduck for the report).

## Performance Tweaks

- **Database tweaks no longer set off alerts** - deploying or removing MongoDB on SSD or PostgreSQL on SSD stops UniFi Network for a minute or two, which raised device offline and Console connection alerts. The site's alerts now stay muted while it runs.

## Fixes

- **Coming back to Network Optimizer on a phone or tablet put you back at the top of the page** - it now opens where you were scrolled, and so does the reload after a restart.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.2-preview2

> **On-Site Agent update (optional; the v2.9.0 Agent, unchanged in v2.9.1, v2.9.2-preview1, and v2.9.2-preview2):** if you skipped v2.9.0, its Agent reads a UniFi Cable Internet's signal levels. It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.9.0-preview9, or on v2.9.0 or v2.9.1, you're set.

Preview of what's coming in the next patch. See [v2.9.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1) for the latest release.

PostgreSQL on SSD joins Performance Tweaks for UniFi Network 11.0.81. Deploy Firmware by URL takes the download links from Ubiquiti's release notes, and one link covers every model that shares the image. Security Audit's firmware download check now covers `dl.ui.com` too, and ISP Health's Loaded Latency no longer lets one outlier WAN speed test set the figure.

## Firmware Rollout

- **Deploy Firmware by URL takes dl.ui.com links** - paste the download link from Ubiquiti's release notes as well as a `fw-download.ubnt.com` link. One image often serves a whole family (the U7-Pro image covers the U7 Pro line, E7, and E7-Campus), and the build now reaches every model that shares it. If the link's folder isn't a model code (it usually is) and none of your Consoles has been offered the build, use the per-model `fw-download.ubnt.com` link instead.
- **Device firmware downgrades by URL** - a pasted device build older than what a device runs now downgrades it. Before, that device was left out of the rollout. UniFi OS and UniFi Network still never go backward.
- **Rollout wizard** - each device in the preview has an **Exclude** button, so you can leave it out without going back to the first step. With Autopilot on, the wizard now starts on **Start now**, since Autopilot's own settings are edited on the Firmware Rollout card.
- **Fix: a device model stayed on Early Access after its Deploy Firmware by URL rollout** (sites without a saved Autopilot configuration) - the next plan kept that model on Early Access. Its channel now goes back when the rollout ends.
- **Fix: a UniFi OS link for a UCG-Ultra planned no update** - its download file carries a different model code than the Console reports, so the rollout found nothing to install on it. It now installs.

## Monitoring - ISP Health

- **Fix: one WAN speed test could set Loaded Latency on its own** - only some of your WAN speed tests counted toward it, so a single test that read high set the figure even when your latency monitoring saw a clean line at that moment. Every WAN speed test that filled the line now counts, and one your latency monitoring contradicts is left out.
- **Fix: Loaded Loss and Loaded Latency missed most scheduled WAN speed tests** - a speed test's load often read as a one-off spike and was thrown out, so the loaded figures could come from a single test. Load during a recorded WAN speed test now always counts.

## Performance Tweaks

- **PostgreSQL on SSD** - UniFi Network 11.0.81 moved from MongoDB to PostgreSQL, so on a UCG-Fiber or UCG-Max this tweak replaces MongoDB on SSD, with daily SSD backups and weekly eMMC copies. Deploying it retires MongoDB on SSD first by copying the newest MongoDB data back to the eMMC, and UniFi Network stops for a minute or two while that runs (#1251, thanks @KittyFarts for raising it and testing the offload on hardware, and @jimstrang for the gateway findings and the PR that hardened the offload and added its backups).
- **Fix: removing MongoDB on SSD reported success when its copy back to eMMC failed** - it now checks each step, keeps whichever copy is newest, and shows the error instead.

## Security Audit

- **Firewall: Missing Firmware Download Access now checks `dl.ui.com`** - Ubiquiti serves firmware from `dl.ui.com` as well as `fw-download.ubnt.com` and `fw-update.ubnt.com`, so a rule allowing only `ubnt.com` hosts is now flagged. **If this issue appears after updating, add `dl.ui.com` to that rule, or `ui.com` (which covers it, the same way `ubnt.com` covers the other two).**

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.2-preview1

> **On-Site Agent update (optional; the v2.9.0 Agent, unchanged in v2.9.1 and v2.9.2-preview1):** if you skipped v2.9.0, its Agent reads a UniFi Cable Internet's signal levels. It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.9.0-preview9, or on v2.9.0 or v2.9.1, you're set.

Preview of what's coming in the next patch. See [v2.9.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1) for the latest release.

AP Telemetry on UniFi gateways with built-in Wi-Fi, Firmware Rollout of builds before your own Console is offered them, fixes for devices polled through an On-Site Agent, for an Express adopted as an AP, and for installs built from source, plus Performance Tweaks on UniFi OS 6.0.11 EA for the UCG line.

## AP Telemetry

- **UniFi gateways with built-in Wi-Fi** - the AP Agent now deploys to the UDM, UDW, UDR, UDR7, UDR-5G-Max, UX, UX7, and UCG-Industrial, whether a UX or UX7 is your gateway or in AP mode, so clients on their radios get the same live telemetry as clients on your access points. A gateway deploys with your Gateway SSH credentials, and a UX or UX7 in AP mode falls back to them when your Device SSH login is refused (#1221, thanks @tempeduck for verifying the agent on a UX7).
- **Fix: a missing AP Agent binary retried without end** (installs built from source) - when the build had no AP Agent binary for an access point, Network Optimizer logged into that AP over SSH and wrote an Audit Log entry on every retry, and the AP Telemetry status kept showing an older error. It now says the binary is missing and backs off between retries (#1203, thanks @dpackham for the report).
- _Running natively on Linux from source? The update steps in the [Native Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/NATIVE-DEPLOYMENT.md) now rebuild the AP Agent and every other helper binary on each update, so a release that adds one is never missed. Docker, the MSI, and the macOS installer already include them._

## Firmware Rollout

- **UniFi OS builds shared between sites** (Multi-Site) - a UniFi OS build one of your Cloud Gateways is offered can now be rolled out on every site with the same hardware, over Gateway SSH. A newer shared device build also replaces an older one the Console offers.
- **Deploy Firmware by URL** - paste a Ubiquiti download link to roll out a build on Early Access before your Consoles are offered it. **Plan Rollout Now** goes straight to the preview of a rollout that starts now and installs exactly that build, even an older one.

## Monitoring

- **Fix: a device that redirected was reached from the wrong network** (Multi-Site Agent) - on a site whose devices Network Optimizer reaches through its On-Site Agent, a cable modem, ONT, cellular modem, or Starlink that redirected a request had the redirect followed from the server's own network instead of the site's. It could land on a different device or the wrong port, and Netgear CM2050V and CM600 login never worked on such a site. Every connection, redirects included, now stays inside the site.
- **Fix: an Alias IP in Monitoring Interfaces was unreachable from an On-Site Agent on the gateway** (multi-WAN) - on a multi-WAN site whose On-Site Agent runs on the UniFi Gateway, the agent could not reach a device on a non-primary WAN through its Alias IP: the traffic left through the primary WAN instead. **If a device was unreachable through a Monitoring Interface via your gateway's On-Site Agent, press Deploy on that interface in Monitoring - Setup.**
- **Fix: Custom Health Checks on an Express adopted as an AP ran on your gateway** - a check on an Express (or Dream Router) adopted as an AP behind another gateway ran its command, and any remedy, on the site's gateway instead of on the Express. Both now run on the Express itself.

## Performance Tweaks

- **UniFi OS 6.0.11 EA on the UCG line** - supported, verified against the UCG-Fiber 6.0.11 firmware image.

## WAN Speed Test

- **Fix: no WAN speed test from the server on native x64 installs** - the [Native Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/NATIVE-DEPLOYMENT.md) only built the speed test binary for the gateway, so a WAN speed test run from the server reported "UWN speed test binary not found". The build and update steps now include the server's own binary.

## Fixes

- **An Express adopted as an AP that refused your Device SSH login** - when an Express (or Dream Router) adopted as an AP behind another gateway refuses the Device SSH login, LAN Speed Test, Custom Health Checks, reboot reasons, Network Tools, the Wi-Fi Optimizer's **Re-pair Uplink**, and Firmware Rollout's SSH retry now use your Gateway SSH credentials for it instead of failing (#1221, thanks @tempeduck for spotting the refused login).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.1)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.1-preview1

> **On-Site Agent update (optional; the v2.9.0 Agent, unchanged in v2.9.1-preview1):** if you skipped v2.9.0, its Agent reads a UniFi Cable Internet's signal levels. It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site**, expand your site, and press **Run It for Me** under the upgrade command, or run the upgrade command yourself. If you updated on v2.9.0 or v2.9.0-preview9, you're set.

Preview of what's coming in the next patch. See [v2.9.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0) for the latest release.

The AP Agent now runs on older MIPS access points (U6-Lite, U6-Mesh, UAP-AC-Pro, and others), and every page gets a Back button. Also two Client Performance fixes, a Monitoring fix for an Express adopted as an AP, and the radio reset warning is limited to 6 GHz.

## AP Telemetry

- **MIPS access points** - the AP Agent now runs on older MIPS-based access points such as the U6-Lite, U6-Mesh, and UAP-AC-Pro, alongside the ARM-based U6 and U7 (#1203, thanks @dpackham for the request, @Confenet for the implementation in #1239 this builds on and production measurements across five UAP-AC-Pros, and @tusc for testing on a U6-Mesh).
- _Running natively on Linux from source? The [Native Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/NATIVE-DEPLOYMENT.md) has the two new builds; Docker, the MSI, and the macOS installer already include them._

## Client Performance

- **Fix: no Wi-Fi data for a client that just joined** (AP Agent) - a phone rejoining the LAN could show no Wi-Fi data for up to about 40 seconds, until UniFi Network caught up. It now shows from the join, under the client's UniFi Network name rather than its DHCP hostname.
- **Fix: stuck on your VPN client after coming back on the LAN** - opened over a VPN (Tailscale, UniFi Teleport, or a plain VPN), the page kept showing your VPN client after the browser reconnected on the LAN. It now switches to your Wi-Fi client device.

## Monitoring

- **Fix: an Express adopted as an AP was monitored at the gateway's address** - an Express (or Dream Router) adopted as an AP behind another gateway had its automatic target in **Latency Targets** and its SNMP polling pointed at the gateway's LAN IP. Both now use its own address (#1244, thanks @tempeduck).

## Alerts & Schedule

- **Fix: the radio reset warning could fire on healthy radios** (AP Agent) - **Wi-Fi: Radio Resetting** could fire on a 2.4 or 5 GHz radio that was serving clients fine. It now warns only on 6 GHz, the one band where a rising reset count has presented before a radio stopped transmitting, and **Wi-Fi: Radio Stopped Transmitting** still covers every band (#1242, thanks @Jason-Morcos).

## Back Button

- **Back** - every page now has a Back button beside its title, so an installed app with no browser chrome has a way back (#1243, thanks @KittyFarts for the request). It shows only when there is a Network Optimizer page to go back to.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.9.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.9.0 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview9

> **On-Site Agent update (optional):** this build's Agent makes the UniFi Cable Internet capture lighter on the gateway (see Monitoring below). It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site** (your site's agent row) and press **Run It for Me** under the upgrade command, or run the upgrade command yourself; from a preview build it installs this preview's Agent. Everything else in the build works with the Agent you have.

Ninth preview of v2.9.0. See the [v2.9.0-preview8 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0-preview8) for what came before.

A lighter UniFi Cable Internet capture on the gateway, and Performance Tweaks on UniFi OS 6.0.10 EA for the UXG line.

## Monitoring

### Cable Modem Stats

- **UniFi Cable Internet capture is lighter on the gateway** - the Agent's tap no longer makes the gateway copy the traffic it sends. We ran the capture on our own UniFi Gateways against an access point's informs, which use the same format, and saw no impact on WAN throughput, packet loss, or loaded latency.
- We still have no UCI on our side, so tell us how it goes on #260.

## Performance Tweaks

- **UniFi OS 6.0.10 EA on the UXG line** - supported (live-verified on a UXG-Fiber).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview8

> **On-Site Agent update (optional):** this build's Agent reads a UniFi Cable Internet's signal levels (see Monitoring below). It only matters on a site with a UCI, for the Agent on your UniFi Gateway. Open **Settings - Multi-Site** (your site's agent row) and press **Run It for Me** under the upgrade command, or run the upgrade command yourself; from a preview build it installs this preview's Agent. Everything else in the build works with the Agent you have.

Eighth preview of v2.9.0. See the [v2.9.0-preview7 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0-preview7) for what came before.

UniFi Cable Internet signal levels in Cable Modem Stats, and a Zyxel 5G CPE fix from the first round of testing on a live NR7302.

## Monitoring

### Cable Modem Stats

- **UniFi Cable Internet (UCI)** support - channel power, SNR, and FEC errors (DOCSIS 3.1 OFDM and OFDMA too), the modem's own event log with T3 and T4 timeouts marked on the charts, and alerts for them. It needs the On-Site Agent on your UniFi Gateway, and a UCI shows up here by itself once that Agent is updated (#260, thanks @twodarek for the request, @b52src for pointing us at robry84's [uci-inform-exporter](https://gitlab.com/robry84/uci-inform-exporter), and robry84 for working out the format).
- Nobody on our side has a UCI, so this build is its first run on real hardware: tell us how it goes on #260.

### Cellular Stats

- **Fix: a Zyxel NR7302 on 5G NSA showed its LTE band** - the **Band** line now shows the 5G band (n78, for example), and the band's bandwidth is read again (#1212, thanks @Mirabis for testing and the HAR).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview7

Seventh preview of v2.9.0. See the [v2.9.0-preview6 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0-preview6) for what came before.

The Security Audit's IPv6 checks cover DNS now: the DNS servers your networks and WANs hand out over IPv6, and DNAT rules that redirect IPv6 DNS. Plus a fix for client speed tests run over IPv6 showing as WAN.

## Security Audit

- **Pi-hole bypassed over IPv6** - a network that gives devices a Pi-hole or other LAN DNS server over IPv4, but the gateway over IPv6 (**Auto DNS Server** on), is reported: devices with IPv6 usually ask the IPv6 server first (#180, thanks @cdheiser for the report).
- **Custom IPv6 DNS servers are checked** - with **Auto DNS Server** off, a public IPv6 server joins **DNS: External DNS Bypass**, and a WAN running IPv6 has its IPv6 DNS checked against your DoH provider, the same as its IPv4 DNS.
- **IPv6 DNAT rules and shared DNS** - an IPv6 DNAT rule for DNS is checked for the right translated address, and an isolated network sharing a Corporate network's IPv6 DNS server is flagged, as with IPv4.

## Client Speed Test

- **Fix: a test from an IPv6 address showed as WAN** - Test History showed the raw address, labelled WAN and traced out through the gateway. With Gateway SSH set up, it now names the device and traces it on your LAN, as for IPv4 (#568, thanks @ekobres for the report).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview5

Fifth preview of v2.9.0. See the [v2.9.0-preview4 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0-preview4) for what came before.

Security Audit judges each firewall rule by its IP version now, and reports the gaps on networks with IPv6 enabled. Plus Performance Tweaks on UniFi OS 6.0.10 EA for the UCG line, a Client Performance fix for devices it couldn't find, and one SNMP poller per site with two On-Site Agents.

## Security Audit

- **Fix: IPv4-only and IPv6-only rules were judged as covering both** - they flagged each other as **Firewall: Rule Order Issue** or **Firewall: Ineffective Allow Rule**, and an IPv6-only block could make a network read as isolated, internet-blocked, or DNS-protected while IPv4 still got through (#1231, thanks @Sub-lime-time for the report).
- **IPv6 gaps are reported** - on networks with IPv6 enabled, isolation, internet blocking, and DNS, DoT, DoQ, or DoH blocking that hold over IPv4 but not IPv6 show up as the same finding "over IPv6". Blocking DoH by address needs the providers' IPv6 addresses too once any network has IPv6.
- Also fixed: a network with a delegated IPv6 prefix made every other network read as isolated.

## Performance Tweaks

- **UniFi OS 6.0.10 EA on the UCG line** - supported, verified against the UCG-Fiber 6.0.10 firmware image.

## Client Performance

- **Fix: Device Not Found for a device UniFi Network knows** - it checks UniFi Network's active clients too now, and with gateway SSH set up it finds a device you're browsing from over IPv6 (#1094, thanks @Jason-Morcos).

## Fixes

- **Fix: duplicate SNMP polling with two On-Site Agents** - a site with one agent on the gateway and another on a separate box polled its devices from both. Now only one does, preferring the one off the gateway, so make sure it can reach your devices over SNMP.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview4

Fourth preview of v2.9.0. See the [v2.9.0-preview3 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0-preview3) for what came before.

An Active Alerts card on the Dashboard, Adaptive SQM calibration that comes straight back after a firmware upgrade, and Gateway CPU and memory alerts that honor your threshold.

## Dashboard

- **Active Alerts** - a new card with your three highest-severity unresolved alerts, each with **Acknowledge** and **Resolve** (Site Operator and above). **View All** opens the rest on Alerts & Schedule - Active Alerts.

## Adaptive SQM

- **Calibration comes straight back after a firmware upgrade** - the Ookla speed test is now a checksum-verified build kept on the gateway, so a boot after an upgrade no longer reinstalls it from apt, or fails to when the WAN isn't up yet. UniFi's own speedtest package is left alone, and it all switches over on your next redeploy (#1093, thanks @Jason-Morcos).
- Also fixed: the **Speed test running...** indicator missed the calibration after a deploy when **Speedtest Boot Delay** was set longer than the default, and missed scheduled calibrations most of the time.

## Alerts & Schedule - Rules

- **Fix: Gateway: High CPU and Gateway: High Memory ignored their Threshold %** - both alerted at a fixed 70% and 95% whatever the rule said, and the alert still named the old value (#1232, thanks @Sub-lime-time for the report).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview3

Third preview of v2.9.0. See the [v2.9.0-preview2 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0-preview2) for what came before.

Two Adaptive SQM fixes, one for learned profiles that wouldn't redeploy, and Health Checks that keep running when UniFi Network stops answering.

## Adaptive SQM

- **Fix: redeploying a learned profile failed** - a learned profile that shapes upload makes a larger boot script than the gateway would accept in one write, so the redeploy that learning recommends failed with "Failed to deploy 20-sqm-<wan>.sh" (#247, thanks @LOOHP for the report and logs). A failed deploy now shows the gateway's reason too. **Redeploy Adaptive SQM after upgrading** if yours failed.
- **Fix: a false "Smart Queues was just enabled" after switching sites** - every Smart Queues WAN on the site you switched to read as just enabled, and **Deploy** was refused until the wait ran out (Multi-Site). The same false wait could follow a moment where the page failed to load the WANs.

## Monitoring - Setup

- **Health Checks keep running while UniFi Network is down** - a check runs against the device's last-known address until UniFi Network lists the device again, so the **UniFi Network JVM GC Thrash** check can still restart the Network app when that app is the thing not answering.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview2

Second preview of v2.9.0. See the [v2.9.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.9.0-preview1) for what came before.

Cable Modem Stats for the Virgin Media Hub 5, and two fixes for Wi-Fi clients that share an access point radio with other clients: Data Usage LAN totals that came up short, and map playback that lost detail.

## Monitoring

### Cable Modem Stats

- **Sagemcom F3896LG (Virgin Media Hub 5, Ziggo SmartWifi)** support (#1223, thanks @JPWTCK for the traces).

### Live View

- **Fix: playback lost detail for Wi-Fi clients sharing a radio** - only one client per access point radio kept its finer-grained throughput samples, so the others played back in coarser steps. New history keeps every client's samples; history recorded before the upgrade stays as it was.

## Client Performance - Data Usage

- **Fix: LAN totals came up short for many Wi-Fi clients** - on the longer ranges, only one client per access point radio was counted each hour, so a client streaming locally could show next to nothing (the **Bandwidth Hogs** card's **LAN + WAN** view had the same gap). The last 30 days are recounted after you upgrade, newest first: you'll notice increased InfluxDB CPU/HDD usage for a few hours while this one-time recount runs.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.9.0-preview1

First preview of v2.9.0. Health checks you write yourself, and an Adaptive SQM fix for gateways where apt can't put `bc` back after a firmware upgrade.

## Monitoring - Setup

- **Health Checks** - open a device on the **Devices** card and add a command to run on it over SSH, what counts as a problem, and what to do about it: alert, restart a service, kill a process, or reboot. **Test** runs it once and shows what it read. Each check gets its own chart on Device Stats.
- **UniFi Network JVM GC Thrash** - the first template, for Cloud Gateways: catches the Network application stalled in garbage collection (routing fine, UniFi Console unresponsive) and restarts it (#1224, thanks @jakerobb for the report).

## Adaptive SQM

- **Fix: the download shaper could drop to 0 Mbit after a firmware upgrade** - the rate scripts leaned on `bc`, an apt package that apt often can't restore after a UniFi OS upgrade; they use `awk` now, and never write a rate that isn't a positive number. **Redeploy Adaptive SQM once** (the Adaptive SQM page prompts you).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `release/2.9` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout release/2.9 && git reset --hard origin/release/2.9 && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.6 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.6)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.6

> **On-Site Agent update (the v2.8.0 Agent, unchanged in v2.8.1-v2.8.6):** if you skipped v2.8.0, the measured per-client WAN accounting needs the v2.8.0 Agent on your UniFi Gateway, and the switch-port naming fix needs it on any Agent that does your SNMP collection. Open **Settings - Multi-Site**, expand your site, and run the upgrade command there; on a UniFi Gateway, **Run It for Me** runs it for you over SSH. Your enrollment is kept, and the app prompts you when an Agent is behind. If you updated on v2.8.0-preview8, or on v2.8.0-v2.8.5, you're set.

Performance Tweaks unlocked on UniFi OS 6.0.9 EA for the UCG line, plus fixes to Firmware Rollout and WAN speed tests. See the [v2.8.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0), [v2.8.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1), [v2.8.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.2), [v2.8.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.3), [v2.8.4](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.4), and [v2.8.5](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.5) release notes for what's new in v2.8.0+.

## Performance Tweaks

- **UniFi OS 6.0.9 EA on the UCG line** - verified and supported (live-verified on a UCG-Fiber). The UXG line's ceiling stays at 6.0.5.
- **Fix: Update and Redeploy did nothing on firmware past the ceiling** - on a tweak you already had installed, the confirmation opened and then closed without deploying or saying why. The firmware check now applies to new deploys only, and a refused or failed deploy tells you the reason (#1226, thanks @sergiopadure for the report).

## Firmware Rollout

- **Fix: a switch upgrade still raised Device Offline and WAN outage alerts** - with the usual alerts set to skip, a rollout held them only for the devices directly behind the switch. It now holds them for everything that switch cuts off, which on a self-hosted UniFi OS Server can be most of the site.

## Alerts & Schedule

- **Fix: two WAN speed tests scheduled for the same time** - the second one failed with "WAN speed test returned no result". Scheduled WAN speed tests on a site now take turns, and one that finds a test already running waits for it instead of failing (#1225, thanks @marchingon12 for the report).
- **Fix: a failed scheduled WAN speed test was recorded as Success with 0 / 0 Mbps** - it now fails the run with the test's own error.
- **Fix: a failed Gateway (Direct) test showed a block of JSON as its error** - on a schedule and on the WAN Speed Test page. It now shows the error message itself.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.5

> **On-Site Agent update (the v2.8.0 Agent, unchanged in v2.8.1, v2.8.2, v2.8.3, v2.8.4, and v2.8.5):** if you skipped v2.8.0, the measured per-client WAN accounting needs the v2.8.0 Agent on your UniFi Gateway, and the switch-port naming fix needs it on any Agent that does your SNMP collection. Open **Settings - Multi-Site**, expand your site, and run the upgrade command there; on a UniFi Gateway, **Run It for Me** runs it for you over SSH. Your enrollment is kept, and the app prompts you when an Agent is behind. If you updated on v2.8.0, v2.8.0-preview8, v2.8.1, v2.8.2, v2.8.3, or v2.8.4, you're set.

Security Audit now recommends UniFi Network's new port lock and can alert you when a scheduled audit turns up new findings. On a switch you monitor over SNMP, a wired client's online state now comes from the port itself rather than from UniFi Network's client list, on Client Performance and the Live View maps. Plus fixes on Live View, Client Performance, and ISP Health. See the [v2.8.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0), [v2.8.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1), [v2.8.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.2), [v2.8.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.3), and [v2.8.4](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.4) release notes for what's new in v2.8.0+.

## Security Audit

- **Missing Port Lock** - recommends UniFi Network's new Lock Port to UniFi Device (Early Access, 10.6.101 or later, on UniFi switches running firmware 7.6.2 or later) for a port with one UniFi device on it, with a **Port Lock Available** note where it could replace a MAC Address Filter or a Port Profile. Clients behind an access point or downstream switch are not affected by the lock.
- **Fix: port recommendations used setting names UniFi Network 10.6 retired** - on 10.6 or later they now name Port Security, the MAC Address Filter, and Port Profiles instead of Restricted and Ethernet Port Profiles.

## Alerts & Schedule

- **Security Audit: New Recommendations and New Info Findings** - two new rules, on by default, that alert when a scheduled audit finds more recommendations or Info findings than the one before it. Expect them on your first scheduled audit after updating if the port lock findings apply to your network.

## Client Performance

- **Wired clients online and offline by the port** - UniFi Network is slow to notice a wired client come and go. On a switch you monitor over SNMP, the switch port decides instead: online while the port is up and carrying the client's traffic, offline once the link drops. A port shared by more than one device is left to the Console. No SNMP, no change.
- **Fix: coming back to the page on a phone replayed stale readings** - switch away from Client Performance and back, and the signal and PHY rates churned through a backlog of readings taken while you were gone, for as long as you had been away. The page now sits quiet while it is hidden and paints the current reading when you return.
- **Fix: a wired client on a gateway port showed 10 Gbps** - the port card read the gateway's port capability rather than the negotiated speed. It now shows the same speed as Port Statistics and UniFi Network.

## Monitoring

### Live View

- **Wired clients on the maps follow the port too** - live and in playback, both maps draw a wired client by the same rule: gone while its port link is down, back when it is up. The 3D map's playback now also hides a client that was not connected at the scrub instant, as the 2D map already did.
- **Fix: a quiet wired client vanished from playback** - scrub to an instant between two of UniFi Network's per-client traffic updates (they are minutes apart) and a wired client that was there the whole time was drawn as gone. It now stays.
- **Fix: a port that went quiet or down kept its last rate** - Port Statistics and a wired client's card on Client Performance held the last computed rate for minutes after the port's counters stopped moving. The rate now reads idle within a minute, and at once when the link is down.

### ISP Health

- **Target down** - a host you monitor directly, such as your ISP's speed test server, is not a hop on the path, so its going dark says the host was down, not that a route changed. It now gets its own Target down entry in Path & Congestion Events, named by the host, and its downtime no longer counts against that network's grade. Its packet loss was already kept out of the Packet Loss factor and still is. Traced hops are unchanged.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.4-preview

Preview of what's coming in the next patch. See [v2.8.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.3) for the latest release.

This one is out early to get the Fan Control Tuning fix to anyone on UniFi OS 6.0.x Early Access: on 6.0.5 and 6.0.7 the gateway has been running UniFi's factory fan setpoints whatever you deployed, so a tuned 65 C setpoint did nothing. Also in the build: the Wi-Fi Optimizer stops recommending a narrower channel off a bad width reading, and SFP ONT sticks with a known DDM read glitch can have it filtered out of alerts and charts.

## Performance Tweaks

- **Fix: Fan Control Tuning had no effect on UniFi OS 6.0.x EA** - UniFi OS 6.0 changed which service controls the fan, so the gateway kept UniFi's factory setpoints. **Redeploy it on UniFi OS 6.0.x EA or later.**

## Wi-Fi Optimizer

- **Fix: a false Unused Width recommendation** - a client that had negotiated 160 MHz could be read as 80 MHz, and the AP would be told to narrow. Channel Recommendation shared the same bad reading. Both now look back two weeks of per-client history, kept in a daily rollup (InfluxDB is a little busier for about fifteen minutes after updating, once).

## Monitoring - SFP Stats

- **Ignore single-poll DDM spikes on SFP ONTs** - a known DDM read pattern on some SFP ONT sticks: temperature and RX power jump together for one poll, then return to normal, raising High Temperature and RX Power Low alerts and drawing spikes on the charts. **Off by default; turn it on under SFP Alert Thresholds.** Anything that holds for two polls still alerts.

## Firmware Rollout

- **Fix: Device Offline alerts right after a Network application update** - devices re-adopt for a minute or two after the rollout reports complete, and that minute fell outside the quiet window even with **Skip the usual offline and restart alerts** ticked.

## Dashboard

- **Fix: a Console upgrade recorded as a power loss** - on a slow boot, a UniFi OS Console's reason could be copied from a previous boot (seen on a UCG-Fiber upgrading to UniFi OS 6.0.7). Reasons already on file are re-read and corrected after updating.

## Fixes

- Also fixed: a repeated "'First'/'FirstOrDefault' without 'OrderBy'" warning filling the application log (#1210, thanks @bondskin); and on Multi-Site installs, each site's hourly usage rollups now run at their own minute instead of all on one.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build. `dev` is rebuilt when a release ships, so the reset is what keeps a later update from stopping on a diverged branch - it discards local changes to the checkout:
```bash
cd NetworkOptimizer && git fetch origin && git checkout dev && git reset --hard origin/dev && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.3

> **On-Site Agent update (the v2.8.0 Agent, unchanged in v2.8.1, v2.8.2, and v2.8.3):** if you skipped v2.8.0, the measured per-client WAN accounting needs the v2.8.0 Agent on your UniFi Gateway, and the switch-port naming fix needs it on any Agent that does your SNMP collection. Open **Settings - Multi-Site**, expand your site, and run the upgrade command there; on a UniFi Gateway, **Run It for Me** runs it for you over SSH. Your enrollment is kept, and the app prompts you when an Agent is behind. If you updated on v2.8.0, v2.8.0-preview8, v2.8.1, or v2.8.2, you're set.

Two Firmware Rollout fixes for some UniFi OS / Network upgrade edge cases, and some small fixes to the Client Performance - Data Usage charts. See the [v2.8.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0), [v2.8.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1), and [v2.8.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.2) release notes for what's new in v2.8.0+.

## Firmware Rollout

- **Fix: a UniFi Network update the Console accepted but never installed** - UniFi OS 5.1.31 can accept the update command, fail inside its own installer without anything upgrading, and report no error, from the UniFi Console's own Update button as much as from us (a UniFi OS flaw, fixed in 5.1.33). The rollout used to wait fifteen minutes and move on. It now notices the Console reporting the failure within a couple of minutes, installs the correct Network build over SSH, and carries on once the Network app is up.
- **Fix: a refused UniFi OS channel switch installed the wrong build** - if the Console would not take the channel the plan asked for (ours answered No permission), the rollout installed whatever the Console was already offering, which on a Console sitting on Early Access meant an EA build would get installed. It now declines a build from any other channel, tells you why, and installs the planned image over SSH when the plan captured one.

## Client Performance - Data Usage

- **Fix: the chart lagged a time range picked on another tab** - changing the range on Speed or Signal and coming back to Data drew the old range's chart while the new totals loaded.
- **Fix: two quick range changes flashed the empty state** - the cards keep their spinner now and show the range you ended on.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.2-preview2

Preview of what's coming in the next patch. See [v2.8.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1) for the latest release.

Adaptive SQM can now learn your line's own weekly congestion curve instead of assuming one for the connection type, and on cellular, satellite, and fixed wireless the upload rate follows the schedule too. UniFi OS 6.0.7 EA, the first 6.0.x release for the UCG line, also gets Performance Tweaks support. Second preview: a learned profile now shapes from what the line measured, and ISP Health stops asking for discovery on a site that has a pre-configured second WAN.

## Adaptive SQM

- **Congestion Profile Learning** - a week of brief hourly gateway speed tests, taken only while the WAN is idle, builds the congestion curve from what your line actually does hour by hour and day by day. One odd reading never becomes a dip in the schedule, and **Severity** tunes a learned curve exactly as it tunes the built-in one.
- Each sample moves real data: about 150 MB on a 250 Mbps line, so up to 25 GB across the week. The card shows the estimate for your speeds before you start, which matters on a capped cellular plan.
- **Deploy Settings once after updating, before you start learning.** Adaptive SQM's own adjustments stay out of the way during a sample only with the updated scripts on the gateway; the card tells you while that is still needed.
- **A learned profile shapes from what the line measured** - in the first preview it was still applied against the plan speed you entered, so the ceiling never quite matched the line. The peak the week measured is the ceiling now, the "use learned peaks as nominal" option is gone, and a gateway sample that comes back at zero counts as a failed one.
- **Upload Strength** - on Fixed LTE/5G, Starlink, and Fixed Wireless (WISP), the upload rate can follow the congestion schedule too, never below half of nominal. Existing setups keep a static upload rate until you move the slider.

## Performance Tweaks

- **UniFi OS 6.0.7 EA on the UCG line** - verified and supported (bench-verified and lab-tested on UCG-Fiber). The UXG line's ceiling stays at 6.0.5.

## Monitoring

### Live View

- **Fix: Bandwidth Hogs during playback** - scrubbing back showed one set of figures, then replaced them a couple of seconds later. It shows one answer now, and on a site with a Gateway Agent it arrives seconds sooner.

### ISP Health

- **Fix: asked for Upstream Discovery you had already run** - if UniFi Network has a pre-configured, never-cabled Internet 2 sitting first in the failover order, it reports that as your primary WAN, and ISP Health believed it over the connection your traffic actually uses. It now scores the WAN Upstream Discovery traced (#1207, thanks @khiles for the database dump).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout dev && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.2-preview

Preview of what's coming in the next patch. See [v2.8.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1) for the latest release.

Adaptive SQM can now learn your line's own weekly congestion curve instead of assuming one for the connection type, and on cellular, satellite, and fixed wireless the upload rate follows the schedule too. UniFi OS 6.0.7 EA, the first 6.0.x release for the UCG line, also gets Performance Tweaks support.

## Adaptive SQM

- **Congestion Profile Learning** - a week of brief hourly gateway speed tests, taken only while the WAN is idle, builds the congestion curve from what your line actually does hour by hour and day by day. One odd reading never becomes a dip in the schedule, and **Severity** tunes a learned curve exactly as it tunes the built-in one.
- Each sample moves real data: about 150 MB on a 250 Mbps line, so up to 25 GB across the week. The card shows the estimate for your speeds before you start, which matters on a capped cellular plan.
- **Deploy Settings once after updating, before you start learning.** Adaptive SQM's own adjustments stay out of the way during a sample only with the updated scripts on the gateway; the card tells you while that is still needed.
- **Upload Strength** - on Fixed LTE/5G, Starlink, and Fixed Wireless (WISP), the upload rate can follow the congestion schedule too, never below half of nominal. Existing setups keep a static upload rate until you move the slider.

## Performance Tweaks

- **UniFi OS 6.0.7 EA on the UCG line** - verified and supported (bench-verified and lab-tested on UCG-Fiber). The UXG line's ceiling stays at 6.0.5.

## Monitoring - Live View

- **Fix: Bandwidth Hogs during playback** - scrubbing back showed one set of figures, then replaced them a couple of seconds later. It shows one answer now, and on a site with a Gateway Agent it arrives seconds sooner.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.8.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout dev && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.8.1 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.1)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.1

> **On-Site Agent update (the v2.8.0 Agent, unchanged in v2.8.1):** if you skipped v2.8.0, the measured per-client WAN accounting needs the v2.8.0 Agent on your UniFi Gateway, and the switch-port naming fix needs it on any Agent that does your SNMP collection. Open **Settings - Multi-Site**, expand your site, and run the upgrade command there; on a UniFi Gateway, **Run It for Me** runs it for you over SSH. Your enrollment is kept, and the app prompts you when an Agent is behind. If you updated on v2.8.0 or v2.8.0-preview8, you're set.

A multi-site hardening patch: the UniFi Console certificate check now applies through an On-Site Agent, enrollment tokens are short-lived with a one-click reissue, and re-enrolling an agent is just the install command with a new token. Also a scheduled Firmware Rollout drops anything you updated by hand in the meantime, the Client Selector keeps up with devices coming and going, and the app makes fewer calls to your UniFi Console. See the [v2.8.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0) for what's new in v2.8.0+.

## On-Site Agent

- **Console certificate validation through an agent** - **Ignore SSL certificate errors** now applies the same whether a site's UniFi Console is reached directly or through its On-Site Agent. Agent sites used to have the box pinned on with a note that validation wasn't available through the agent, so the pin is gone and your setting is honored on both paths. A site that had the box unchecked before it moved behind an agent simply goes back to validating, as it did on the direct connection.
- **Enrollment tokens expire after one hour**, down from 24, and the install panel has a **New token** button that reissues one and updates every install command with it, including **Run It for Me** on the gateway. To rotate an enrolled agent's key, remove the agent and add a new one.
- **Re-enrolling an agent is the install command with a fresh token** - re-running an agent installer with a token re-enrolls only when that agent has been removed in the app; otherwise it upgrades in place, so the install command you saved is a safe upgrade command. All three installers now print their uninstall command when they finish.
- **Fix: Turning off "An agent collects for this site" stops the agent's SNMP polling** - on the default / main site, switching it off handed SNMP back to the server but never told the agent to stop, so a gateway agent kept polling every device at the fast cadence alongside the server until it was restarted. It now stops within a minute.

## Client Performance

- **The Client Selector keeps up** - devices that come online or drop off while the page is open now show it in the roster and the online dots without a reload. Before, the list was whatever page load saw.
- **Speed test results refresh on your own device over VPN** - viewing your own client over Tailscale, Teleport, or a VPN, new speed test results didn't appear until a manual refresh. They do now.

## Firmware Rollout

- **A waiting rollout drops what you already updated** - update a device or the Console yourself while a rollout is scheduled, and within the hour it leaves the plan with a note saying why. A rollout with nothing left cancels itself and tells you.

## Client Speed Test

- **Fix: macOS native installs behind a reverse proxy save results again** - results from the browser speed test were not saving, and its View Results link pointed at the speed test host instead of Network Optimizer. Re-run the native installer and both work as they always have on Windows and Docker (thanks @Jason-Morcos for the report, #1092).

## Monitoring - Live View

- **Double-click always opens the client** - on the **3D LAN Flow Map** and **LAN Topology Flow Map**, double-clicking a client the map had drawn before the console knew its address (a client that just associated, or a client during playback) did nothing. It now opens that client's page using its last known address, for clients seen in the past two days.
- **Fix: Bandwidth Hogs stops polling when you leave** - leaving Live View while the **Bandwidth Hogs** card was still loading could leave it polling your UniFi Console in the background, roughly doubling the Console's background calls until the next restart. If your Console has looked busier since v2.8.0, this was it.

## Fixes

- **Fewer calls to your UniFi Console** - the network configuration is now read once a minute and shared, instead of on every device and topology discovery. On agent-fed sites that was several calls a minute for a document that only changes when you edit a network. Adaptive SQM's deploy and a Security Audit re-run still read it fresh, so a change you just made is what gets checked.
- **A missing credential key stops the app instead of silently orphaning your passwords** - if the file that encrypts stored credentials can't be read or created, the app now refuses to start and says which file. Before, it quietly fell back to a key that changed on every container restart, and every stored password decrypted to nothing. No working install is affected: the only way to hit it is a data directory the database can't use either.
- Also: a handful of small UX improvements to the agent panel on Settings - Multi-Site, and to Users and Access on Settings - Identity.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview8

> **On-Site Agent update (optional):** this build's Agent stops a switch port changing names after a passing SNMP failure (see Monitoring below). It only matters on a site whose Agent does the SNMP collection. Open **Settings - Multi-Site** (your site's agent row) and press **Run It for Me** under the upgrade command, or run the upgrade command yourself; the app will offer the update either way. Everything else in the build works with the Agent you have.

Start with the [v2.8.0-preview7 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0-preview7); this note only covers what changed since.

The AP Agent goes to work in the Wi-Fi Optimizer: issues graded by what the radios measure, a pin to hold a radio on its channel, and Acknowledge for the issues you've decided to live with. A console-only site sees the same Wi-Fi Optimizer as before.

## Wi-Fi Optimizer

Anything the agent adds is per access point; APs without one keep the console's data. Your access points pick up the new AP Agent on their own.

### Overview - Health Issues

- **Acknowledge** - hides an issue under the **Acknowledged** tab but keeps it scored, like Security Audit. A weak-signal device stays acknowledged wherever it roams.
- **Deliberate configuration** - a fixed channel, fixed TX power, or per-AP width you set yourself becomes an Info-level check with a hint, not a correction.
- **Fix: Apply to All APs on mesh sites** - width advice on a band with a mesh backhaul is per-AP now, and the backhaul radio is never asked to narrow.
- **Co-Channel Interference** - groups radios by the spectrum they share, so overlapping 320 MHz radios on different channel numbers are caught; agent-covered radios grade it by measured airtime.
- **High TX Retry Rates** - per-band thresholds (2.4 GHz gets more slack than 6 GHz), and one bad device no longer raises a whole radio.
- **Measured issues** (AP Agent) - **Raised Noise Floor**, **High Radio Utilization** says whose airtime it is, **Sticky Clients** that joined weak and never left, **High Latency Despite Good Signal**, and **Unused Width** for a 160 MHz radio no roaming client has used more than half of this week.

### Channels - Channel Recommendation

- **Pin** - holds a radio where it is; the plan works around it until you unpin.
- **Measured 320 MHz blocks** (AP Agent) - a 320 MHz channel number doesn't indicate which block the radio occupies, so the map, **Bonded** range, overlap warning, and RF Environment were guessing. The agent reads it off the radio now.
- **Width recommendations** (AP Agent) - the plan can propose narrower (no roaming client used more than half of it this week) or wider (clients can use it and the air is quiet), never on 2.4 GHz or a backhaul radio.

### RF Environment - live neighbors and spectrum

- Covered APs contribute their own scan tables: neighbor sightings seconds old instead of minutes, and quick-scan skips APs already scanning.

## Monitoring

- **Fix: a switch port could change names after an SNMP hiccup**, showing as 0/3 instead of its label with its history split. It keeps its name now, and history written under the raw name still reads back everywhere.

### Live View

- A speed test result's time link opens Live View with the tested client or device picked out on both maps.
- **Fix: playback drew links idle that live showed busy** - an AP-to-switch link, wired clients just after a restart, and anything a fast scrub had not loaded yet.
- **Fix: Bandwidth Hogs WAN shares add up** - a client's **Share** in **Live** - **WAN** is its share of the listed clients' WAN traffic now, so the column totals 100% instead of reading high or low.

## WAN Speed Test

- The Speed, Latency, Loaded Latency, and Jitter charts (and **Client WAN Test**) get Client Performance's tooltip: one dot per line, rows in the order the lines sit.

## Performance Tweaks

- **UniFi OS 6.0.5 EA** - verified and supported on the UXG line. UCG ceiling unchanged.
- **UXG-Max** - supported, with Fan Control Tuning and Logging Offload.

## Firmware Rollout

- **Fix: a UXG gateway upgrade no longer alerts on itself** - its reboot raised a WAN outage and an offline alert per device behind it. Suppressed now, as a Cloud Gateway OS update already was.
- **Fix: a waiting plan no longer offers a downgrade** - the "since this plan was scheduled" check could count a device the console offers an older build than it runs, and Re-plan put that in the plan. Only newer builds count now.
- **Autopilot plans when you turn it on** - the plan lands with the save instead of on a later tick, and when there is nothing to plan the page says why (a build still aging, nothing newer, the console not answering).

## Security Audit

- **Fix: isolation by firewall rule is judged in rule order** - an allow ahead of the block used to still read as isolated, so a Security or IoT VLAN with an earlier allow could pass. First match wins now, as on the console.

## Fixes

- **Input hardening** - from a private security review: certain values that reach gateway commands and InfluxDB queries that had injection potential are now input-validated, alert channel configs are no longer returned to Viewers by the API, and an agent tunnel can only act on its own connections. Note: the only Gateway security attack surface that was present was for admins to inject into their own managed Gateways, or for an authenticated Viewer (only applies if you have multiple users) to inject malicious commands to their site Gateway via Network Tools TCP ping feature. Thanks to @Optic00 for the review.

## Device Support

- **ECS-24S, ECS-48S, Enterprise NAS, and Travel Router Long-Range** - named and pictured wherever they appear, instead of showing a raw model code.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview7

Start with the [v2.8.0-preview6 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0-preview6), and go back from there for more detail - everything in those builds is in this one, and this note only covers what changed since.

Preview6 was about Wi-Fi 7 MLO mesh, and this one picks up where it left off: filled in a gap when UniFi Network reports the child's side of the backhaul, so the child card, the maps, and the trace read the child's own numbers. Also an AP Agent fix for client channel width, a round of fixes to the measured WAN accounting, one pick for which agent serves a speed test on a two-agent site, and UniFi Building Bridge pairs on both flow maps.

## Fix: Wi-Fi 7 MLO mesh from child AP

When UniFi Network reports an MLO backhaul from the child's end, everything that shows that perspective now uses it.

### Wi-Fi Optimizer

- A child's **Mesh Uplink** block shows each link as the child measures it; the 6 GHz link had been showing the parent's reading.

### Monitoring - Live View

- The 2D and 3D maps take the child's own readings for the backhaul.

### LAN Speed Test

- The mesh hop's trace tooltip reads the child's own links.
- A test to a mesh AP whose backhaul is faster than its wired uplink now grades against the wire, and the tooltip says which link bounds each direction. It was grading against the backhaul and coming out Poor.

## Fix: Client channel width

On an access point running the AP Agent, a client's channel width was the radio's, not the client's: a phone on a 320 MHz radio read as 320 MHz when it had connected at 160. Your access points pick up the updated AP Agent on their own.

### Client Performance

- The width in the header and the **Connection** history is now the client's. History recorded before this build keeps the old value.

### Monitoring history

- Every client sample from an AP Agent access point stores the client's width, so anything reading it back, including the client rate history behind **Channel Recommendation**, sees clients at their real width.

## Wi-Fi Optimizer - Channel Recommendation

- A channel move UniFi Network never logs (Channel AI's moves, it turns out) now starts its soak on the next refresh instead of hours later.

## Client Speed Test

- A client Wi-Fi test graded against the link rate seen at trace time, not the rate the test ran at, so a phone could grade at 565% of its link. It now grades against the wire that actually bounds the path.

## Monitoring - 3D LAN Flow Map and LAN Topology Flow Map

- UniFi Building Bridge pairs are on both maps: both units, the wireless span between them, and the far building's switches, APs, and clients behind it. Before, the far building's gear hung off nothing.
- The span carries its own band, signal, PHY rates (60 GHz, or 5 GHz when it has fallen back), and live and timeline throughput. Built against a captured site, not my own - if yours draws oddly, tell me what you see.

## Measured WAN accounting

### Monitoring - Live View - Bandwidth Hogs

- Rows UniFi Network can't put a name to no longer appear; the one you may have seen was your ISP's edge device as a bare MAC.
- A shared-port row (a hypervisor's interfaces on one switch port) counts only the devices that live on that port, and is named after the port.
- Uplink and backhaul ports never appear as clients; over a long window one could show up carrying terabytes.
- The 24h, 7d, and 30d LAN + WAN views load faster.

### Client Performance - Data Usage

- A wired client that has gone offline keeps its LAN figures, opened directly or from its **Bandwidth Hogs** row. A PC that was busy all day read zero after it shut down.

## Fix: Speed test host on a two-agent site

A site with an agent on the UniFi Gateway and another on a separate box now makes one pick for which agent serves its speed test, and every surface uses the same one.

### Client Speed Test

- Clients are sent to the agent that hosts the speed test; before, the link could change from one visit to the next.

### LAN Speed Test

- The **Gateway Speed Test** is back, and it and the UniFi Device and Custom LAN tests run from the separate box rather than the Gateway. A site whose only agent is on the Gateway is unchanged.

### Speed Test Tracing

- **Only if you've set a speed test URL override:** traces now start at that box, so they follow the path the test actually took.

### Multi-Site

- The auto-detected URL hint in **Settings - Multi-Site** agrees with the link.
- Also fixed: a freshly installed Gateway agent's row showed its WAN IP instead of **Gateway** until the site panel was reopened; and the **Run It for Me** hint says whether it runs the install or the upgrade command.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview6

> **On-Site Agent update (Gateway installs):** the measured WAN accounting from preview5 needs a 2.8.0 preview Agent on your UniFi Gateway - if you already updated it on preview5, you're set and there's nothing to do again. Otherwise, open **Settings - Multi-Site** (your site's agent row) and press **Run It for Me** under the upgrade command to have the app run it over SSH - or SSH to the Gateway and run it yourself. Either way the install script fetches the newest 2.8.0 preview binary for you and keeps your existing enrollment.

Start with the [v2.8.0-preview5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0-preview5), and go back from there for more detail - everything in those builds is in this one, and this note only covers what changed since.

This build is about Wi-Fi 7 MLO mesh. Network Optimizer now shows the backhaul in full - each link on its own, and the combined capacity they add up to - on the AP cards, the topology maps, and speed test traces. You'll need a Wi-Fi 7 mesh pair with UniFi Network's **Mesh MLO STR** setting on to see any of it; classic single-link mesh is unchanged throughout.

## Wi-Fi Optimizer

- **Overview** - a meshed AP's **Mesh Uplink** and **Mesh Child** blocks now show each MLO link on its own row: band, signal, and link rates, with **(MLO)** on the label. The child's card gets the full picture even when UniFi Network doesn't report it there.
- **Channels** - an MLO backhaul shares a channel on every band it runs on, and that's the link working, not a conflict: **Co-Channel Interference** and **High Power Overlap** no longer flag the pair on those channels, and the **Mesh** badge shows on every band the backhaul occupies, not just the one the child reports.
- **Channel Recommendation** - recommendations treat every band of an MLO backhaul as a mesh pair, so they won't move one end of the link without the other.
- The 6 GHz 320 MHz narrowing suggestion no longer fires for APs carrying a mesh backhaul on 6 GHz - narrowing that band would halve the backhaul.

## Monitoring - Live View

- The 2D and 3D maps show a mesh backhaul at the pair's combined link speed, live and during playback - the hover tooltips tag the reading **(MLO)** - and the traffic crossing it counts every link.

## Speed Test Tracing

On LAN and WAN speed test results with a mesh AP in the path:

- The AP-to-AP hop is rated at the pair's combined capacity - the links run at the same time, so that's what a test can actually push through - and the bottleneck and expected-speed math use the same figure.
- The mesh link's tooltip reads **Wireless Mesh (MLO)**: the combined rate, then each link with its band, channel and width, signal, and rates.

## Multi-Site

- Each site agent now shows its LAN IP next to its name, or **Gateway** when it runs on the UniFi Gateway itself, so you can tell at a glance which box an agent is on.
- Also changed: the outdated-agent warning now reads **Agent needs update**; and the button beside it is just **Upgrade**, since on Gateway installs it opens a one-click run rather than only a command to copy.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview5

> **On-Site Agent update (Gateway installs):** the measured WAN accounting below needs this build's Agent on your UniFi Gateway. Open **Settings - Multi-Site** (your site's agent row) and press **Run It for Me** under the upgrade command to have the app run it over SSH - or SSH to the Gateway and run it yourself. Either way the install script fetches the newest 2.8.0 preview binary for you and keeps your existing enrollment. One-time for this preview; everything else in the build works with the Agent you have.

This is the fifth preview of v2.8.0. Start with the [v2.8.0-preview4 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0-preview4), and go back from there for more detail - everything in those builds is in this one, and this note only covers what changed since.

Per-client WAN usage stops being an estimate. An On-Site Agent running on your UniFi Gateway now measures each client's WAN traffic right at the Gateway, and Bandwidth Hogs, its playback, and Client Performance all read the measurement instead of the estimate.

## Multi-Site

- **Run It for Me** - the gateway agent install and upgrade commands in **Settings - Multi-Site** now come with a button that runs them for you over SSH, showing the output live in the page. It needs the Gateway's SSH details configured; sites monitored through the agent tunnel can use it too, and the copy-paste commands stay as they were.

## AP Telemetry

- **AP Agent on U6 - call for testers** - U6 access points on firmware before 8.8.5 failed the AP Agent deploy: that firmware doesn't ship the SFTP piece the transfer used. The deploy now checks what each access point actually has and falls back to SCP or a plain direct copy, so those builds should get the agent too. We don't have a U6 on the old firmware to prove it against, so if you do: turn it on under **Settings - AP Telemetry** and let us know how it went in [#1182](https://github.com/Ozark-Connect/NetworkOptimizer/issues/1182).

## Monitoring - Live View

### Bandwidth Hogs

- **Measured WAN from your Gateway** - with an On-Site Agent on the UniFi Gateway, every client's WAN figure is measured at the source: live, at the playhead, and in Data usage. The Share column tooltip says "measured on the Gateway" when it is, and the estimate stays as the fallback for sites without a Gateway Agent. Gateway CPU impact < 1% on a UXG-Fiber and UCG-Fiber fleet, tested over 2 days.
- Data usage picks one source per stretch: the measurement for the hours the Agent covered, UniFi Network's traffic report for the history before it - never both for the same hour.
- The Agent counts bytes per client and nothing else: no destinations, no ports, no per-flow records ever leave your Gateway.
- Also fixed: a WAN filter carried in from another page sticking on the live tiles after tabbing away and back; remotely monitored sites showing WAN rates without the "% saturated" line (and missing WAN pills) until a page refresh; and the Data view switch flashing "no data" instead of a spinner.

## Client Performance

- **Live Throughput** now shows the measured WAN share inside the totals: a dashed pair in the same download and upload colors, filled darker, so you can see how much of what a client is moving is internet traffic and how much is local. Needs the Gateway Agent; without it the chart is unchanged.
- **Fix: a link to your own device now lands in own-device mode** - following a Client Performance link that carried your own address kept the page in remote view, holding back the walk-test features until you pressed **This device**. It now recognizes your own address and lands in own-device mode directly.

### Walk Test: Roam

- **Fix: steering now plays clean with 802.11r (fast roaming)** - **Roam** briefly guards against the client hopping straight back, and that guard is a short ban - which answers even fast transitions with a refusal that clients read as a hostile AP, so a client could sit out on a weak AP for minutes rather than retry. On 802.11r networks the guard is a re-ask instead of a ban - the client is steered again, with the AP it bounced back to off the candidate list so a same-AP band change can't satisfy it. Networks without fast roaming keep the temp ban as it was. The update reaches your access points automatically.
- **Fix: the page could flash between 5 GHz and 6 GHz** - after a same-AP band hop the departed link's stats lingered for a moment and kept winning the "which link is active" pick, so the page flip-flopped bands for half a minute. The fresh link wins now.

### Data Usage

- The WAN chart reads the measured series wherever the Agent covered the hour; earlier history stays on UniFi Network's report. The **Local** figure is the counter total minus WAN, so it sharpens wherever WAN is measured.
- Measured totals count whole connections: the Gateway reconciles each flow's final byte count when it closes, so even a short burst - a quick speed test, a one-off download - lands in full. Cross-check it with your own iperf3 run; it adds up now.
- **Fix: inflated Local usage for clients on switches without SNMP** - on a site with an On-Site Agent relaying monitoring, a switch read from the UniFi port table had its counters written twice, and a client behind it could show usage several times its real total (throughput was always right). One writer owns a switch's counters now. SNMP-read switches and Wi-Fi clients were never affected.
- **Fix: multi-gig LAN transfers undercounted** - a guard against a rare SNMP counter misread also ate real traffic at multi-gig rates, so a 46 GB transfer from a wired client could show as 15 GB here and in Bandwidth Hogs' wired totals. The guard now catches only the misread; heavy transfers count in full.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview4

This is the fourth preview of v2.8.0. Start with the [v2.8.0-preview3 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0-preview3) if you haven't read them, and go back from there for more detail - everything in those builds is in this one, and this note only covers what changed since.

Who is eating the WAN right now, and who ate the most of it this week: a new Bandwidth Hogs card on Live View. Plus a polish pass on Client Performance, most of it on a phone.

## Monitoring - Live View

- **Fix: A spare WAN showed up in the WAN pills** - a WAN with a port assigned but nothing plugged in started appearing on Live View, Network Performance, and ISP Health after a UniFi Network update. It stays out of the way now until it actually comes up. Thanks @bondskin for the report (#1183).
- **Double-click a WAN globe** on the 2D map to open that WAN's ISP Health report, and use **the Live View icon from Client Performance** to go to the 2D or 3D map w/ the client highlighted.
- Also fixed: a roam from a few minutes ago that played back only half way; a Wi-Fi client that went quiet but kept its last throughput on the maps while its Client Performance page was open; and the WAN live chart not filling its card on a phone.

### Bandwidth Hogs

- Who is using the WAN right now, and who used the most of it over the last day, week, or month. A new card above the second map lists the busiest clients, biggest first, each linking to its Client Performance page; scrub the maps and the list follows.
- WAN is the client's share of what left the site; LAN + WAN is everything through its radio or switch port. UniFi Network's per-client figures are WAN-only and lag a little, so at any given moment the WAN split is a best guess when clients are busy locally at the same time, and the card says so when it is one.
- A server or hypervisor with several addresses on one switch port shows as the port, the way the map already draws it, and opens the busiest thing behind it. Double-clicking that node on either map does the same.
- Devices that never touch the internet, a camera streaming to a local NVR for one, stay out of the WAN view instead of being guessed onto it. Anything that hits the WAN shows up on the top consumers list almost immediately.
- _Coming next preview release_: Gateway Agent enhancement to pull live conntrack data for more accurate per-client and per-WAN throughput and data usage stats.

## Client Performance

- **Fix: LAN + WAN usage read far too high** - the Data tab's LAN + WAN totals (and the Local figure under them) could come out tens of times larger than reality, worst on wired devices and on sites with AP Telemetry: a phone at 300 GB a day, a camera at 7 TB. The stored hourly history is rebuilt on this build, newest first, so the last day reads right within minutes and the month within a few hours; expect InfluxDB to be busier while that runs, as it was for the first backfill.
- **Fix: WAN usage on a Wi-Fi client included its local traffic** - a speed test against a NAS showed up as WAN, and Local read zero. WAN now uses the same UniFi Network traffic report as the Applications list, and both now include the traffic UniFi Network could not identify.
- **This device** beside the picker jumps to the device you are browsing from, when it is on the site and not already the one on screen. The Live Throughput card gets the Live View eye, top right, like Latency & Packet Loss.
- Also fixed: Live Throughput trailing the figures above it on Wi-Fi; Select Your Device staying empty on a remotely monitored site; the Data tab's chart coming up blank on a first visit, trailing its own totals by a refresh, and loading much slower than it should on the longer ranges; the Applications list telling traffic UniFi Network could not identify apart from applications we have no name for yet; and the phone layout across the page (charts fill their cards, the Data totals sit side by side, the picker fits).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview3

This is the third preview of v2.8.0. Start with the [v2.8.0-preview2 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0-preview2) if you haven't read them, and go back from there for more detail - everything in those builds is in this one, and this note only covers what changed since.

This one is about Client Performance: what a device actually used, a live throughput chart, and every figure on the page reading from the device's side. It has moved into the main menu to match. The 2D map's playback got some overdue attention too.

## Client Performance

- **Data tab** - a fourth tab showing what the device used over the page's time range. **WAN** is its usage as UniFi Network counts it at the gateway. **LAN + WAN** is everything through its access point or switch port, so local traffic your Console never sees is in it (a NAS copy, a stream from your media server), with the local share estimated underneath.
- **Applications** - the WAN usage broken down by app the way UniFi Network identified it, largest first, with the brand marks you would expect next to Google, Apple, YouTube, Spotify and the rest.
- On the Data tab, ranges up to 24 hours refresh every 30 seconds. 7 days, 30 days, and All read from an hourly rollup that builds itself in the background, so give a fresh install a few hours before those ranges fill in for the past month. _You'll notice increased InfluxDB CPU/HDD usage while this one-time downsampling backfill process runs._
- **Live Throughput** on the Speed tab - a five-minute live chart of the device's download and upload in the same shape as the WAN live chart. Run a speed test and watch it climb.
- **Download on the left, Upload on the right, from the device's side** - the identity row, the speed test result, Speed History, the results table, test details, and the Speed Map popups all read the way WAN Speed Test does now: Download is what the device receives, in blue, Upload what it sends, in green. AP TX leads AP RX for the same reason. The Speed Map on LAN Speed Test and Client Speed Test is unchanged.
- **Now in the main menu**, under Monitoring, with its own icon. It covers wired clients as well as Wi-Fi and has outgrown being a Wi-Fi Optimizer sub-item.
- **Client picker** - matches the words of a search in any order, so "living tv" finds "[TV] Living Room".

## Monitoring - Live View

- **Fix: A device that was offline stays off the 2D map in playback** - a client that had been gone for more than a few minutes came back onto its current access point with zeroed rates, at every instant it was away. It stays hidden until it was actually connected.
- **Tooltips follow playback** - a device or client tooltip you are hovering updates as the timeline moves, live or historic, instead of needing the cursor off and back on.
- **Fix: The map keeps its fit** - while you haven't zoomed or panned (or after pressing Fit), clients joining, leaving, or roaming re-fit the map instead of pushing part of it off screen.
- **Fix: Left-to-right layout** - link throughput labels stack on the link and move clear of device names and rates instead of landing on them, sibling links spread across the gap, and a wired client of the gateway fills the gap between two switches instead of trailing off to the right.
- **Port Statistics for switches without SNMP** - UniFi switches without SNMP now get their port stats from UniFi Network instead, so a USW-Flex-Mini shows up in **Port Statistics**, on the maps, and in its wired clients' LAN + WAN totals.
- **Fix: Double-tap opens a client on a phone** - the maps' double-click to open a client in Client Performance never worked from a touch screen; it does now on both maps.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview2

This is the second preview of v2.8.0. Start with the [v2.8.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.8.0-preview1) if you haven't read them - everything in that build is in this one, and this note only covers what changed since.

Mostly Firmware Rollout judgement. It planned an Early Access build on a site pinned to Release Candidate, and it failed a healthy access point over a two second blip. Both are fixed, along with an MLO roam that could never have worked.

## Firmware Rollout

- **Plans follow the channel you set** - a Release Candidate plan was carrying an Early Access build. Targets are checked against what that channel actually offers for the model now.
- **A brief blip no longer fails a device** - a healthy access point was failed, and its whole model dropped, over a couple of lost pings during the check that follows an upgrade.
- **Failing to upgrade and failing a health check are separate alerts** - both carry the reason now, and name the product rather than the SKU.
- **A device that comes back at the edge of its budget is no longer failed** - one switch was running the new firmware thirteen seconds before the deadline and still had its whole model dropped.
- **Access point downtime estimates** - U7 and E7 were quoted at nearly double the time they actually take, which stretched the whole plan.

## Monitoring

- **PON error totals** on **SFP Stats** and **ONT Stats** - cumulative BIP, HEC, FEC, BWmap, allocations lost, GEM drops, FCS errors, TX drops, and buffer overflows. Columns hide themselves when nothing reports them.
- **PLOAM Uptime** next to PLOAM State. It was already being written to InfluxDB and never read back.
- **LAN Topology Flow Map** - the left-to-right layout is far less spread out vertically.

## Client Performance

- **A View button when a device is remembered** - the picker opened with your device already selected and nothing to click to accept it.
- **Picking your own device lands on the bare URL** instead of stamping an address that only means you, from that browser.
- **Managed sites ask the on-site agent who you are** - a managed site arrives over the WAN, so the server sees its public address, which with colliding private ranges could match a different client.

## Client Speed Test

- **Channel width on speed test results** - the Wi-Fi client's width now shows on the path trace and the Speed Map tooltip, which also gained the channel and MLO links it was missing. Results recorded before this show the channel alone.

## Wi-Fi Optimizer - Roaming

- **Steering an MLO client works** - a roam sent to a client running Multi-Link Operation always failed, because the access point could not find it by the address we were using. Access points pick the fix up on their own.
- **A failed roam says why** - it used to report only that something had gone wrong.

## Security Audit

- **The firmware access check needs both Ubiquiti hosts** - it passed on any ubnt.com substring, so a rule naming one host satisfied it while the other stayed blocked.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.8.0-preview1

This is a preview release of v2.8.0. Network Optimizer can read Wi-Fi data straight from your access points now, and most of what is here follows from it: faster live client data, roaming you can drive from the page, and traffic that never crossed the gateway so the Console never saw it. There is plenty other than Wi-Fi too: a wired client now names its switch and port along with the errors and drops on it, Firmware Rollout gained an SSH retry for a device that comes back on its old firmware and no longer loses a UniFi OS build the moment it goes Official, and signal colors now have more range and are consistent in all places. See [v2.7.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3) for the latest release.

## AP Telemetry

New Settings tab that deploys and supervises the AP Agent, a small Go binary pushed to each access point over SSH. Everything below it is optional: without it every page behaves exactly as it does today.

- **Ephemeral by design.** The agent installs into tmpfs and Network Optimizer redeploys it after a reboot or firmware update. The access point keeps zero footprint, and uninstalling is a reboot.
- **Requests are signed, and the token never travels.** HMAC-SHA256 over method, path, timestamp, nonce and body, inside a five minute clock window. The secret crosses the wire once, over SSH, at install, and a new one is minted on every binary deploy.
- Turning the feature off removes the agent from every access point.
- 32-bit ARM only today (armv6l, armv7l, armv8l). An aarch64 access point is refused with a message rather than half-working.
- **A native Linux install builds the AP Agent binary itself.** Docker, the MSI and the macOS installer all ship it; a from-source Linux install needs the extra step in the [Native Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/v2.8.0-preview1/docker/NATIVE-DEPLOYMENT.md#build-gateway-speed-test-binary-optional), or AP Telemetry loads with nothing to deploy.

**One thing I could use help with:** every access point I have been able to measure is U7-class, and they all report armv7l, which is what the agent is built for. U6 series should be the same, but I have not put my hands on one. If you have U6 access points, turn AP Telemetry on and tell me what happens - either it deploys and you start seeing the data, or it refuses and names the architecture it found. Both answers are useful.

## Client Performance

- **Live client data straight from the access point, twice a second.** Half a second to two seconds ahead of WiFiman, measured side by side on the same device, and it follows a client across a roam instead of stalling on the handoff. Falls back to WiFiman and then the Console exactly as before.
- **Roam offers Change Band or Change AP**, and skips the choice when only one applies. Not every client cooperates, and one that will not can end up disconnected, so it is only offered for clients we have already seen roam successfully.
- **A client selector in the page header**, listing every client on the site plus anything seen in the last two days, wireless first. Search by name, by MAC in any shape, or by vendor.
- **Wi-Fi 7 MLO clients show their per-link breakdown on Client Performance and Client Stats.** Client Stats could previously only tell you the SSID had MLO enabled, not whether a client was using it. One measured client's links spanned 56 dB, so the signal and rate readings beside it now always describe the active link.
- **Live download and upload for the client you are watching**, wireless or wired, read from that device's own byte counters on the same poll that produced the PHY rates beside them.
- **A wired client now names its switch and port** and shows the negotiated link speed with that port's errors and drops, where before it just said "Wired". Needs monitoring configured, and the counters are the port's, so an unmanaged switch or a daisy chain behind it counts there too.

## Firmware Rollout

- **A device that reboots and comes back on its old firmware gets a second try over SSH**, rather than failing on the spot. Some devices burn the reboot without installing the image the Console handed them. One retry per device, and if that fails the model still stops like any other failure.
- **A UniFi OS build promoted to Official is offered again, rather than disappearing.** A console set to Early Access or Release Candidate is only told about newer pre-releases, so a build dropped out of the answer the moment it graduated and the site missed it entirely. Firmware Rollout now finds it.

## Monitoring - Live View

- **Per-client Wi-Fi traffic that UniFi Network cannot show.** UniFi Network counts what crossed the gateway, so a client copying to a NAS, streaming from a media server, or running a LAN speed test reads as idle. Reading the counters on the access point measures what is actually on the air.
- **A client that leaves disappears from the map at the access point's speed, not the Console's**, and one that reconnects appears without waiting for a topology rebuild.
- **The LAN Topology Flow Map runs left to right on a portrait screen**, so the tree stacks down a phone or rotated monitor instead of squeezing sideways.

## Alerts & Schedule

- **A wedged radio raises an alert.** Radio health is recorded per radio and the measured CCA wedge signature is what fires it. Reset alerting compares a radio against its own history rather than the other radios in the same access point, because on U7 hardware 6 GHz resets continuously while 2.4 and 5 GHz sit at zero.
- **A Fabric device going offline sent two notifications**, one from ICMP monitoring and one from UniFi device state. Whichever fires first wins now, within a five minute window: ICMP declares offline in about fifteen seconds while device state routinely takes three minutes or more.

## Wi-Fi Optimizer

Client data now comes from the access points first, with the UniFi Console filling in whatever they do not cover. That fixes Band Steering, whose list of steerable clients was always empty.

### Signal Map

- **The simulated heatmap models what a device will report**, not the field at an ideal antenna. It read 5 to 10 dB stronger than measurements everywhere, open air included. Access point to access point paths are unchanged, so interference checks and channel recommendations are not affected.

## Fixes

- **Wi-Fi signal colors disagreed between surfaces and went flat at the strong end.** Four separate band-blind ramps painted dBm readings, so one value drew differently depending on the page. There is one band-aware ramp now, anchored to the class boundaries, reaching 25 dB above the excellent boundary - on 6 GHz everything stronger than -57 dBm had been one identical color.
- **Settings fields sent stale or empty values when you clicked a button without leaving the field first.** Reported as a Local Account connection test failing authentication with correct credentials typed (thanks @djmaxwell1975), and the same gap was closed across gateway and device SSH, SSH key upload, InfluxDB, modem, ONT, cable modem and Starlink configs, iperf3, external speed test servers, notification channels, security audit thresholds, MaxMind, CrowdSec, and Mapbox.
- **Reboot Reasons: a device that crashed during a commanded restart was reported as an abrupt stop.** When UniFi says the restart was initiated, that now wins, with the unclean shutdown noted in the detail.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.8 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.3 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.3)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.7.3-preview2

Preview of what's coming in the next patch. See [v2.7.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.2) for the latest release.


## Cellular Stats

- **More GL.iNet modems** - v2.7.2 added the Mudi 7 (GL-E5800). This round reaches the Spitz AX (GL-X3000), Puli AX (GL-XE3000), Spitz Plus (GL-X2000), Mudi V2 (GL-E750V2), and possibly others, and fixes empty-bus discovery that left some routers unreported.

## Firmware Rollout

- **Alert suppression during UniFi OS updates** - a rollout that includes a UniFi OS update reboots the gateway, which briefly takes every device and the WAN offline. The rollout's own alerts cover it, but the standard monitoring target and WAN outage alerts were also firing. Suppressed now.

- **Autopilot uses the site's timezone** for the plan page and the 12-hour reminder alert, instead of server time on remote sites.

## Dashboard

- **[+] card to enter edit mode** - a placeholder at the end of the grid (site-admin only) that opens layout editing on click, with Done and Cancel duplicated at the bottom.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future builds - previews and releases - arrive on pull. You no longer need to switch back to `:latest` when a release ships: `:preview` gets every release too, so you're always on the newest build.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.7.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.2)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.7.2 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.2)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.7.2

Turning on Multi-Site no longer means restarting the server. The rest is mostly monitoring: GL.iNet 5G routers that never reported anything now do, and every stats tab gets a status table and a current reading alongside the averages.

See the [v2.7.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.1) and the [v2.7.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0) for what came before.

## Multi-Site

- **Enabling Multi-Site no longer needs a server restart** - The Agent tunnel only opened its port at startup, so turning Multi-Site on wrote a setting that nothing read until the next restart. Agents enrolled, dialed home, and got a 502 from the reverse proxy that looked for all the world like a broken proxy route. The port is now open from startup on every install.

## Monitoring

- **Cable Modem Stats, Cellular Stats and Starlink Stats gain the status table** that SFP Stats and ONT Stats already had: downstream and upstream power with SNR for a cable modem, RSRP, RSRQ and SNR for a cellular modem, and obstruction, alignment and signal quality for a dish.
- **Every statistics table gains a Latest column** - the reading right now, next to the mean, min and max, so you can tell a value that is drifting from one that just moved. Error counters also gain a total for the window you are looking at.

### Cellular Modem

- **GL.iNet 5G routers with the modem on the SoC now report** - These carry the modem on the system-on-chip rather than over USB, and needed a different call than the one we sent, so every poll came back as "the modem did not respond". The addressing is now worked out per modem and re-checked if it stops being accepted.
- **Bandwidth was wrong on every GL.iNet modem** - Quectel reports channel bandwidth as an index into a table rather than a figure in MHz, so band n41 running at 90 MHz was recorded as 11 MHz. Not just the SoC models: this affected all of them.
- **Cellular modems now report their hardware identity** - Vendor, model, and radio module - alongside both firmware versions: the cellular module's own, and its host modem device or router. The two are tracked separately because they update independently. UniFi and GL.iNet modems for now; Netgear Nighthawk didn't make this round. Firmware is re-read on every poll, not cached, since Firmware Rollout can change it out from under you.
- **_Coming Soon_** - the same firmware version recording for Cable Modem and ONT monitoring.

## Firmware Rollout

- **A reminder now goes out 12 hours before an unattended start** - Autopilot announced a plan when it booked it, which for a Sunday 3 AM window picked on a Monday was nearly a week ahead, and a manually scheduled plan was never announced at all. Postponing a plan re-arms the reminder, and a plan booked at short notice is not announced twice.

## Security Audit

- **Dismiss is now Acknowledge** - Dismiss implied the finding was written off. It only hides the issue from the list, and it stays scored exactly as before, which the button's tooltip now says outright.

## Settings

- **Settings sections link to the pages they configure** - Monitoring, Adaptive SQM Monitor, LAN Speed Test Settings, External Speed Test Servers, Security Audit, Alert Channels and Threat Intelligence all gained the link icon.
- **Speed Test Settings is now LAN Speed Test Settings** - iperf3 is all it configures, and the old name suggested it covered the WAN tests too.

## Fixes

- **Dashboard editor UX improved** - The Dashboard edit mode was awkward in that it didn't show you cards to stack that were already part of another stack. Now it lets you "steal" cards seamlessly from any other stack.
- **The signal reading on Client Performance was clipped to an unreadable sliver** - A change made for the Cable Modem and ONT level bars reached it by accident. It reads normally again.
- **Event icons on charts were nearly impossible to hover or press** - You had to catch the icon almost exactly; the whole box now works. On SFP Stats and ONT Stats they also stopped responding entirely once the PON charts refreshed, until a time range change redrew them.
- **A deep link to an off-screen tab left the tab strip parked at the start** - Clicking into ONT Stats from its Dashboard card landed on the right tab, but on a phone the strip stayed aligned at the first tab. The open tab is now brought into view when it changes, and hand-scrolling the strip is never overridden.
- Also fixed: a few modem polls that could report success when the command behind them had actually failed.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.7.1

**On v2.7.0 with multi-site enabled on a non-Docker install, and cannot reach the app in a browser? That is fixed here.** See Fixes below.

Settings gets a search box, cable modem monitoring covers Comcast Business gateways, and an alert now takes you to the moment it fired instead of dropping you wherever you happened to be looking. See the [v2.7.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0) for what's new in v2.7.0+.

## Settings

- **Search box** - Settings is 25 cards across eight tabs, and finding the one you want has meant knowing which tab it lives on. Type what you are after and it takes you straight there, switching tabs and highlighting the card the same way an in-app link does.
- **It answers questions, not just names** - "change password", "kiosk", "how do I allow my Apple TV on the main network" all land somewhere sensible, because the index carries the words people actually type rather than the words printed on the cards.
- **Main-site settings are reachable from anywhere** - searching for Sign-In or Audit Log from a managed site finds them, labeled with the site they live on, and picking one switches you over and lands on the card in a single step.
- **_Coming Soon_** - the same search across the entire app, not just Settings.

## Monitoring

- **Each tab remembers the time window you left it on** - working at 7d meant resetting from 24h on every single visit. The preset is now remembered per site and per tab, in that browser. A window you arrived at from a link or a custom range is not remembered, since both are pinned to a moment that has quietly aged by the time you come back.

### SFP Stats and ONT Stats

- **PON error and bandwidth charts** - HEC corrected, BWmap, and BWmap corrected were being collected all along with nowhere to appear, along with the host link mode. On a link whose OLT profile has FEC turned off, BIP was the only series that could move, so an ONT taking real errors looked quiet.
- **A signal gauge on the Fiber ONT Stats card** - a gradient bar beside optical receive power on the Dashboard card. Receive power is a band with a fault at either end rather than a number that only climbs, so this one lights the stretch your reading sits in instead of filling from the bottom like the cable modem's.
- **To keep getting BIP error notifications**, drop the **ONT: BIP Error Spike** rule's minimum severity to Info.

### Cable Modem Stats

- **Comcast Business gateways are supported** - the CGA4332COM and its siblings run Comcast's own web interface rather than the Technicolor firmware their hardware suggests, and they keep their DOCSIS tables somewhere residential firmware does not. Network Optimizer now finds the right page on its own instead of leaving you to work out the path, and reads the channel tables in either of the two layouts Comcast ships.
- **The modem's model shows on the Dashboard card** - taken from the poll rather than from what you typed, so it names whatever actually answered.
- **A signal gauge on the Dashboard card** - a gradient bar beside the SNR reading, so you can see how much margin you have without knowing the healthy range by heart. SNR only climbs, so the bar fills as it improves.

### Device Stats

- **UXG-Lite temperature no longer reads 48000 C** - it reports its thermal sensor in thousandths of a degree where other gateways report degrees, and nothing was reading the difference. History recorded at the wrong scale displays correctly too, so the chart is right going backwards as well as forwards. (#1158, thanks @UnbelievablyNoah for the report)

### Multi-WAN Monitoring

- **Probe source knows when a policy route is already steering an agent** - it reads the route rather than assuming, so an agent the gateway is steering is shown as steered instead of warned about. Where a warning is still warranted it now says what it costs you: the probes get recorded against this WAN either way, which is the part that bites.
- **A steered agent still collects SNMP when it is the site's collector** - on a site where every agent sits behind its own WAN, the collector is necessarily a steered agent, and the rule standing steered agents down meant that site got no SNMP at all.

### Upstream Path Discovery

- **Verizon connections get curated upstream endpoints** - Verizon Business (AS701) and Verizon Wireless (AS6167 and AS22394), keyed to eight Verizon speedtest points of presence, for the case where nothing in your first mile answers ICMP and discovery has nothing to aim at. All eight were verified reachable before being added.

## WAN Speed Test

- **Pick which WAN an agent-run test measures** - on a site with more than one agent the test went to whichever agent had connected most recently, which on a mixed site could be the agent on your gateway. That one carries no speed test binary by design, so a site with a perfectly good speed test agent got told the binary was missing. You now choose the WAN, and the field works exactly like the one on Latency Targets.
- **A WAN you cannot honestly measure is not offered** - if a test from that agent would leave by a different WAN than the one named, it refuses and says why rather than filing the number under the wrong WAN. An agent that is merely offline keeps its WAN listed, since it will be back.

## Alerts & Schedule

- **Alerts open on the moment they fired** - an SFP, ONT, cable modem, cellular, or Starlink alert used to link to its tab with no window at all, so following it dropped you wherever that tab was last left. Older alerts already in your history were repaired too, as far back as the 90 days of data behind them.
- **Device offline, recovered, and restarted alerts have a View button** - those three carried no link at all, so there was nothing to follow from the alert or from its notification. Alerts already in your history get one built for them.
- **A speed test alert opens the result it is about** - it now turns to the page holding that result, expands it, and highlights the row, instead of leaving you to find it in the history yourself. A WAN speed alert also carries the WAN it is about, which on a multi-WAN site it did not, so following one opened whichever WAN the page was last left on.
- **Internet service alerts open the Internet chart** - they were linking to **Custom**, the chart for targets you added yourself. A custom target left on **Default path** now opens showing every WAN, rather than whichever one the filter was last left on, and existing alerts are repaired the same way.
- **The History source filter lists every source** - it offered seven of the fourteen in use, so ONT, SFP, cable modem, and rollout alerts, among others, could not be filtered for at all.

## Performance Tweaks

- **[UniFi OS 5.1.31 is supported](https://github.com/Ozark-Connect/unifi-perf-tweaks/blob/main/docs/compat-5.1.31.md)** - the compatibility notes cover what was verified on it.

## Multi-Site

- **Running multi-site or multi-WAN agents behind a reverse proxy? Add the tunnel route.** Agents dial home over a long-lived gRPC tunnel that needs a route of its own. On a [NetworkOptimizer-Proxy](https://github.com/Ozark-Connect/NetworkOptimizer-Proxy) install set up before that route shipped, add it in place:

```bash
curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer-Proxy/main/add-agent-tunnel.sh | bash
```

  Running your own proxy instead? The [agent README's Reverse proxy section](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/src/NetworkOptimizer.Agent/README.md#reverse-proxy) has what to route where, and the read timeout to raise: most proxies default it low enough to sever a perfectly healthy tunnel on a timer.

- **The Sites table lays out better on a phone** - each site takes two lines with its buttons on their own row, rather than three action buttons squeezing the name and site ID to share one.

## Fixes

- **Enabling multi-site could make the app unreachable** - on a native install, Windows, macOS, and Linux alike, turning multi-site on sent every browser request redirecting to the agent tunnel's port, which speaks gRPC rather than serving the web UI. Docker installs were never affected, nor were single-site installs, which do not bind the tunnel at all. Reverse-proxied installs were hit too unless `TRUSTED_PROXIES` was set.

## Coming back to stable

If you were running the `:preview` Docker tag during the v2.7.0 preview line, it only ever points at preview builds. Pulling images on that tag gets you the next future preview, not v2.7.1. Changing back to the stable channel is explained below:

- **Docker**: retag your images to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```
- **Windows**: install the v2.7.1 MSI over the top
- **macOS**: `git checkout main && ./scripts/install-macos-native.sh`

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && docker compose pull && docker compose up -d && docker image prune -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.7.0-preview8

This is the eighth preview of v2.7.0. Start with the [v2.7.0-preview7 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0-preview7) and go back from there for more detail.

ISP Health congestion detection got significantly more accurate this round: brief bufferbloat under your own load is correctly suppressed from the ISP's score, and outage scoping no longer drifts between time ranges.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Monitoring

### ISP Health

- **Brief bufferbloat under load no longer scores as ISP congestion** - a download that saturates the line for a few minutes adds a uniform latency floor to every monitored path, but the bucket-padded event window diluted it into a per-hop Confirmed event that penalized the ISP. ISP Health now recognizes the uniform floor as your own access link under load and suppresses it from scoring (Loaded Latency, not Congestion).

- **Loaded loss and latency recommendations account for how SQM rates compare to measured throughput** - when Adaptive SQM nominal rates are already close to what the line delivers, the advice says so rather than telling you to keep lowering them.

- **LAN/Gateway outages classify consistently across all time ranges** - a brief outage where the gateway went dark could read as a whole-WAN outage or total loss on the 30-day view while the 7-day view correctly showed LAN/Gateway. Now consistent regardless of the window.

## Firmware Rollout

- **Backup notice in the wizard** - an info notice explains that a Console backup will be attempted before the rollout starts, and that UniFi Network and UniFi OS take their own before applying each update. Dismissible per user.

- **History table scrolls to the report** when you click Report.

- **Autopilot Save and Turn off Autopilot** buttons moved to the right-hand side.

- **Outcome chips** in the history table: Partial (yellow) and Failed (red).

## Fixes

- **Proxmox agent install command** no longer shows literal `\n` instead of line breaks.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the
newest preview, never stable. Coming back is a change you make, not one that happens to you - and if
you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
  ```
- **Windows**: install the v2.7.0 MSI over the top
- **macOS**: `git checkout main && ./scripts/install-macos-native.sh`

## 2.7.0-preview7

This is the seventh preview of v2.7.0. Start with the [v2.7.0-preview6 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0-preview6) and go back from there for more detail.

This one is about the rollout executor getting honest about what it knows, and a shared firmware catalog that makes EA ungating your problem to solve rather than Ubiquiti's.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Firmware Rollout

- **Shared firmware catalog** - Ubiquiti progressively ungates EA and RC firmware: one console might see a build days before another on the same channel. The planner now pools every build it sees across your install and offers it to any site whose console hasn't noticed it yet, gated on model and channel. If you opted into EA, you get EA - without waiting for Ubiquiti's per-console rollout. Seeded from your existing rollout history on first startup, then maintained from every catalog refresh going forward.

- **Drift detection and Deploy Now** - if new firmware lands after a rollout is scheduled, the page tells you what changed and offers Re-plan, which jumps straight to the preview with fresh data. Deploy Now kicks off a scheduled rollout immediately with a two-click confirmation.

- **Alert suppression** - device offline/recovered and Console connection alerts stay quiet during the rollout: per-device while it upgrades, site-wide while the Network application or UniFi OS is updating, and for five minutes after so everything can reconnect. A rollout where nothing upgraded skips the soak entirely.

- **Network application update detection overhauled** - the orchestrator now waits for the application to actually go down, then verifies the installed version matches the target before proceeding. Previously it settled "updated" the moment the console answered, even if the application was still downloading. The SSH fallback uses the correct command per device type (`ubnt-systool fwupdate` for gateways, `upgrade` for APs and switches) and no longer attempts console-level installs on standalone gateway sites where the gateway isn't the console. Cellular modems use the console-cached upgrade path (the modem pulls from the console over LAN rather than downloading directly from the CDN, which its management interface may not be able to reach).

- **Scope counts and reports** - the wizard, history table, and rollout report now include console-level updates in their device and wave totals, and the report table carries a row for the Network application update. The console is one device regardless of how many surfaces update on it. Cellular modems have their own timing class with estimates based on measured upgrade cycles.

## Adaptive SQM

- **IFB device check is more resilient** - some gateways return a non-zero exit status from `ip link show` even when the device is present. The check now falls back to output matching.

## Cable Modem Stats

- **Technicolor CGA4233VOO** firmware variant support (#1152).

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the
newest preview, never stable. Coming back is a change you make, not one that happens to you - and if
you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
  ```
- **Windows**: install the v2.7.0 MSI over the top
- **macOS**: `git checkout main && ./scripts/install-macos-native.sh`

## 2.7.0-preview6

This is the sixth preview of v2.7.0. Start with the [v2.7.0-preview5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0-preview5) and go back from there for more detail.

This one is about channel recommendations: how much Network Optimizer trusts what it measured on each channel, and what your clients got while they were on it.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Wi-Fi Optimizer - Channel Recommendation

- **Channel changes now consider how your clients were actually doing** - the optimizer judged a channel by what the radio saw of it: airtime, interference and retries. Where you have monitoring history it now also weighs the link rates your clients were negotiating there, which fold in signal, noise and interference at once. A channel that measured clean but ran your clients slower will not be recommended.

- **What the optimizer learned on a wide channel is no longer split up** - on 5 and 6 GHz a bonded channel covers the same spectrum whichever number it goes by, but time on 149 and time on 157 were remembered separately, and each half alone was often too thin to use. They count together now, so wide channels get recommended on everything actually measured there.

- **Old measurements are trusted according to how much has probably changed since** - on a band crowded with neighbors things move fast, so last month's reading counts for less than the same reading on a quiet band. A fading memory of a bad channel also beats no memory at all: an AP could previously be moved onto its worst channel because the evidence against it had simply expired.

- **The channel analysis is quicker to open** - the plan is worked out once and kept for an hour rather than recalculated on every visit. The card tells you which view you are looking at and when the plan was computed, and Recompute rebuilds it whenever you want.

## Fixes

- **Coming back to the app no longer refreshes the page out from under you** - mostly on mobile with Network Optimizer installed to your home screen: it would open, work for a couple of seconds, then reload and throw away where you were.

- **Your logs are much quieter** - a lot of routine polling chatter was being written at Info level, which is what installs run at by default.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the newest preview, never stable. Coming back is a change you make, not one that happens to you - and if you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
  ```
- **Windows**: install the v2.7.0 MSI over the top
- **macOS**: `git checkout main && ./scripts/install-macos-native.sh`

## 2.7.0-preview5

This is the fifth preview of v2.7.0. Start with the [v2.7.0-preview4 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0-preview4) and go back from there for more detail.

This build is mostly about firmware rollout speed. A device cooling down after its upgrade used to hold up the entire rollout, and AP waves were capped at a handful no matter how big the site was.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Firmware Rollout

- **Unrelated devices no longer wait on each other** - a wave can start while an earlier one is still cooling down, unless something links them: the same model, APs covering the same space, one device above the other in the uplink path, or a pending channel switch.

- **AP waves are sized by coverage** - where the site has AP placements, the rollout upgrades as many APs at once as coverage allows instead of capping at a handful. Big sites get the share whether or not they are placed, since placement is optional and a 200-AP site cannot roll three at a time.

- **A device is no longer failed for an outage it didn't cause** - the post-upgrade check treats silence as failure, but telemetry stops for plenty of reasons that have nothing to do with the device. It now waits for the site to come back before judging.

- **Console-only rollouts read as rollouts** - one covering just the console announced "0 devices across 0 waves", and its report row named a generic Cloud Gateway rather than your gateway.

- **Better gateway time estimates** - the Cloud Gateway seed was 18 minutes and had never actually been measured. Five real upgrades since came in under 5 minutes.

## Monitoring - Live View

- **Devices you place stay where you put them** - a placed device drifted back to the layout's guess when it roamed to another AP, when it came back after being offline, or anywhere in playback.

- **Playback shows the clients that were actually connected** - scrubbing back drew every client connected right now at every past instant, at whatever rate it was last running. A client that was offline now comes back with its traffic rather than a dead line.

- **Each WAN's globe shows its own latency** - during playback both globes on a multi-WAN site read whichever measurement sat nearest that instant, so the RTT could land on the wrong WAN. Live was always right.

- **Clients sit in the room their AP is in** - they were spread on a ring around the AP, and scattered wider still on big rooms. They now fill the room they belong to, staggered by height, with the overflow stepping outside when it runs out of space.

- **Wi-Fi link speeds play back** - a client's signal and band moved with the timeline but its link speed showed today's rate at every instant.

- **Bridges show their throughput in playback** - a UniFi Device Bridge had ingress and egress live and nothing while scrubbing.

- **Infrastructure links stay drawn when you filter by name** - filtering for a client was cutting the switch and AP links out with it.

## Fixes

- **Site admins can act on their own site** - placing a device on the map, editing floor plans, writing UPnP notes and adding custom OIDs all demanded install-wide Admin, so a Site Admin or Site Operator got refused on work the screens offered them.

## What we'd like back

How the faster rollouts behaved on real fleets: whether anything went down together that shouldn't have, and how the estimate compared to the clock.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the
newest preview, never stable. Coming back is a change you make, not one that happens to you - and if
you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
  ```

## 2.7.0-preview4

This is the fourth preview of v2.7.0. Start with the [v2.7.0-preview3 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0-preview3) if you haven't read them - everything in that build is in this one, and this note only covers what changed since.

preview3 was about getting rollouts to actually run on real UniFi accounts. This one is about what you see on either side of the run: the settings Autopilot is going to use, and a report that finally accounts for the gateway.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Firmware Rollout

- **Autopilot settings are on the page** - when Autopilot is on and nothing is scheduled, the page shows your channel configuration and exclusions with a Save button. Previously the only way to see them was to walk back through the wizard.

- **Autopilot stops switching itself off** - scheduling a one-off rollout used to turn Autopilot off silently, and that one-off's scope quietly became your standing configuration. There are proper Turn off Autopilot and Re-enable Autopilot controls now, and turning it off keeps your channels and exclusions.

- **The gateway is in the report** - your console was the one device the post-rollout report ignored. It now gets a row with the UniFi OS version it went from and to, its downtime, and its CPU and memory before and after, in the PDF as well.

- **Console updates show versions** - the report said "updated" for the UniFi Network application and UniFi OS. It now says what they went from and to.

- **Your saved Autopilot channel survives the wizard** - opening the wizard reseeded the global channel from the console, so a saved Early Access setting came back as Release Candidate. Canceling now reloads what you have saved rather than leaving unsaved edits on screen.

- **Correct connection type on agent-served sites** - a slow agent tunnel returning an empty response was read as API key auth, so a site reached through a Multi-Site agent could be told it used an API key when it didn't. It now reads the connection's actual authentication method.

- Firmware version links to Ubiquiti's changelog have been removed. They pointed at the wrong place and wanted a sign-in for anything on Early Access.

## Security Audit

- **Firmware download check now covers management networks that can't be isolated** - the preview3 check only fired when the network had UniFi's isolation toggle on, and VLAN 1 cannot have that toggle at all. It now fires on any management network without effective internet access, and names `fw-download.ubnt.com`.

## Fixes

- **LAG ports no longer flagged as misconfigured trunks** - only the LAG's parent port was recognized as an uplink, so the other members fell through every exemption and were flagged for excessive tagged VLANs. Config Optimizer also stops suggesting individual port profiles for LAG members. (#1142, thanks @RichardD012 for the report and the diagnosis)

## What we'd like back

Same as preview3: model timings, console type, anything that stalled, and whether a console update fell back to SSH.

New this build: the gateway's row in the post-rollout report. The downtime and the before/after numbers for the console are measured differently than they are for a switch or an AP, so if yours look wrong, or the row is missing entirely, we want the report. And if you were already running Autopilot before this build, check that its channels and exclusions look right on the page after upgrading.

You can go back to v2.6.4 at any time. This release only adds new tables, so the older build just ignores them.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the
newest preview, never stable. Coming back is a change you make, not one that happens to you - and if
you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
  ```

## 2.7.0-preview3

This is the third preview of v2.7.0. Start with the [v2.7.0-preview2 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0-preview2) if you haven't read them - everything in that build is in this one, and this note only covers what changed since.

This build is about making the rollout work on real-world UniFi accounts, not just the idealized ones. Local admin users (which is most of them now that Ubiquiti removed local Super Admin creation) were getting blocked at every turn: the pre-flight backup, the release channel switch, and console updates all need permissions a local admin doesn't have. Those paths now fall back to SSH when the API won't cooperate, and the backup runs best-effort instead of gating the entire rollout.

The other half is timing: the post-upgrade verification window was 15 minutes per wave, which meant a 3-switch rollout took 45 minutes longer than the actual upgrades. Real boot spikes settle in about 2 minutes, so the window is now 5 minutes for APs and switches (gateways keep 10 minutes since they restart the whole console). The timeline the wizard shows used to not include the cooldown at all. It does now.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Firmware Rollout

- **SSH fallback for console updates** - if the API trigger for a UniFi Network or UniFi OS update is refused or the console can't see the update (because the channel switch needs Super Admin), the rollout falls back to SSH through your configured gateway credentials: `apt-get install` for the Network application, `ubnt-systool fwupdate` for UniFi OS. The download URLs are captured when the plan is built, so autopilot has them too. If SSH also fails, device upgrades go ahead rather than stalling.

- **The pre-flight backup no longer blocks the rollout** - the backup endpoint needs Super Admin, which a local admin account can't hold. It now runs best-effort when the plan includes a console update: if it works, great; if it doesn't, the rollout notes it in the report and moves on. Device-only rollouts skip it entirely.

- **Faster verification, accurate timeline** - the post-upgrade cooldown was 15 minutes per wave; it's now 5 minutes for APs and switches (3 minutes of boot settle, 2 minutes of clean sampling). Gateways keep 10 minutes since they restart the whole console. The timeline in the wizard and the live view now include the cooldown, so the displayed ETA actually matches what happens.

- **Alerts stay quiet during the rollout** - a switch reboot takes everything behind it dark, and a console update takes the whole site dark. Device-offline and monitoring-target alerts are now suppressed site-wide while any device is mid-upgrade, not just for the device being firmware-upgraded. Aborting mid-upgrade keeps suppression open for devices still finishing their cycle.

- **Cooling down shows as Cooling down** - the map was labeling post-upgrade verification as "Upgrading." It gets its own state and color now.

## Security Audit

- **Missing firmware download access on isolated management networks** - the audit already checked for `ui.com` access (cloud management) on isolated management VLANs with internet disabled. It now also checks for `ubnt.com` (firmware downloads). Without it, devices on that VLAN can talk to their console but can't download firmware updates.

## What we'd like back

Same as preview2: model timings, console type, anything that stalled. New this build: if a rollout fell back to SSH for a console update, tell us - we want to know how common the permission gap is and whether the fallback behaved.

You can go back to v2.6.4 at any time. This release only adds new tables, so the older build just ignores them.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the
newest preview, never stable. Coming back is a change you make, not one that happens to you - and if
you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
  ```

## 2.7.0-preview2

This is the second preview of v2.7.0. Start with the [v2.7.0-preview1 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.7.0-preview1) if you haven't read them - everything in that build is in this one, and this note only covers what changed since.

v2.7.0 is shaping up as two things. Firmware Rollout is the headline: it upgrades a whole site's firmware in an order that keeps the network up, at the hour your own traffic says nobody will notice, and it verifies every device actually landed on the version it was told to install. Alongside it, Network Tools becomes where you go when a gateway is misbehaving, with the kernel's own account of what happened and the support bundle Ubiquiti asks for when you file a ticket.

This build delivers the support file preview1 said was coming, adds gateway kernel diagnostics next to it, and fixes a handful of Firmware Rollout issues that only turned up on real sites. If you're already on the preview, it's just a pull.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Network Tools

- **Console Support File** - generate the full UniFi Support File from your console and download it, so opening a ticket with Ubiquiti doesn't mean going and fetching fresh evidence by hand. It's the same bundle the UniFi Console produces under Settings - Control Plane - Console. It defaults to Network and UniFi OS, which keeps the archive manageable on a console running Protect; tick **Include all applications** when you need everything. Needs a username and password connection with the Super Admin role or the Control Plane - Full Admin permission (an API key can't do this, and the card tells you so). Site Admin only. (#1129, thanks @SemoTech for the idea)
- **Gateway Diagnostics** - read the gateway's kernel log and get it back sorted: link and SFP events, resets and their reasons, out-of-memory kills, kernel panics, PCIe and storage errors. High-volume noise is counted rather than listed line by line, and if there's so much of it that your boot events have been pushed out of the ring buffer, it says so. Raw output is a click away. It reads over SSH and changes nothing, so any role can run it, and it needs your gateway SSH credentials set in Settings - Connection.

## Firmware Rollout

- **A device's color variants count as one model** - Ubiquiti ships the same hardware in more than one shell, and a U7-Pro-XG and the black U7-Pro-XG-B arrive as different models even though they take the same firmware. Exclusions, channel pins and canary selection all saw two. The canary is where that cost something: a canary only exists where a model has more than one device, so a site with one of each color got no canary on either, and two identical APs upgraded with nothing gating them. Exclusions and channel pins you've already saved keep working, and now cover the other color. (#1141)
- **Excluding a model in the wizard does what the rollout does** - exclude a U7-Pro-XGS and the black one stayed ticked, still offering Exclude model, while the plan was going to exclude both. The screen and the rollout agree now. (#1144)
- **A model rule outranks the individual ticks it covers** - tick two devices, then exclude their model, and both checkboxes stayed live. Unticking them did nothing. Those rows are disabled with the reason now, like any other exclusion the plan derives.
- **The UniFi OS checkbox stays hidden on API key connections** - it was offering an update it had no way to carry out. The UniFi Network application checkbox was already gated that way.
- **The wizard tells you when console upgrades need more permission** - updating the UniFi Network application or UniFi OS needs the console user to hold Super Admin, or Control Plane - Full Admin. Tick either box and it says so, rather than letting you find out when the step fails.

## Proxmox

- **New containers get a 20 GB disk** - Docker never reclaims the image an upgrade replaces, so every update leaves a full copy behind (~650 MB) for the life of the container. On the old 10 GB default that eventually fills the disk, and a full disk reaches the app as a SQLite "disk I/O error" at startup, which points you at the database rather than the disk. The documented upgrade commands now clean up what they replace.
- **An existing Proxmox container keeps the disk it was built with.** Run `docker image prune -a -f` in it once to reclaim whatever has already stacked up; it touches no data. The preview upgrade command below already does this for you.

## Fixes

- **A tooltip no longer outlives what it described** - clear a model exclusion and the "excluded by the rule" tooltip kept hovering over a checkbox that wasn't excluded any more. Fixed for every tooltip in the app that comes and goes with what's on screen, not just that one.

Also dropped a commented-out InfluxDB block from the Docker compose file that never configured anything: InfluxDB is set up in Settings - Monitoring, through the UI.

## What we'd like back

If you run a rollout, tell us what your gear did - starting with how long each model took to go down and come back, because that's data we can't get from hardware we don't own. Also useful: which console you're on (Cloud Gateway or self-hosted Server), anything that stalled and whether the alerts fired around it, and whether the proposed quiet window matched your own sense of when your site is idle.

New this build: if you generate a Support File, tell us your console model and roughly how long it took. And if Gateway Diagnostics turns up something you recognize on your gateway (or misses something it should have caught), that's worth a line.

You can go back to v2.6.4 at any time. This release only adds new tables, so the older build just ignores them.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker** (assuming you've installed already through the normal procedures listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox** (assuming you've already installed via the LXC script listed in [v2.6.4 or other releases](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.4)):
```bash
pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:latest#network-optimizer:preview#" -e "s#speedtest:latest#speedtest:preview#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the
newest preview, never stable. Coming back is a change you make, not one that happens to you - and if
you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c 'cd /opt/network-optimizer && sed -i -e "s#network-optimizer:preview#network-optimizer:latest#" -e "s#speedtest:preview#speedtest:latest#" docker-compose.yml && docker compose pull && docker compose up -d && docker image prune -a -f'
  ```
- **Windows**: install the v2.7.0 MSI over the top
- **macOS**: `git checkout main && ./scripts/install-macos-native.sh`

## 2.7.0-preview1

Preview release, not a normal one. This isn't a permanent channel - it's a one-off for a feature
worth putting miles on before it ships to everyone. Firmware Rollout upgrades a whole site's firmware
in an order that keeps the network up, at the hour your own traffic says nobody will notice, and
verifies every device actually landed on the version it was told to install. It works. We want it
running on more hardware than we own before it goes GA.

Everything else in here is finished work that would have shipped in a normal release.

**Nothing moves you back to stable on its own. Read "Coming back to stable" before you install.**

## Firmware Rollout

New under Config Optimizer: plan a rollout for the whole site, watch it run on the topology map, and
get a report at the end.

If you run a couple hundred devices you already know better than to hand UniFi Network the whole
site at once and hope. So firmware waits - sometimes for months - on exactly the networks where
staying current matters most. A home lab has smaller stakes, but a mid-day outage is still a mid-day
outage. Firmware Rollout gives you one click's worth of effort with the ordering, timing, and
verification a careful operator would do by hand (minus the evening babysitting it).

The way most people will end up running this is Autopilot: turn it on once and staying current stops
being a task. When updates are waiting, a rollout gets planned and booked into the quietest window at
least your configured notice ahead, announced before it starts with a link to postpone or stop it.
It can also hold new firmware back until it's aged a while. Off by default, and everything below
works just as well as a one-off you drive yourself.

- **Plan a Rollout** - three steps with working defaults, so Next is always one click. Pick a
  release channel, pick a schedule, review the plan before anything happens.
- **The quiet window comes from your site** - four weeks of your LAN and WAN activity in your
  timezone, proposed as a start window you can move with a slider.
- **The order keeps the network up** - leaves first, gateway last, mesh children before parents, and
  APs paired by coverage so clients always have somewhere to roam.
- **One device per model goes first, alone** - the rest of that model wait on its verdict. It passes
  if it kept reporting health, CPU and memory didn't come back heavier than the hour before the
  upgrade, and (where the device is a monitored latency target) it isn't losing more probes than it
  was. Thresholds are relative moves with absolute floors, so a device that settles slightly higher
  or a target that was already flaky can't abort its whole model for standing still. A canary that
  fails stops its own model and nothing else.
- **Upgraded means verified, not commanded** - UniFi Network reports an upgrade as accepted long
  before anything has flashed, and sometimes when nothing will. A device only counts as upgraded when
  it comes back on the version it was sent. A down-and-up that returns on the old version is a
  failure; a command that produces no visible transition escalates to SSH. The first five minutes
  after a boot get discarded as reboot noise, then the same health comparison runs across an
  hour-long soak where a regression notifies you instead of stopping the rollout.
- **Watch it happen** - the plan plays back on the 2D topology map before you commit, and runs live
  during the rollout with Pause, Approve Next Wave, Postpone, Abort, and per-device rollback.
- **Console updates are part of it** - UniFi Network application first, UniFi OS last, each only
  when an update is actually waiting. UniFi OS on a self-hosted Server is deliberately left alone;
  the Network application and your devices are still covered.
- **No downgrades** - switching to a less aggressive channel makes UniFi offer an older build as an
  available update. A device only upgrades when the build is genuinely newer than what it runs,
  checked again right before install.

## Monitoring - ISP Health

- **One line per incident in Path & Congestion Events** - a bottleneck shows on every hop behind it,
  so one incident used to arrive as several rows covering the same hours. Overlapping events with the
  same disposition now collapse to one line, named after the hop where the bottleneck actually sits,
  with per-hop readings a click away. Confirmed incidents also absorb overlapping events that
  couldn't be verified on their own.
- **Congestion lines show what the line was carrying** - median WAN utilization across the event
  window, once it hits 10% of your plan speed.
- **Path shifts keep every path they were seen on** - each path carries its own before and after now,
  folded under Show N paths, instead of one path's reading and a count of the rest.
- **Events follow the chart's filter** - isolating a line with the filter chips narrows the event
  list and chart annotations to match.
- **Export PDF carries the transit weights** - a 25%-weighted 40 no longer reads as a 40 the average
  somehow ignored. The printed report also gains hop addresses, an off-path marker, and the limiting
  factor for each network.

## UniFi Console Connection

- **Pages draw immediately** - a page used to be held back by its slowest call. A console waiting
  out a timeout, an SSH probe, an SNMP poll, a large history query... any one of them stalled
  everything, and that's where most of the app's unexplained lag was coming from. Pages now appear
  right away and each card fills in behind its own spinner; a slow dependency only delays its own
  card.
- **Consoles that stop answering fail fast** - a console that's paused, restarting, or upgrading
  completes the connection and then never replies, which used to cost the full timeout on every call.
  Those now fail fast and retry on a cooldown. A console reached through an agent recovers on its own
  after a brief outage instead of needing something to un-stick it.
- **Live View stays on the page when the console is down**, says so, and points at the Monitoring tab
  whose timeline still plays back.
- **Coming soon** - generate a full UniFi OS support file for a site and download it without leaving
  Network Optimizer, so opening a ticket with Ubiquiti doesn't mean going and fetching fresh evidence
  by hand. Landing in the next preview build (#1129, thanks @SemoTech for the idea).

## Performance Tweaks

- **UniFi OS 5.1.30 supported** - security and maintenance patch over 5.1.29, verified against the
  performance tweaks and the SGMII+ module.

## Fixes

- **Monitoring charts no longer leave hover dots behind** when you leave a chart by the axis or
  legend, or dismiss a synced sibling.
- **SSH.NET updated for GHSA-q939-rpr3-3284** - the advisory covers recursive SCP downloads, which
  this app has never done, so there was no exposure. Updated so the build is clean of it regardless.

## What we'd like back

If you run a rollout, tell us what your gear did - starting with how long each model took to go down
and come back, because that's data we can't get from hardware we don't own. Also useful: which
console you're on (Cloud Gateway or self-hosted Server), anything that stalled and whether the alerts
fired around it, and whether the proposed quiet window matched your own sense of when your site is
idle.

You can go back to v2.6.4 at any time. This release only adds new tables, so the older build just
ignores them.

## Installation

Preview builds use a rolling `:preview` tag. Set it once and future preview builds are just a pull.

**Docker**:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:preview
image: ghcr.io/ozark-connect/speedtest:preview
```
```bash
docker compose pull && docker compose up -d
```

**Windows**: download the MSI installer below

**macOS** (native, recommended for accurate speed tests vs Docker Desktop). Same command for every preview build - after the first time, `git pull && ./scripts/install-macos-native.sh` is enough:
```bash
cd NetworkOptimizer && git fetch && git checkout release/2.7 && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && sed -i -E 's#(network-optimizer|speedtest):(latest|preview)#\1:preview#' docker-compose.yml && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

### Coming back to stable

The `:preview` tag only ever points at preview builds, so pulling it after v2.7.0 ships gets you the
newest preview, never stable. Coming back is a change you make, not one that happens to you - and if
you haven't turned on pre-release update notifications, nothing will tell you v2.7.0 is out either.

When v2.7.0 releases, switch back to stable:

- **Docker**: retag to `:latest`, then `docker compose pull && docker compose up -d`
- **Proxmox**:
  ```bash
  pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && sed -i -E 's#(network-optimizer|speedtest):preview#\1:latest#' docker-compose.yml && docker compose pull && docker compose up -d"
  ```
- **Windows**: install the v2.7.0 MSI over the top
- **macOS**: `git checkout main && ./scripts/install-macos-native.sh`

## 2.6.4

More useful failures, and monitoring targets that survive the device moving.

See the [v2.6.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.0) for what's new in v2.6.0+, plus [v2.6.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.1), [v2.6.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.2) and [v2.6.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.3).

## Monitoring

- **Failed polls say what went wrong** - The **Cable Modem Stats**, **ONT Stats**, **Cellular Stats** and **Starlink Stats** cards now say whether the device never answered, refused the saved sign-in, or answered with something unreadable. Same on the **Test** button in Settings, which used to print raw framework text at you.

### Network Performance

- **Latency Targets survive a device moving or leaving** - A device that changes management IP or drops off the console no longer has its target rewritten or left stranded. The old target is retired with its measurements intact, and a replacement carries over the cadence and whether you had it paused. **Remove** now takes a target off the list instead of destroying what it recorded.
- **Inactive series on the Latency and Packet Loss charts** - A toggle brings back retired, removed and paused targets, drawn faded. A device that moved keeps its earlier stretch by default, so a long history draws as one line handing over at the move.

### Cable Modem Stats

- **Vodafone Station (ARRIS TG3442DE)** - Vodafone's German cable gateway, selectable under **Provider**. Reports channels like any other modem. (#1087, thanks @njoerd114 for the reference implementation and firmware detail)
- **Technicolor CGA Series** - Technicolor CGA gateways, as shipped by VOO and Vodafone among others. Not yet confirmed against a physical unit, so treat it as new support to try and tell us how it goes. (#1124, thanks @srialmaster for the interface capture)

## Fixes

- **Upstream Path Discovery review banner opens the right WAN** - On multi-WAN sites it could open a different WAN's trace than the banner named. Single-WAN sites were never affected.
- Also fixed: button alignment and mobile spacing in **Latency Targets**, spacing on the **Starlink Stats** action row, and the "Set up a monitoring interface" hint, which stopped appearing on the failures it is meant for.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.6.3

> **Agent update: optional this release.** The new DNS Lookup tool can run from an on-site agent's vantage, and that needs the updated agent binary. An older agent tells you so rather than answering wrongly. Everything else here works with an agent of any version, so update only if you want lookups from an agent. One time, for this release.

Cellular monitoring gets its tower distance back and a way to recover a modem stuck on LTE, Network Tools gets a DNS lookup, and several recommendations that were firing when they shouldn't have been now stay quiet. See the [v2.6.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.0) for what's new in v2.6.0+. See patch notes [v2.6.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.1) and [v2.6.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.2) for other fixes and enhancements.

## Monitoring

- **Hover one chart, read the same instant on all of them** - point at any chart on a tab and the rest follow, crosshair and tooltip together, across Live View, Device Stats, SFP Stats, CM Stats, ONT Stats, Cellular Stats and Starlink Stats. Reading a spike against what the link was carrying no longer means lining two charts up by eye. Tooltips on the charts you are not pointing at stay short, so a tab with many series is still readable.
- **The day is named under the axis** - the tick labels are times, so a window that crossed no midnight never said which day it was showing.
- **Charts sit closer together, and jumping keeps your place** - less scrolling per tab, and a jumping to/from Live View/Dashboard and Network Performance is now consistent and correct for single-WAN sites.

### Cellular Stats

- **Reset Radio** - a 5G modem can settle on a tower that offers only LTE and stay there for days, where the only fix was rebooting it. Reset Radio cycles the radio for about seven seconds to make it pick again. It only lights up when your network permits 5G and the tower is the thing withholding it; otherwise it sits disabled and tells you why, so it will not tempt you into a pointless reset when 5G simply is not available where you are.
- **Tower distance, site and sector** - the estimated distance to your serving tower is back, alongside the tower's site and sector identifiers. Neighboring cells that belong to the same physical tower now read as such, and signal, tower identity and 5G availability are recorded, so a modem drifting off a 5G-capable tower is something you can see the date of rather than notice weeks later.
- **5G that is not connected explains itself** - a 5G modem sitting on LTE says why in place of the empty 5G panel, and points at Reset Radio when that is what would help.

### ISP Health

- **5G connections are no longer reported as dropping to LTE** - a 5G NSA connection reports on both its 5G and its LTE leg, and the score was reading the LTE leg as the whole story. A connection that never left 5G was marked as downgraded, losing points and labeling its Physical Link factor LTE. A real drop is still caught.
- **Analyze the window Per-Network RTT is showing** - the card takes the same magnifier as the Live surfaces, opening Latency & Packet Loss on the same WAN and the same window.

### Network Performance

- **Rename a target in place** - the Latency Targets name takes an inline edit, so fixing a name no longer means deleting the target and adding it back.
- **WAN Throughput draws every WAN you are comparing** - comparing two WANs was answered with one WAN's throughput. Each selected WAN now has its own download and upload.
- **Upstream Path Discovery no longer names a regional carrier as your ISP's upstream** when your ISP is one of the large national carriers, which do not buy transit from regional ones. Discovery is otherwise unchanged, and if your ISP genuinely does buy from that carrier it is still found.

### Device Stats

- **UPS-2U-Pro is recognized, and UniFi power appliances are named consistently** - UniFi reports them inconsistently, with some UPS, PDU and RPS models arriving as switches and the plug and strip arriving as access points. They now all read as Smart Power wherever devices are listed. (#1112, thanks @jimstrang)

### Network Tools

- **DNS Lookup** - resolve a name, or an address in reverse, from any vantage you can probe from. Useful for telling a DNS problem apart from a routing one, that DNS namespaces are properly segregated, and for checking a device is getting its answers from where you expect. Where the device reports which server answered, you get that too.
- **Ping shows what a hostname resolved to**, which traceroute already did for every hop.
- **Verify and Run Probe land on the right vantage** - they open Network Tools on the specific WAN vantage they belong to, and the picker reliably shows it however you arrived at the page.

## Wi-Fi Optimizer

- **Significant Load Imbalance stops firing on client counts too small to mean anything** - the check read the spread between APs as a ratio, so three clients against one counted the same as thirty against ten. A two-AP home with four clients between them was being told an AP was overloaded and to turn its power down. It now expects the busiest AP to be carrying a real load and to be meaningfully ahead of the quietest before it says anything, and the percentage it reports comes from your APs' own client counts, where before every client on the site, wired included, inflated it.

## Performance Tweaks

- **UniFi OS 5.1.29 is supported.**

## Fixes

- **One unreachable device could take a site's Console connection down (Multi-Site Agent)** - a monitored device on an address that answers nothing, a typo'd IP or a device that had gone away, was enough to make a site with an on-site agent report its Console as disconnected temporarily. The agent was fine throughout and continued collecting and pushing data to the server.
- **Provider Settings links are now restricted to site admins** - instead of showing the Settings links which result in an access denied error to Operators and Viewers, they're now hidden.
- **Also fixed:** **Network Tools** shows device types by name in the vantage selector instead of raw enum members, **Latency Targets** filtering now works properly and intuitively, and AS14593 reads as SpaceX instead of "Space Exploration" wherever it appears in ISP Health and Upstream Discovery.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.6.2

> **On-site agents: v2.6.x needs the v2.6.0 agent.** Nothing here changes the agent, but multi-WAN monitoring needs the WAN binding it gained then. Older agents show an **Update agent** prompt; optional on a single-WAN site.

Guidance fixes for monitoring a second WAN, Monitoring cards on a phone, and a current nginx under the speed test. See the [v2.6.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.1) and [v2.6.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.0) release notes for what came before.

## Multi-WAN Monitoring - Vantages

- **Clearer guidance toward the right agent for your deployment** - the card now points at an agent on your UniFi gateway as the simplest way to monitor a second WAN, and the Help box gives advice that matches the prober you actually have instead of opening on the hardest path.
- **If you set up a vantage with a LAN agent before this release, check it has a policy-based route** - that advice was previously hidden from that setup.

## Monitoring

- **Upstream Path Discovery no longer merges a discovered host into a hand-added target probed a different way** - an HTTPS check could be taken over by a discovered ICMP target and renamed. **If one of yours changed its name or probe type on its own, set it back by hand.**
- **Investigate** - Loaded Loss Events works with the chart scoped to LAN, and a first search that finds nothing no longer reports "No older events".
- Card headers, the SNMP device row caret and the Investigate buttons now fit a phone screen.

## Speed Test

- **Bundled nginx moved to 1.30** - picks up the current CVE fixes, and leaves a legacy 1.26 branch that had stopped getting rebuilds, which had frozen the whole container base image along with it. Docker and Windows pick this up on upgrade.
- **External WAN speed test servers update separately** - they are built from the same image and are the ones on a public address:
  ```bash
  cd /opt/netopt-speed-test && curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/deploy-external-speedtest.sh | bash -s -- --update
  ```

## macOS Installer

- **Homebrew's nginx is left alone unless you pass `--upgrade-nginx`** - it may be fronting other sites on that Mac. An available update is reported at the end of the run instead.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.6.1

Accuracy fixes for ISP Health scoring and per-WAN monitoring, plus a fix for first-time Adaptive SQM deploys. See the [v2.6.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.6.0) for what's new in v2.6.0.

## Monitoring

### ISP Health

- **Loaded Loss was blaming the wrong direction** - During a scheduled WAN speed test, packet loss measured while the line was saturated downloading was counted as upload loss, on every test. Loss and latency under load now go to the phase of the test that was actually running, and a measurement genuinely spanning the switch from download to upload counts toward both.

- **One dropped ping no longer sets the whole figure** - A probe that loses one of its five pings reports 20% loss. On a quiet line whose only load that day was two scheduled speed tests, that single probe was the entire number - a real case read 2.1%. A direction now needs a second probe that saw loss, or a second period of load, before it reports a rate, and says so on the card when it is holding back. A line with no loss under load still reports 0%.

- **A direction with no measurement no longer pulls the score with it** - When only one direction had data the other read "n/a", while the factor still counted in full toward Access Layer and took the surviving direction's value as its own. It now counts for half.

- **Loaded Loss quotes the range it actually used** - The card showed the downstream range even when it had only graded upstream.

### Network Performance

- **A metered WAN was slowing every other WAN's targets** - Marking a WAN metered drops its own targets to a slower probe rate so it does not burn through the data plan. On a multi-WAN site it was also slowing targets belonging to other WANs, and LAN targets whose traffic never touches that plan. Upgrading repairs the affected targets automatically. **One case cannot be repaired:** a target you set to 30 or 60 seconds by hand and never assigned to a WAN is indistinguishable from one slowed by mistake, and will be returned to the faster rate.

- **Targets not tied to a WAN now say so** - A target probed over whatever route the box takes reads **Not pinned to a WAN** instead of carrying the primary WAN's name. On a site that load balances, that probe measures no single WAN, and the old label promised something we cannot stand behind.

- **A new vantage on your primary WAN picks up the targets it measures** - They were sitting in a bucket that vantage's own report could not see. Deleting the vantage puts them back.

- **Zooming a chart no longer cancels an investigation** - Selecting a time range while investigating **Packet Loss Events** or **Loaded Loss Events** discarded the range and jumped back to the event.

## Multi-Site

- **A Monitoring Agent on your UniFi gateway gets the right update command** - Gateway-hosted agents on the main site were shown the bare metal, Docker and Proxmox instructions, none of which apply to them. The right command now appears even when the UniFi Console is unreachable, which is often the situation for the agent you are trying to update.

## Adaptive SQM

- **A first deploy no longer times out while installing** - The first deploy installs its dependencies before it can do anything else, and on a cold package cache or a slow connection that ran past the time limit. The deploy was torn down and reported as a failed boot script while it was in fact still working. Later deploys were never affected.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.6.0

> **On-site agents: update required for multi-WAN monitoring.** The agent gained the ability to bind its probes to a specific WAN, which is what lets it serve as that WAN's vantage. Enrolled agents will show an **Update agent** prompt. If you run a single-WAN site, or monitor every WAN from the server, the update is optional.

Multi-WAN monitoring. **Every WAN at a site now gets its own vantage, its own targets, and its own ISP Health grade.** UniFi Network tells you a second WAN is up; this tells you what it is actually delivering, whether or not you are currently routing out of it.

Starlink dishes raise their own alerts, a WAN going down pages once instead of once per target, Device Stats charts mark restarts and alerts on the timeline, and Config Optimizer catches the Smart Queues toggle that UniFi Network accepts without provisioning the shaper.

## What you missed on v2.5.x

- **Identity, SSO and RBAC** - accounts with roles, per-site access, MFA and passkeys, OpenID Connect and SAML single sign-on, and an audit log. None of it required to keep running the way you do today.
- **On-Site Agent self-healing** - an agent could go silent for hours while its process stayed alive, from a wedged kernel event loop on the gateway. It now detects that, spools its backlog to disk and restarts, and that spool carries the backlog across deliberate restarts and updates too.
- **ISP Health gained Uptime**, scores outages and congestion against the window you are looking at rather than absolute counts, subtracts packet loss happening inside your own network, and got roughly twice as fast on 30 day windows.
- **A site whose UniFi Console is down is still readable** - stored history keeps playing back instead of the page being replaced by a banner, and ISP Health grades against the last known plan speeds.
- **PPPoE connections are scored for what they actually cost**, detected from the gateway, on top of your access medium's own expectations.
- **A main site can hand its collection to its on-site agent**, for installs where the server is not on the network it monitors.
- **Adaptive SQM larger download burst** - raises the download burst so senders arriving in clumps are not clipped by the shaper (#1009, thanks @Optic00).

See the [v2.5.3](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.5.3), [v2.5.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.5.2) and [v2.5.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.5.0) release notes for the full detail.

## Monitoring

### Multi-WAN Monitoring

Every WAN at a site is now monitored, not only the one carrying your traffic right now. (#1098)

- **Each WAN gets a vantage, which names how its probes get out.** Either a source IP the gateway policy-routes out that WAN, or an agent sitting behind it.
- **An agent on the gateway is the recommended vantage.** It binds probes to each WAN's own interface, so nothing depends on a policy-based route per WAN existing and staying correct. It is supplemental: your site keeps collecting exactly the way it does today.
- **If you already run an on-site agent, update it before setting this up.** Binding a probe to a WAN is new in this release, so an agent below 2.6.0 cannot serve as a vantage. Enrolled agents will show an **Update agent** prompt.
- **Latency & Packet Loss filters by WAN** - one alone, several compared, or all of them. A host probed from every WAN lines up side by side, one color per host and one line pattern per WAN. **Live View** has its own selector with its own saved selection, so watching one WAN never moves your analysis views.
- **Jump from a moment on the live timeline straight to the charts, and back again.** The moment you were looking at, the WAN and the category all carry across, and neither view's saved filter is touched on the way.
- **Latency Targets, Flaky Monitoring Targets and Network Tools all name the WAN.** Network Tools can run a probe from any vantage, which is how you confirm a policy-based route or an interface bind is doing what you think.
- **ISP Health grades each WAN on its own counters, plan speeds, targets and hops**, instead of pairing one WAN's traffic with another's expectations. Upstream Path Discovery runs per WAN.
- **Metered WANs cost less to monitor.** Continuous probing runs about 5.4 GB a month at 25 targets on the 10 second default, which is most of a small satellite or cellular plan. Satellite, cellular and fixed wireless each get fewer targets and a slower cadence, and a configured Data Usage cap tightens it further. What is left rotates across access hops, transit and path endpoints, so you keep a view of the whole path rather than detail on your first mile and nothing beyond it.

### ISP Health

Several of these apply to single-WAN sites too.

- **Loaded latency measures the line, not its worst responder.** Samples are now collapsed by instant across every internet target on the WAN, since a queue on the access link sits in front of all of them. One ICMP-deprioritized host no longer sets the figure on its own, and the figure no longer drifts as you add targets.
- **A line that stays clean under load is graded clean**, rather than as an absence of evidence, and a run of clean load episodes after bad ones reads as the line having been fixed. Evidence is weighed by how recent, how loaded and how sustained it was.
- **A WAN speed test can raise the figure** where it read higher and actually saturated the link. Probes sample on their own cadence, and a short event's peak queue can build and drain between two of them unseen.
- **Off-path access hops stop feeding packet loss**, unless they are all a site has. A hop that answers pings but appears in no trace carries none of your traffic.
- **Starlink is graded on measured dishes rather than estimates.** Idle latency: 23 ms is the best the medium does and scores full, 42 ms is where a healthy Backup dish sits. Loaded: 3 ms excellent, 12 ms acceptable, replacing a ceiling that could not fail anything. A dish reporting a reduced-speed plan tier is graded on whether it carries usable traffic rather than on ratio, so a backup doing its job in an emergency stops reading as a failure.
- **GPON upstream loaded loss is graded against 1.5%, up from 1.0%.** A PON's upstream is shared on TDMA grants and a gig plan alone is most of it, so contention loss while an upload saturates is the medium behaving normally rather than a fault. It is also where Adaptive SQM does its work, since an AQM controls a queue by dropping - at the old ceiling a correctly shaping line was graded down for it. A genuinely oversubscribed segment still fails. Downstream, XGS-PON, DOCSIS and Starlink are unchanged.
- **A report is recomputed when the inputs behind it change** - a target edit or a discovery run on any WAN, and the moment a site's agent and console are both finally up, since a report computed before that saw only part of the site.

### Upstream Path Discovery

- **A UniFi Cellular Modem WAN is known to be cellular before anything is probed**, so you are not asked. It is the one topology that can be settled without asking; a third-party modem or a bridged carrier router is equally cellular but looks like any other WAN, so those still ask.
- **The modem's own tunnel endpoint is no longer offered as a first-mile hop.** It sits on your side of the radio and answers every trace in a fraction of a millisecond, so monitoring it measured the tunnel rather than the carrier. Carrier hops past it, CGNAT included, are still offered.
- **Discovery no longer stalls on a CGNAT first mile.** A run could hang indefinitely on the step that attributes hops to networks, with nothing in the log to say why.

### Device Stats

- **Restarts and alerts are marked on the charts.** Every chart on the tab carries a mark on the time axis for each restart and each alert raised against a charted device, hoverable for the reason behind it: power loss, a firmware upgrade, a kernel panic, a watchdog reset. Unexpected restarts show in the warning color and planned ones are muted, marks fold together when they would collide onto one another, and they filter with the legend badges, so hiding a device drops its marks the same way it drops its line. (#1105)
- **SFP Stats and ONT Stats carry their own.** A temperature or RX/TX power breach marks the module and port it belongs to, so a switch with several modules marks only the one that breached. An attached ONT's alerts sit on the PON charts where the counters they explain are plotted, with PON link down raised to the optics charts as well, since it is what the RX and TX traces are usually being read against.

### Live View

- **A download and an upload read the same color everywhere.** The rate tiles, the live chart, the **Network Performance** throughput chart and **Fabric Ingress** / **Fabric Egress** all take the same pair a speed test result uses, so a rate no longer changes color depending on which card it is on. The **Dashboard** live card shares the change.
- **The tiles read better on a phone**, and round-trip figures hold two decimals below 100 ms and one at or above it, which also stops the tile width jumping as the number crosses over.

## Alerts & Schedule

- **One outage pages once, and names the WAN rather than the hosts behind it.** An access-layer break used to raise an alert per monitored target, so a single first mile going down arrived as a notification for every host behind it. There is now one open alert per WAN and per kind, classified partial or total, with a site-level alert when every WAN of a multi-WAN site drops together. A confirmed total supersedes the partial it grew out of, so the two never stack in **Active Alerts**, and Fabric and Custom targets keep their per-target alerts. Three rules ship enabled. (#1101)
- **Rule seeding is one-time per install**, so a rule you delete stays deleted instead of returning on the next restart.
- **The dish raises its own alerts.** Starlink reports more about itself than any other source we poll and was the only one with nothing alerting on it. Six conditions now fire from the dish poll: its own alert codes and disablement state, a sustained obstruction or persistently low SNR, alignment departing from the dish's own 7 day baseline, an Ethernet link negotiated below what that dish has been seen to reach, outage seconds accumulating over a rolling day, and the transition into a service rate limit. Their severity deliberately does not soften for a backup: a Starlink usually has no vantage, no agent and no monitored targets, so the dish is the only sensor on that link, and a degraded backup is silent by construction until the moment you need it. (#1102)

## Config Optimizer

- **Smart Queues Not Shaping on \<WAN\>** - UniFi Network regularly accepts the Smart Queues toggle on a WAN without provisioning the shaper: the setting reads as on, and the connection runs unshaped with nothing on screen to say so. Network Optimizer now reads the gateway's traffic control over SSH and raises a recommendation when the shaper is not actually there, with the fix - add any QoS rule in UniFi Network, which makes it provision the queues. A WAN shaped in only one direction is reported naming the direction that is not. It runs with the existing **Performance Suggestions** option, and stays silent whenever it cannot see the answer. (#1100, closes #1083, thanks @SamanthaFFM for the report and @Optic00 for the PPPoE detail)

## Multi-Site

- **A site with more than one WAN is told where the second one gets monitored.** A card on **Settings - Multi-Site** names the steps and names the site it means. It appears only where it is news - more than one WAN, and nothing yet monitoring the second - so a site already covered never sees it. Dismissed per user rather than per install.
- **A deliberately disabled agent stops counting against its site.** The site card read "0/1 agents online" for a site whose only agent had been turned off, so a choice read as an outage.
- **The Site ID preview shows the ID the site will actually get**, including the suffix added when the name collides with an existing site.

## Dashboard

- **A restart reason that belongs to an earlier boot is not shown.** A device that had just restarted could be shown the reason for its previous run - an AP that was power cycled kept reporting a firmware upgrade from days earlier. The **Device Status** card now resolves the reason against the boot the device is currently reporting. Nothing about how reasons are probed, classified, stored or alerted on changed. (#1099)

## Settings - Audit Log

- **The Admin requirement now sits on the log itself**, including the CSV and JSON exports, rather than only on the pages and endpoints in front of it. Nobody who could read it before is affected. (#1096)

## Fixes

- **Handing collection back from a main site's agent takes effect immediately.** Unchecking "an agent collects for this site" left the UniFi Console still being reached through the agent tunnel, so every console read failed once that agent stopped. Turning it on or off now moves the console straight onto the right path, and the device routing setting no longer appears to do nothing for up to a minute. The **Settings** hints that describe tunnel routing agree with each other again.
- **A covered site is known to be covered before collection starts.** For up to a minute after a restart, and periodically after that, a site whose agent collects for it could behave as though it did not: probes ran from this server, device access went direct instead of through the tunnel, and a console connecting in that window stayed direct. On a server that is not on the network it monitors, that meant measuring the wrong network entirely.
- **Probing follows the setting, device polling follows the agent.** One question used to gate both, and they are not the same question. SNMP reads a device's own counters, identical whoever asks, so this server carries on while the agent is offline and keeps the site's device history. A probe measures the path from wherever it runs, so probing and upstream traces now stand down and report that they are waiting for the agent, rather than storing this server's route under the site's name. Results from an agent still probing a site it no longer covers are discarded rather than written alongside the server's.
- **Device SSH says it is waiting for the agent**, instead of reporting the underlying socket error, which showed up on cellular modem polling. The gateway message no longer names Adaptive SQM, since it is shown for every use of gateway SSH.
- **Removing a main site's last agent clears its tunnel routing**, since with no agent left those settings could only point at something that would never answer. Secondary sites keep theirs, because the tunnel is their only way in.
- **Run Test from Gateway says why it cannot run.** It needs the WAN interface list from the site's UniFi Console, and with the console unreachable the button did nothing at all.
- **A site's name shows as soon as multi-site is turned on.** Enabling it left the header's site badge and everything else that names the current site blank until you navigated away and back.
- **The Upstream Path Discovery link in the access technology prompt goes somewhere.** It rendered its own address as text, so it led nowhere.
- **The QoS rule menu path reads the same everywhere.** The app gave the path to UniFi Network's QoS Rules three different ways. (#1100)

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.5.3

> **On-site agents: update recommended.** Two fixes. Stopping or restarting an agent could leave a false packet-loss spike in your monitoring history: the restart cut off in-flight measurements and the incomplete results were counted as loss. And a site reaching its UniFi Console, gateway SSH, or modem / ONT pages through an agent by hostname rather than IP could be refused outright, with a misleading SSH error. IP-addressed sites were unaffected by the second. Enrolled agents will prompt to update.

Mostly Monitoring this time: a site whose UniFi Console is unreachable is now readable rather than hidden behind a banner, ISP Health gains Uptime and scores outages against the window you are looking at, and every Monitoring setup action is audited. See the [v2.5.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.5.0) for what's new in v2.5.0+.

## Monitoring

- **A site whose console is down is still readable.** Losing the UniFi Console used to replace the whole page with a banner. The banner now sits above the page and everything built on stored history keeps working: Live View plays back its timeline, and the WAN chart, gateway CPU/memory/temperature and fabric ingress/egress all fill in. The history was already there; the page just refused to show it without the console.
- **ISP Health grades an offline site.** The expected ISP speeds come from the UniFi Console, so an unreachable console meant no grade. The last successful read is now remembered per WAN and used when the console cannot answer, labeled as remembered rather than current. A site that has never had a successful read still waits, having nothing to score against.
- **Monitoring setup actions are audited.** Adding, pausing, deleting and retiming a latency target, saving alert thresholds, turning collection on or off, resetting the InfluxDB connection, running or committing Upstream path discovery: none of these left an audit entry. They all do now. Failed edits say so, too: pause and delete used to swallow errors, so a rejected change looked like a row that simply refused to move.
- **A site's own admin can finish that site's InfluxDB setup.** Setting up the installation's InfluxDB server stays an instance-wide Admin task; adding one site to a connection that already exists does not. A site admin could previously reach the wizard and never be able to complete it.
- **A main site can hand its collection to its on-site agent.** Probes, path discovery and SNMP run at the site and this server stands down. For installs where the server is not on the network it monitors. Off by default, and the toggle only appears once an agent is enrolled.

### ISP Health

Outages and congestion were scored on absolute counts, so a 15 minute disruption cost the same whether you were looking at 24 hours or 30 days. Both now scale to the window.

- **Uptime** - New, above the three dimension gauges on the score card, and leading the dimension grades in Export PDF. It counts partial path disruptions, not just total blackouts, so a path that lost most of its targets for ten minutes shows up instead of reading as a clean 100%.
- **Outage and congestion penalties are relative to the window.** One brief outage no longer takes double digits off a 30 day score, and outages straddling the window edge only count the part inside it. Nine congested hours used to bottom out the curve regardless of window length, quietly costing healthy networks around 30 points on a month view.
- **Stability and Congestion on the network cards and hop rows.** The two aspects that fed the grade invisibly now sit next to P90 Jitter and Loss%, so a low grade points at its own cause. Where that cause is congestion, the event count jumps to Path & Congestion Events and highlights the entry.
- **Packet loss inside your own network is subtracted.** Network Optimizer also measures loss to your own gateway. If packets are being lost on your side - a bad cable, a marginal SFP, a saturated uplink to the gateway - that same loss appears in every measurement to the internet. It is now subtracted, matched in time, so your ISP is not graded for a problem inside your own network. A window with no gateway readings grades exactly as before.
- **Flat-lined targets stay out of Loaded Loss.** A target sitting at 100% loss all window says nothing about behavior under load, but it dominated the average.
- **Implausible throughput samples no longer define Loaded Loss.** A single bogus WAN rate reading, several times your plan speed, could mark a quiet window as loaded on its own - which is how a counter artifact turned a healthy month into a double digit Loaded Loss figure.
- **Faster on long windows.** 30 day compute on a large site dropped from roughly 13 seconds to under 7, at the same resolution and with the same results.

### Setup

- **The status stays current while you watch it.** The page used to be a snapshot from load time: fix the problem and nothing changed until a reload. InfluxDB reachability, SNMP poll health, collection state and agent presence now update live, and updates hold off while a custom OID or Monitoring Interfaces edit is in flight rather than tearing the form away mid-edit.
- **Collection status reports both collectors.** It could read "Agent running" when the agent died an hour ago, and on an agent site it credited this server for work it does not do. A site with an agent now gets a second line for the agent's own state, since the two fail independently.

### Upstream path discovery

- **Better first-run targets, calmer card.** Candidate verification is stricter on a WAN's first run - the run that seeds your monitoring targets - and the card now follows discovery smoothly and lands on the top instead of jumping section to section.

### Monitoring Interfaces

- **Management VLAN** - The VLAN field is relabeled and its help text rewritten. It sets the modem or ONT's management VLAN, not the WAN's own VLAN tag, and is rarely needed.

## Multi-Site

- **The Sites table updates itself.** A site removed by another admin, or your own access being granted or revoked, used to leave the table showing the old list until you navigated away and back.
- **A Site Admin can see the Multi-Site tab.** It asked for an instance-wide Admin while everything inside it already answers per site, so a site's own admin could reach Multi-Site by link but never see the tab.
- **Tightened up several edge cases in the site creation and removal lifecycle.**

## Settings - Audit Log

- **Every event says which site it acted on.** Most events - everything done through the normal UI - were written with no site at all, so filtering by the default site returned nothing while other sites worked. Historical rows stay blank and are not backfilled: the site was never recorded, and guessing would put something false in a compliance log. Instance-wide actions like licensing and auth policy stay off a site rather than filing under whichever one happened to be open.
- **Every event says what it acted on.** An entry used to say a monitoring target had been paused without saying which one. There is now a Target column reading "Latency Target: Test".
- **Export CSV/JSON returns the whole log again.** Export quietly filtered to the current site and dropped every event with no site of its own - which was most of them.
- **Filters match regardless of case.** Searching an actor as "Kira" found nothing for a user stored as "kira", and a capitalized Site ID returned an empty log.

## Adaptive SQM

- **Larger download burst** - New per-WAN setting raising the download burst from roughly 40 µs of line time to 1 ms, so senders arriving in clumps are not clipped by the shaper. Helps downloads that fall short of full speed, especially to Wi-Fi clients and from distant servers. Upload is unaffected. (#1009, thanks @Optic00)
- On by default for WANs configured from here on. Existing configurations keep what they have, so no deployed connection changes behavior on upgrade.
- **Trying it on a connection you already run** takes two steps: tick **Larger download burst** on the WAN, then deploy Adaptive SQM again. The setting lives in the script on your gateway, so ticking it alone changes nothing until you redeploy.

## Performance Tweaks

- **Firmware gate raised to UniFi OS 5.1.28.** Verified on the bench: 5.1.28 changes nothing the tweaks depend on.

## Deployment

- **Non-standard reverse-proxy port** - Installs fronting Network Optimizer with a reverse proxy on a port other than 443 can declare it with `REVERSE_PROXIED_PORT`, and the speed test link, results callback, nginx configuration and CORS allow-list all pick it up consistently. Deployments that do not set it behave exactly as before.
- **A local health check stays on the local listener.** With a canonical hostname configured, `http://127.0.0.1:8042/api/health` was redirected to the public hostname, so a check that never needed to leave the box depended on public DNS and the proxy being reachable from inside the host. Installers and process supervisors could report a healthy install as failed. Browser traffic is still redirected as before. (#1091, thanks @Jason-Morcos)
- **macOS keeps its privacy approvals across updates.** The native installer signed the app in a way that gave it a new identity on every rebuilt install, so macOS treated a routine update as a different app and the approvals you had granted stopped applying. (#1090, thanks @Jason-Morcos)

## On-site agent

- **A stop no longer plants a false loss spike.** See the note at the top; this is the fix worth updating an agent for.
- **A hostname whose DNS answer includes a placeholder address is reachable again.** The agent only connects to addresses inside its own site, and a resolver returning `::` alongside the real address got the whole name refused.
- **SNMP configuration reaches a reconnecting agent immediately**, instead of the agent polling with stale settings until the next refresh.
- **The LAN speed test page port is configurable** - `--speed-test-port` natively, `AGENT_SPEEDTEST_PORT` on the container - for a host where the default is taken, or where 443 is free and you would rather use it.

## Fixes

- **WAN Steering boot script on Windows installs** - The boot script was written with Windows line endings, so the gateway could not execute it: WAN Steering ran fine after deployment and then silently never came back after a gateway reboot. Docker and macOS-native installs were never affected. **If you run Network Optimizer on Windows and use WAN Steering, redeploy it once after upgrading** - upgrading the app does not rewrite the script already on your gateway.
- **udm-boot service unit** - Installed with the same exposure. It runs everything in `/data/on_boot.d/` at boot, so Adaptive SQM, Performance Tweaks and Monitoring Interfaces all depend on it. Every file Network Optimizer writes to a gateway now gets correct line endings.
- **A revoked MFA requirement stays revoked.** Being promoted to a role that requires MFA sends you to Account Security, and being put back to a role that does not could not clear the requirement, so you kept being told you owed a factor you did not.
- **Also fixed:** several smaller issues in the guided tour (steps behind collapsed cards, a stray Skip on the final step), chart resolution rounding, two sources of spurious audit log entries, and button and tooltip styling.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.5.2

> **⚠️ On-Site Agent update recommended for this release.** The agent gained a self-healing watchdog for a rare failure where it could go silent for hours while its process stayed alive, plus disk-backed result spooling and probe isolation. Enrolled agents below 2.5.2 will show an **Update agent** prompt in the Multi-Site agent list. One-time for this release; sites running fine today aren't at risk, but the fix is worth taking.

More fixes and refinements on top of v2.5.1, with smarter ISP Health scoring for PPPoE connections. See the [v2.5.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.5.1) for what's new in v2.5.0+

- **_Coming Soon_** - a hosted Network Optimizer, for people who don't have a home server or don't want to set up the infrastructure. $15/month for up to 3 sites, with a 14 day free trial and enterprise-grade security. The commercial hosted plan is $25/month per site, adding full management and consulting - see [pricing and licensing](https://ozarkconnect.net/network-optimizer/licensing). The on-site agent runs on your gateway, so the only thing you give up is LAN speed testing. WAN speed testing is included, with some data limits.

## Multi-Site

- **On-Site Agent self-heals a wedged async I/O engine** - an agent went dark for hours while its process stayed alive: the gateway's kernel lost an epoll wakeup, freezing .NET's socket event loop so every async operation timed out while the network was fine. The agent now runs a loopback canary that detects this (a 127.0.0.1 connect can't time out for network reasons), spools its backlog to disk, and exits for systemd or Docker to relaunch. Recovery in about 3 minutes instead of indefinite silence, with no data lost - and that same spool now carries the backlog across deliberate restarts and updates too. Real WAN or server outages never trip it.
- **One hung probe can't freeze the rest** - the incident took every target dark from a single stuck pipe read. Each probe now gets a hard deadline, and a probe whose output can't be read is recorded as a gap rather than as a fabricated 100% loss. This hardening applies to server-side probing as well.
- **LAN speed test relights with the agent** - on native installs the speed test nginx stopped whenever the agent stopped and never came back without a manual start. It now follows every agent start automatically.

## Monitoring

### ISP Health

- **PPPoE connections are scored for what they actually cost** - a PPPoE session terminates on a BNG, and the BNG usually sits deeper in the network than the OLT or DSLAM, so your first hop is further out through no fault of the line. ISP Health now detects the session from the gateway itself and widens what it expects across latency, jitter, RTT stability, loaded loss and loaded latency, on top of your access medium's own expectations. The latency allowance is tuned per medium (2 ms on PON, 1 ms where the BNG is typically a local hop), and the jitter and stability allowances are composed so they count on a quiet line and fade on one that is already noisy. The header reads **Scored as GPON (PPPoE)**, so a widened threshold is never invisible.
- **Bufferbloat is still called out on PPPoE** - the loaded-latency allowance is deliberately small. The BNG's per-subscriber shaper is a bufferbloat source, and a line that buffers badly should still grade down for it rather than be told it's normal - that's what **Adaptive SQM** is for.

### Network Performance

- **Access network technology asks only for the medium** - PPPoE is no longer offered in **Upstream path discovery**. It isn't an access medium: it rides GPON, DSL or Active Ethernet, and choosing it meant giving up that medium's tuned thresholds for a generic band. Pick what the session rides and the session itself is detected for you. Connections already set to PPPoE move to the detected medium where the first upstream device identifies one.

### Live View

- **WAN chart hover and crosshair behave** - the crosshair now only tracks inside the plot area, hover-hold reads the real plot rectangle instead of a stale estimate, and a leftover hover state can no longer freeze the chart mid-redraw.

## Fixes

- **Nothing trusts the UniFi Console until it answers** - a failed console request was cached as though it were real data, so the app could briefly believe your site had no devices or no networks, and ISP Health would score in that window without expected WAN speeds or PPPoE detection, then cache that for 15 minutes. Most likely right after a restart, when the first request is the one that fails.
- **Export PDF fixes** - the Score Breakdown claimed "No data for this dimension in the window." under **ISP Network** despite printing its score right above, and the summary line named your access technology twice ("DOCSIS (DOCSIS (Cable))").

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.5.1

Quick fixes for v2.5.0. The full v2.5.0 notes are included below - if you're coming from v2.4.x or earlier, that's the whole picture in one place.

## Fixes in v2.5.1

- **Monitoring - Live View** - The **Port Statistics** table renders on multi-device sites again. The device filter and its **Clear filter** control are now scoped to the tab in view (**Gateways & Switches** vs **APs**), and a stale saved filter that hid every device is dropped instead of leaving the table blank.
- **Monitoring - ISP Health** - Partial-loss detection now weighs every monitored internet destination, not just the two rows the waterfall displays, so the same event reads the same at every site - and several regional endpoints of one provider count as one network, not several. Long outage waterfalls collapse to their first and last rows with the hidden middle a click away.
- **Security Audit** - **Firewall: Internet Block Bypassed** no longer flags return-only allow rules (RESPOND_ONLY, or legacy ESTABLISHED/RELATED) or rules aimed at a non-external zone - neither can carry new internet traffic (#1076, thanks @jimstrang for the report and the fix).

*Everything below is v2.5.0, republished:*

Identity, SSO and RBAC. **Security that scales to your install: stay with a single administrator, or add roles, MFA and SSO as you need them.**

This release adds accounts, roles, per-site access, MFA and passkeys, single sign-on and an audit log - none of it required to keep running the way you do today.

## Identity, SSO and RBAC

- **Accounts with roles** - Admin, Operator or Viewer, globally or per site, so someone can watch a site without being able to change it.
- **Per-site access** - grant a person one site, several, or all of them.
- **MFA and passkeys** - sign in with a passkey, or require an authenticator app for a given role. Recovery codes included.
- **Single sign-on** - add an OpenID Connect or SAML 2.0 provider, with the redirect and metadata URLs ready to paste. New accounts are either created on first sign-in or required to exist already; roles are set on this side.
- **Audit Log** - every change recorded with who, where, and whether it succeeded, kept for a year, filterable and exportable. It records whether or not you set up any of the above.
- **The UI follows your role** - controls you cannot use are hidden or read-only, rather than failing when you click them.

## Managed SSH Key

- **Generate or upload a keypair per site** in Settings - Connection, instead of shelling into the container to place a key file.
- **Install on gateway** puts it on a Cloud Gateway in a couple of clicks, which is the one place UniFi Network cannot place a key for you.

## Monitoring

- **Chart tooltips list every series**, ordered to match how the lines sit on the plot, with a dot on each line at the point you are reading. Across Network Performance, Device Stats, SFP Stats, CM Stats, Cellular Stats, Starlink Stats and ONT Stats.
- **New data streaming in no longer pulls the tooltip away.**
- **ISP Health's latency chart gets all of the above**, plus its own series filter: click a chip to isolate one provider, click again for all, Ctrl-click to drop just one.
- **A clear-filter control on the chip rows**, to get every series back in one click.
- **ISP Network hops show their address** - hover a hop for the IP it answered on and its reverse-DNS name, so you can line our reading up against your own traceroute (#1070, thanks @cypherstream).
- **An outage now shows as a gap on the ISP Health chart** instead of the line running through it.
- **SFP Stats temperature** - a temperature line could double back on itself after an outage.
- **WAN Live Chart** - clicking the timeline inside the last minute parks the cursor where you put it instead of jumping back to live.
- **Packet Loss Events** - following a loss event from ISP Health opens the Investigate card every time, not just after the first page load.
- **Switches that offset their ifXTable index report traffic again** - affected ports read as zero and the switch eventually dropped out of polling. This is specific to legacy UniFi Network devices that index this way, the US-8 being the known case (#1071, thanks @jimstrang for the report and the walk data).

## WAN Speed Test

- **A path-analysis retry loop could pin the server** - a narrow combination to land on, but anyone who did had a pegged server and no idea what was doing it. Retries are now bounded per result.

## Alerts & Schedule

- **Acknowledge All followed by Resolve All works in one click**, instead of resolving one alert per click and appearing stuck.

## Security Audit

- **UniFi domain-group firewall destinations resolve** instead of being reported as unresolved (#1063, thanks @jimstrang).

## On-Site Agent

- This release ships a new agent build carrying the SNMP fix above. The update is **optional**: it only matters if you have legacy UniFi Network devices like the US-8. Nothing prompts you, and enrolled agents keep working as they are.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.5.0

Identity, SSO and RBAC. **Security that scales to your install: stay with a single administrator, or add roles, MFA and SSO as you need them.**

This release adds accounts, roles, per-site access, MFA and passkeys, single sign-on and an audit log - none of it required to keep running the way you do today.

## Identity, SSO and RBAC

- **Accounts with roles** - Admin, Operator or Viewer, globally or per site, so someone can watch a site without being able to change it.
- **Per-site access** - grant a person one site, several, or all of them.
- **MFA and passkeys** - sign in with a passkey, or require an authenticator app for a given role. Recovery codes included.
- **Single sign-on** - add an OpenID Connect or SAML 2.0 provider, with the redirect and metadata URLs ready to paste. New accounts are either created on first sign-in or required to exist already; roles are set on this side.
- **Audit Log** - every change recorded with who, where, and whether it succeeded, kept for a year, filterable and exportable. It records whether or not you set up any of the above.
- **The UI follows your role** - controls you cannot use are hidden or read-only, rather than failing when you click them.

## Managed SSH Key

- **Generate or upload a keypair per site** in Settings - Connection, instead of shelling into the container to place a key file.
- **Install on gateway** puts it on a Cloud Gateway in a couple of clicks, which is the one place UniFi Network cannot place a key for you.

## Monitoring

- **Chart tooltips list every series**, ordered to match how the lines sit on the plot, with a dot on each line at the point you are reading. Across Network Performance, Device Stats, SFP Stats, CM Stats, Cellular Stats, Starlink Stats and ONT Stats.
- **New data streaming in no longer pulls the tooltip away.**
- **ISP Health's latency chart gets all of the above**, plus its own series filter: click a chip to isolate one provider, click again for all, Ctrl-click to drop just one.
- **A clear-filter control on the chip rows**, to get every series back in one click.
- **ISP Network hops show their address** - hover a hop for the IP it answered on and its reverse-DNS name, so you can line our reading up against your own traceroute (#1070, thanks @cypherstream).
- **An outage now shows as a gap on the ISP Health chart** instead of the line running through it.
- **SFP Stats temperature** - a temperature line could double back on itself after an outage.
- **WAN Live Chart** - clicking the timeline inside the last minute parks the cursor where you put it instead of jumping back to live.
- **Packet Loss Events** - following a loss event from ISP Health opens the Investigate card every time, not just after the first page load.
- **Switches that offset their ifXTable index report traffic again** - affected ports read as zero and the switch eventually dropped out of polling. This is specific to legacy UniFi Network devices that index this way, the US-8 being the known case (#1071, thanks @jimstrang for the report and the walk data).

## WAN Speed Test

- **A path-analysis retry loop could pin the server** - a narrow combination to land on, but anyone who did had a pegged server and no idea what was doing it. Retries are now bounded per result.

## Alerts & Schedule

- **Acknowledge All followed by Resolve All works in one click**, instead of resolving one alert per click and appearing stuck.

## Security Audit

- **UniFi domain-group firewall destinations resolve** instead of being reported as unresolved (#1063, thanks @jimstrang).

## On-Site Agent

- This release ships a new agent build carrying the SNMP fix above. The update is **optional**: it only matters if you have legacy UniFi Network devices like the US-8. Nothing prompts you, and enrolled agents keep working as they are.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.4.0

This release answers a question UniFi Network could never answer before: exactly why did that device reboot? Plus a guided tour of what's new, an ISP Health report you can hand your ISP, and read-only gateway interface diagnostics with a WAN lease countdown.

## What you missed on v2.3.1

- **One-click Device Monitoring toggles** - ONT, Cable Modem, Cellular, Starlink and Monitoring Interfaces each got a Disable/Enable switch.
- **Sharper ISP Health scoring** - per-technology RTT stability grading, path witness absolution, and AWS path-end targets.
- **Speed test results link into Live View** at the moment the test ran.
- **Multi-Site onboarding picks the site** during UniFi Console onboarding.
- **CyberSecure upgrade advisory** when the gateway's Suricata engine has an update waiting.

See the [v2.3.1 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.3.1) and the [v2.3.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.3.0) for the full detail.

## Guided Tours

- **A short walkthrough after you upgrade** - land on the Dashboard and Network Optimizer offers a tour of what's new, spotlighting each feature where it lives. Later means later, not "ask me again tomorrow". Replay any tour, or turn them off entirely, in the new Guided Tours card in Settings - Application.

## Dashboard

- **Why a UniFi Network Device restarted** - hover the uptime on a Dashboard device card for the reason behind the current boot: firmware upgrade, commanded restart, lost power, a hang, or a kernel panic, with the evidence behind it. Reasons are read from the device itself and backfilled, so devices that rebooted before this release get answers too.
- **_Coming Soon_** - firmware / UniFi app upgrade orchestration, taking into account historic WAN and LAN activity patterns, device topology, preferred speed of rollout, and more.

## Monitoring

### ISP Health

- **Export PDF** - the whole scorecard for the window on screen, naming the WAN and ISP it scored. Ready to attach when you open a ticket.
- **Category filter pills for Path & Congestion Events** - narrow the feed to the kind of event you're chasing. (#1050)

### Live View

- **The timeline shows the clients that were connected then** - scrubbing back used to show only who is connected right now. Clients are rebuilt from the telemetry for the moment you're viewing, on the device they were actually attached to, and keep their names even after weeks away.

### Network Tools

- **Inspect a gateway interface** - read one interface live off the gateway: link state, addresses with the DHCP lease as a countdown, SFP diagnostics, and resolved neighbors. An ISP that quietly stops renewing gives no warning, and UniFi Network never shows how long your lease is good for. (#1054, thanks @cypherstream for the idea and the command)

## Alerts & Schedule

- **Device Offline now fires, and the new Device Recovered closes it out** - the seeded Device Offline rule never had anything publishing to it. Both events now publish as a paired cycle and ship enabled, so an outage announces itself and then tells you when it's over.
- **An upgrade no longer looks like an outage** - devices UniFi reports as upgrading, provisioning or adopting are never announced as offline, and an outage that turns out to be an upgrade closes as recovered.
- **Device Restarted** - a new rule whose severity follows the reason: quiet when someone meant it, a warning when nobody did.

## Security Audit

- **Return-traffic rules are no longer flagged** - established and related return rules are deliberate, and are now classified as intentional exceptions. (#1056, thanks @jimstrang)

## Performance Tweaks

- **SFP 2.5G mode retries at boot** - the SGMII+ mode set retries instead of warning once and giving up, so a port that comes up slow gets another chance. (#1053, thanks @Optic00)
- **UniFi OS 5.1.27 supported** - community tested and verified.

## Multi-Site

- **On-gateway agents get the right upgrade command** in the agent list, instead of instructions that don't apply to a gateway.
- **The native installer refuses to run on a UniFi OS gateway** - that's the wrong install for that box, and it now says so.

## Fixes

- **Uptime reads "1 day, 2 hours"** instead of "1 days".
- **Client WAN Test max box** shows both directions of the bottleneck link when it lands on the AP feeding a Wi-Fi client.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.3.1

More Monitoring depth and multi-site polish. Speed-test results now replay in Live View, ISP Health grades latency stability per access technology, and every Device Monitoring integration gets a Disable/Enable toggle. See [v2.3.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.3.0) for what's new in v2.3.0+.

**Optional On-Site Agent update:** agent binaries since v2.2.0 detect an unreachable SNMP device in seconds instead of burning full walk timeouts, which also makes SNMP credential self-heal responsive on agent sites. Only agents still on 2.1.0 are affected - if yours relay SNMP monitoring, re-run the agent install script whenever convenient. Agents on 2.2.0 or newer already have this, and 2.1.0 otherwise keeps working fine. **Note:** please disregard the incorrect command for on-gateway upgrade given in Settings->Multi-Site, use the correct gateway installation/upgrade script.

## Monitoring

- **Device Monitoring Disable/Enable toggles** - ONT, Cable Modem, Cellular Modem, and Starlink Device Monitoring each get a one-click Disable/Enable toggle in Settings, so you can pause polling without losing the saved config; the Dashboard cards respect it (#1044, #1046, #1047, thanks @Optic00).
- The **Flaky monitoring targets** advisory no longer counts loss from a gateway or shared-fabric outage against a target's averages.

### Live View

- **Speed-test results replay in Live View** - the date/time on every speed-test result detail now links into historic playback, paused just before the test, so you can watch the traffic light up the maps. (#1039)
- **Near-present playback fixes** - scrubbing close to now no longer shows every device offline or throughput stuck, an On-Site Agent test appears on the maps right away instead of minutes later, and resuming playback after sitting on the page starts at the parked instant. (#1039, #1041)

### ISP Health

- **Per-technology latency stability grading** - each hop's RTT wander is now graded against a band for its access technology instead of a one-size ratio: fiber's sub-millisecond wander no longer reads as a fault, and Starlink is judged against its own normal. (#1040)
- **Path witness absolution** - a hop's wander is forgiven when a destination proven to route through it shows a steadier end-to-end path, so ICMP-deprioritizing core routers don't drag the grade down. (#1040)
- **Cleaner ISP names** - legal-entity suffixes (LLC, L.C, L.P) are trimmed from provider names on the ISP card.

### Network Performance

- **AWS regional path-end targets** - Upstream path discovery probes the AWS regional endpoints, latency-ranks them, and surfaces the five best as monitorable Internet targets, tracked by hostname so AWS IP rotation doesn't break them. Unchecked regions are remembered and not re-suggested. (#1040)
- **Via column** - Path-end Internet hosts now show the farthest transit ASN they connect through, or "peered" when the path is provably transit-free. (#1040)
- **Custom targets as path witnesses** - a user-added Custom target, whether a known-stable CMTS ping or a more distant endpoint, now contributes its steadiness to ISP Health for the hops it crosses, without being treated as an internet destination. (#1040)
- **Smarter default filter** - the chart filter defaults to ISP when the site has no LAN targets.

### ONT Stats

- **Luleey LL-XS2510 covered** - the Realtek ONT Stick (HTTP) provider already handles this 2.5G XPON stick (stock Realtek firmware under its own branding); now locked in with tests and docs. (#1043, thanks @Optic00)
- **Optics in the custom ONT contract** - the Network Optimizer Custom (HTTP JSON) contract gains an optional optics section (RX/TX power, temperature, voltage) for modules whose DDM the gateway can't read. It fills only the fields the gateway leaves blank on SFP Stats; standalone configs chart it here. (#1036)

### Monitoring Interfaces

- **Disable/Enable toggle** - pause a monitoring interface (all gateway artifacts torn down, survives reboots) while keeping its saved config, then bring it back with one click. (#1042, thanks @Optic00)

## Dashboard

- **CyberSecure engine upgrade advisory** - the gateway's device card now notes when a CyberSecure (Suricata) engine upgrade is available.

## Multi-Site

- **Site picker during Console onboarding** - the Add Site wizard's Console step now offers the same Site field and "List Sites" button as Settings, for consoles hosting more than one UniFi site.
- **Configuration highlight** - the site whose Configuration panel is open is now highlighted in the Sites list.

## Fixes

- **Stray speed-test results** - client speed-test results (OpenSpeedTest and iperf3) arriving with an unprovisioned site slug are dropped instead of landing in the main site's results.
- **UniFi Console Connection** - fixed a crash during connect and errors from requests on an already-disposed client.
- **On-Site Agent offline** - agent sites now show "waiting for agent" instead of an SSH error.
- **Adaptive SQM on multi-site** - deployment status reloads when you switch sites, and the SmartQ settle timer is keyed per site so two sites can't collide.
- **Threat Intelligence** - client names are cached per site, so names no longer bleed between sites.
- **On-Site Agent uninstall** - reliably stops the agent process across all install modes.

## Installation

**Windows**: Download the MSI installer below

**Docker (Upgrade)**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux) or new installations, see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.3.0

Two headliners this release: new ONT monitoring providers (a Zyxel GPON-SFP stick and a vendor-neutral HTTP JSON provider you can attach to an SFP module), and continued Multi-Site work for multi-location and MSP deployments, most notably agent tunnels no longer silently breaking behind a reverse proxy. Plus sharper ISP Health Transit scoring and better device names on the maps.

See the [v2.2.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.2.0) for what came before this.

## ONT Device Monitoring

- **Zyxel GPON-SFP PMG3000 (HTTP) provider** - Read-only optics, line status, and temperature for the Zyxel PMG3000-D20B GPON-SFP stick on ONT Stats. (#1033, thanks @Optic00)
- **Network Optimizer Custom (HTTP JSON) provider** - Point it at any endpoint serving vendor-neutral PON stats and it feeds ONT Stats and alerts like a built-in provider. In Attach to SFP Module mode the PON data (link status, FEC/BIP errors) merges onto that module in SFP Stats, so a PON-over-SFP setup shows as one device instead of two.
- **Nokia ONT works on more firmware** - Sends browser headers and falls back to a page-walk auth flow, so ONT stats now populate on T-Fiber/Metronet CLEI variants that previously 401'd. (#929, thanks to the testers who helped figure this out)
- **Smoother setup** - Selecting a provider prefills the ONT Host with the address that device ships on, and the ONT form and Add-a-Site wizard no longer linger on stale state.

## Monitoring - ISP Health

- **Your direct peering now shows up in Transit Health** - Internet targets reached directly over your ISP's peering/IX are graded as a synthetic IX Peering entry instead of dragging Transit against a neutral fill, each peer scored on its own so one flapping peer doesn't crater it. (#1031)
- **More accurate Transit scoring** - Transit Health is now a plain involvement-weighted average (no more neutral-100 blend inflating it), jitter is scored at P90 instead of P95 to stop double-counting bursts, and a transit ASN is no longer penalized for jitter when a destination proven to route through it looks clean. Off-path networks scoring low now carry a tooltip explaining they may just be deprioritizing ICMP. (#1028, #1034)

## Monitoring - Live View

- **Better names and throughput on the LAN Flow Map** - UniFi Device Bridge clients (e.g. a Protect camera bridged onto the LAN) now show their friendly name and real throughput on the 2D/3D maps and in Client Performance, and name-less clients use UniFi's display name instead of a raw MAC. Works in historic playback too. (#1027)

## Multi-Site

- **Reverse proxies no longer silently break the agent tunnel** - The canonical-host redirect no longer catches the agent's gRPC stream, which could redirect the tunnel to death behind a reverse proxy while REST heartbeats kept the agent falsely green. A down tunnel now correctly reads as offline. (#1032)
- **Agent setup polish** - A LAN speed test toggle in the default-site token flow, a dismiss X on the expanded site config row, and an installer that self-remediates AppArmor-confined nginx and adds a `--uninstall` flag. (#1035)

## Fixes

- **Duplicate Health Issues entries** - A load-vs-refresh race could double every Health Issues entry (the "(2)" badges); refreshes are now serialized. (#1026)
- **Spurious console-connection error** - A reconnect mid-login no longer surfaces a "Cannot access a disposed object" error; it degrades to the normal retry. (#1026)
- **Technitium DNS detection** - Now prefers Technitium's /api/status endpoint. (#1023, thanks @jimstrang)

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.2.0

The headline: the On-Site Agent can now run directly on the site's UniFi gateway, so a monitoring-only site doesn't need a separate box for it. Plus a synced Live View timeline, sharper ISP/Transit loss, two Security Audit false-positive fixes, and SNMP credential self-healing.

## What's New

Catching up the v2.1 line, in case you're coming from v2.0.x (see the [v2.1.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.1.0) / [v2.1.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.1.1) notes for detail):

- **Multi-Site, rounded out** - self-healing UniFi Console connections, first-class alerts when a console or On-Site Agent drops, and a real site lifecycle (add, disable, remove) - enough to run every network you touch from one instance.
- **Native Starlink monitoring** - a live dashboard card with an obstruction sky map, a dedicated Starlink Stats tab with history, and ISP Health scoring built on what only the dish knows. Works at external sites over the agent tunnel.
- **Monitor duplicate management IPs** - two devices answering at the same address on different WANs (classically an ONT and a Starlink dish both at 192.168.100.1) can now both be monitored, via a per-interface alias IP on the gateway.
- **Nokia XS-010X-Q ONT support** - reads optical power and device info over the ONT's web interface, with a temperature alert and configurable thresholds.
- **Channel optimizer on a real scale** - the optimizer never moves an AP onto a measurably-worse channel, and channel scores are now readable.

## Multi-Site

**The On-Site Agent can now run directly on the site's UniFi gateway** - any current UniFi OS gateway (UCG, UXG, UDM, UDR, EFG lines). Monitoring-only by design: hosting a speed-test server on the router would compete with the data plane. The Set up agent wizard generates a third one-liner alongside Docker and bare metal. It installs to `/data` (persists on UniFi OS) with a memory-fenced systemd unit that holds a ~50 MB footprint, so it can never pressure routing or IPS. Free memory is the only check; there's no model gate. Re-running the command upgrades in place or reinstates the service after a firmware update, and `--uninstall` gives clean teardown.

- **Speed-test surfaces adapt** - a gateway-resident agent hosts no speed-test listener, so the LAN, WAN, and client speed-test pages explain how to add a separate agent box for testing instead of pointing at the router.

## Monitoring

### ISP Health

- **Outages that began before the view window** - an outage already in progress when a view opened was clipped to its recovery tail and mislabeled as a path-wide ISP outage with its duration collapsed to seconds. Detection now reaches back before the window start, so an outage is classified and timed consistently across views.

### Live View

- **Synced timeline playback** - scrubbing the timeline moves the 3D/2D map, the WAN chart cursor, the Port Statistics table, and the stat cards to the same instant, with uniform keyboard steps and no jump when resuming playback.
- **Click the WAN chart to seek** - clicking the WAN live chart scrubs the whole timeline to that instant, with a Historic badge and a play/pause control while off the live edge. Tap-for-tooltip is preserved on touch devices.
- **ISP/Transit loss accuracy** - the WAN chart Loss series and the map's WAN globes share one combined ISP+Transit loss figure, and loss is no longer dropped between sampling windows or when a probe cycle times out under load, so sustained loss shows for its full duration.

### 3D LAN Flow Map

- **Property-relative sizing** - devices, pipes, particle streams, and WAN globes scale with the property, so fixed-size objects no longer tower over shrunken buildings on large or multi-building sites.
- **Link speed tooltips and precise device height** - adds link-speed tooltips and accurate device height, and fixes a placement round-trip bug. The capacity changes also improve the 2D LAN Topology Flow Map.
- **Full-duplex link load colour** - link colour reserves red for both directions loaded; a single saturated direction reads as amber. Applies to the 3D and 2D maps.

### ONT Stats

- **Nokia ONT resilience** - the Nokia XS-010X-Q provider retries transient failures on a fresh connection, so intermittent stat gaps self-recover, and logs the ONT's raw responses so the ones that still fail leave a diagnosable trace.

### Setup

- **SNMP Community String length warning** - UniFi Network accepts a Community String longer than devices reliably support (20 characters), so switches silently drop from polling while the gateway keeps reporting - which reads as "no data from my switches". Setup and Live View now warn with the measured length, the banner auto-appears when the string changes mid-session and auto-dismisses once it's fixed, and a too-long value is never adopted as the polling credential.
- **SNMP credential self-heal** - a rotated Community String (or changed v3 credentials, or SNMP toggled off and back on) previously needed Monitoring disabled and re-enabled to pick up. The server now detects the fabric-wide poll failure, re-pulls the SNMP config from the UniFi Console, and adopts the change automatically - recovery in about 30-45 seconds on direct sites and within 2 minutes on agent sites.

## Security Audit

- **Missing Isolation false positive when a narrow block precedes a broad block** - a port-specific block (e.g. a DoT block) ahead of an all-traffic block made the isolation check fail and report the pair as unisolated. Partial-block rules are now transparent to the evaluation, so a broad block behind a narrow one still satisfies isolation, while an allow ahead of a broad block is still flagged as a bypass. (fixes #1010, thanks @jimstrang for the repro)
- **Raw-MAC policy sources recognized** - UniFi's newer raw source MAC restriction now parses alongside the older client-based shape, so a one-device allow ahead of a zone-wide deny is classified as an intentional exception instead of a rule-order warning. Also fixes a cross-zone eclipse false positive. (fixes #1011, thanks @jimstrang for the sample policy JSON)

## Performance Tweaks

- **UniFi OS 5.1.26 supported** - the firmware gate that disables deploying new tweaks on untested versions now allows UniFi OS 5.1.26, verified statically compatible and confirmed in the field. (thanks @mark0263 for confirming)

## Fixes

- **Duplicate default agent names** - new agents were named count+1, which collided after deletions (a site with a sole "Agent 2" minted a second "Agent 2"). Default names now take the first free number.
- **Site switcher kept a stale client pinned on Client Performance** - switching sites carried the pinned client along, pinning the new site's page to a client from the old site. The switcher now drops it (tab and range selections still carry).
- **Client identity for off-site viewers** - the agent's client-identity probe gained Private Network Access support for Chromium browsers enforcing public-to-private fetch rules at sites, so own-device identity resolves where the browser previously blocked it.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.1.1

A focused round of ONT monitoring, Starlink handling, and Wi-Fi channel improvements. See the [v2.1.0 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.1.0) for the bigger picture.

## Monitoring

### ONT Stats
- **Nokia XS-010X-Q** support - reads optical power and device info over its web interface (thanks @jakerobb for the traces).
- **ONT temperature alert** - fires when a monitored ONT reports a temperature over the limit.
- **ONT Alert Thresholds** - a new card to set the ONT temperature and RX-power limits.

### SFP Stats
- Empty RX / TX / Temp columns now explain themselves: the module isn't reporting DDM. If it's an ONT, monitor it directly instead.

### Monitoring Interfaces
- Selecting a **Starlink WAN** now steers you to native Starlink Stats instead of a monitoring interface, detected by ISP rather than WAN name (thanks @Optic00).

## Alerts & Schedule - Rules
- **Threshold shortcuts** - the SFP, ONT, and Device temperature rules link straight to the card that configures their limits.
- The SFP power alerts are renamed **SFP: RX Power Low** and **SFP: TX Power High** (they cover Active Ethernet and other optical modules, not just PON).

## Wi-Fi Optimizer - Channels
- The optimizer never moves an AP onto a measurably-worse channel, and channel scores are now on a real, readable scale.

## Fixes
- **LAN flow map** - corrected the throughput direction shown for hypervisor/server nodes.
- **Multi-site** - new default alert rules now enable on secondary sites that already run the matching monitoring.
- **UI tables** - action buttons stay readable on row hover and inside nested cards.

## Coming soon
- **Multi-WAN ISP Health and Monitoring** - a lot of the groundwork landed here; full support is likely the next minor release.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.1.0

**On-Site Agent update (optional):** this release includes a small agent update that fixes one minor bug - client speed tests run from an external site could log the IPv4-mapped (`::ffff:`) form of a client's address instead of its real IP. It's not critical, so update the agent on your external sites whenever it's convenient (re-run the install script, or use the in-app update prompt). Nothing else needs it.

Network Optimizer has been in production for over seven months and runs on roughly 15,000 networks today, mostly power users looking after their own homes and their family's. It has always had MSP-grade capabilities - deep monitoring, ISP Health, security auditing, alerting - that those power users found cool. Multi-Site is the newest piece, and 2.1 is where it comes together: self-healing console connections, first-class alerts when a UniFi Console or On-Site Agent drops, and a real site lifecycle (add, pause, remove) make it a genuinely viable way to manage every network you touch from one instance. Around that, 2.1 adds native Starlink dish monitoring, support for two devices that share one management IP across different WANs, and a round of Wi-Fi Optimizer and client-identification fixes. For what came before, see [v2.0.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.0) and the [v2.0.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.1) / [v2.0.2](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.2) patches.

## What's New

- **Multi-Site, rounded out** - Built on a single-site core with 7+ months in production, Multi-Site now has the operational pieces to run on day to day - connections that recover on their own, alerts when a console or agent goes offline, and a full site lifecycle - making Network Optimizer a viable way to manage many networks, not just your own. Still off by default and free for personal use on up to 3 sites.
- **Native Starlink monitoring** - First-class health for Starlink dishes: a live dashboard card with an obstruction sky map, a dedicated Monitoring tab with history, and ISP Health scoring built on what only the dish knows. Works at external sites over the agent tunnel too.
- **Monitor duplicate management IPs** - Two devices that answer at the same IP on different WANs (a common one is an ONT or cable modem sharing 192.168.100.1 with a Starlink dish on another WAN) can now both be monitored, using a per-interface alias IP on the gateway.
- **Self-healing console connections** - A UniFi Network restart, upgrade, or brief outage no longer takes your console connection down. Previously it stayed down until you re-saved the connection in Settings or restarted Network Optimizer; now it re-validates and recovers on its own, usually within a minute.

## Multi-Site

- **Disable / Remove Site** - A new section in each site's Configuration panel (Settings - Multi-Site). Disable stops that site's monitoring and console connection immediately and hides it from the site switcher, keeping all data so you can re-enable it in place later. Remove is permanent and behind a double confirmation: it deletes the site, its database, and its agent enrollments, and frees the license seat. InfluxDB buckets are deliberately left in place (removing them needs the admin token, which is never stored), and the confirmation tells you so. Both actions are blocked for the default site and the site you're currently viewing.
- **Clearer feedback during site creation** - The provisioning spinner now actually shows while a new site is being built, so you can see it working instead of wondering whether your click registered, and a re-entrancy guard swallows the double-click that could previously create a duplicate "-2" copy.
- **Add Site lands on the form** - The + card on the Sites page now scrolls the add form into view with the name field focused, instead of just opening the settings tab.
- **Live site switcher** - The switcher rebuilds in every open browser tab when sites are created, renamed, enabled, disabled, or removed, instead of waiting for a page reload. It also gained keyboard support: Escape closes it, Up/Down move through sites, Enter or Space selects.

## Monitoring

### Starlink Dish / Terminal Monitoring

- **Starlink Stats dashboard card** - A live panel centered on the obstruction sky map, rendered from the dish's own 123x123 SNR grid so blockages appear exactly where they sit in the sky. Alongside it: sky-obstruction percentage, dish-side packet loss, power draw, negotiated Ethernet speed, uptime, GPS fix, last outage, and any active dish alerts. Present by default with a configure prompt when no dish is set up, matching the Cable Modem and ONT cards.
- **Starlink Stats monitoring tab** - A new tab to the right of Cellular Stats with history charts for power draw, dish ping-drop rate, sky obstruction, outage seconds, GPS satellite count, and alignment offset. Supports multiple dishes.
- **ISP Health scoring for satellite WANs** - For any WAN set to the Satellite access technology, Starlink becomes the Physical Link source, scored on sky obstruction, dish-to-ground packet loss, and outage burden, with caps for thermal shutdown, tilt, water intrusion, and persistently low SNR. A slow-negotiated Ethernet link is surfaced as advice rather than counted against the ISP.
- **Set it up under Settings - Starlink Monitoring** - Add and manage dishes (host defaults to 192.168.100.1, port 9200) with a connection test. No credentials needed, since the dish's local API is unauthenticated. We deliberately leave latency and throughput out of this feature: the monitoring pipeline already measures RTT and WAN speed with better fidelity, so Starlink Stats tracks only what the dish uniquely reports.

### General

- **Show or hide hardware stat tabs per site** - The CM Stats, ONT Stats, Cellular Stats, and Starlink Stats tabs each get a "Show this tab in Monitoring" toggle in their Settings section. All stay visible by default; hiding one just drops it from the Monitoring nav for that site, so a site that only has a cable modem isn't carrying tabs it can't use. Switching to a site that hides your current tab lands you on the default tab instead of a stranded one.
- **Stat cards link only when there's something to view** - The Cable Modem Stats, ONT Stats, Cellular Stats, and Starlink Stats dashboard cards are whole-card links only when a device is actually configured. With nothing to show, the card keeps its own Configure button instead of bouncing you to an empty tab.
- **Cleaner jumps between Settings and Monitoring** - A link icon next to each hardware monitoring card title (Cable Modem, ONT, Cellular, Starlink) opens the matching tab, and ONT Device Monitoring now explains when an SFP ONT should be read off the gateway port via Set ONT on the SFP Stats tab instead.

### Monitoring Interfaces

- **Alias IP for duplicate management IPs** - Monitoring Interfaces can now poll a device through an alias IP, so two devices sharing the same management address on different WANs (for example an ONT and a Starlink dish both answering at 192.168.100.1) can both be monitored at once. Set an alias on one interface and the gateway translates for it (policy routing plus DNAT out that interface's own path), while the other device keeps the plain address and UniFi's own native dashboards stay untouched. Deploys are gated by subnet-overlap and mark/table ownership checks so it never collides with UniFi's own routing, and each interface holds a stable MAC across gateway reboots. Verified on real dual-WAN hardware.

## UniFi Console Connection

- **API key connections self-heal after a Network restart or upgrade** - While the UniFi Network application restarts, upgrades, or wedges, its proxy answers with 401/403 even though your API key is still valid. The client used to read that as a revoked key and permanently stop calling the console, so Wi-Fi Optimizer, Config Optimizer, Security Audit, Threat Intelligence, and SNMP detection all went dark until you re-saved the connection in Settings or restarted Network Optimizer. It now re-validates the key instead (throttled to one probe a minute, so a genuinely revoked key stays cheap) and recovers on its own within a minute of the console coming back.
- **Reverse-proxied consoles recover from gateway errors** - Connections through a reverse proxy now self-heal on 502, 503, and 504 the same way they already did on 401 and 403.
- **The default site auto-reconnects after a transient outage** - A brief blip no longer leaves the main site's console connection down until you touch it.

## Alerts & Schedule - Rules

- **UniFi Console connection alerts** - New `console.connection_failed` (Warning) and `console.connection_restored` (Info) event types, per site, armed only after a first successful connection so setup-time failures never alert. A 30-minute failure cooldown keeps a flapping console upgrade to a single alert.
- **On-Site Agent alerts** - New `agent.offline` (Warning) fires when an enrolled agent has been continuously offline for 3 minutes, paired with `agent.reconnected` (Info). Judged by the same live definition the UI uses, so routine agent redeploys and brief tunnel bounces stay silent, and single-site installs without an agent never see rules they can't use. Both sets deliver through your existing Notification Channels.

## Wi-Fi Optimizer

- **Wi-Fi-less gateways no longer show up as empty access points** - A UXG-Fiber (or any gateway without integrated Wi-Fi) could appear in the Wi-Fi Optimizer as an access point with zero clients and then trip a false "Significant Load Imbalance," because some firmware reports phantom radio entries for radio-less gateways. Gateway Wi-Fi capability is now decided by model against a curated list of the gateways that genuinely have Wi-Fi, so gateway-only hardware is treated correctly and real Wi-Fi gateways (including an Express uplinked as an AP) behave exactly as before.
- **No more channel moves onto a measurably-worse channel** - The recommender no longer moves an AP onto a channel its own radio measured as worse (a louder noise floor or more airtime) when the move buys no co-channel relief for your own APs. It only ever holds an AP in place, so it can't create new churn, and a move that genuinely unsticks a collision among your own APs still goes through.
- **Re-scan prompt when a stale scan is steering the advice** - When an AP's spectrum scan is 3+ days old and that aging reading is actually holding or deciding a channel while nearby networks no longer corroborate it, the channel recommendations now offer a Re-scan option. It stays quiet when a fresh scan wouldn't change the answer. Scan age now comes from the console's real scan timestamp, so staleness is accurate.

## Client Performance

- **Devices resolve when clients arrive as IPv4-mapped IPv6** - On a dual-stack setup, an IPv4 client can be accepted as the IPv4-mapped form `::ffff:10.x.x.x`, which never matched the console's plain-IPv4 client list. Where that happened, the page showed "Device Not Found" with a `::ffff:`-prefixed address, and stored speed-test results under the mapped address with the wrong LAN/WAN label and no device correlation. Client addresses are now normalized to plain IPv4 everywhere they're captured, including the on-site agent's whoami path, so those devices resolve, speed tests store the real IP with the correct label and attach to the right client's speed history, and a data migration cleans up existing `::ffff:` results for display. Genuine IPv6 clients are never altered.

## Fixes

- **Clearer agent alert names** - An agent that's simply named "agent" no longer shows a redundant quoted name in its alerts, and pasted console URLs in Settings - Monitoring are trimmed to the bare host.
- **Settings polish** - Form help text is a touch larger and more legible across the settings forms.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.0.2

More fixes and a couple of nice additions, mostly around Monitoring's Upstream path discovery. See [v2.0.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.0) for what's new in v2.0.

## Client Performance

- **Simplified view for VPN clients** - Tailscale, UniFi Teleport, and UniFi One-Click / S2S VPN clients now get their own dashboard: name, IP, both speed-test buttons, live results, speed map, and path traces.
- **Clearer "device not found" copy** - distinguishes "console unreachable" from "console fine, device just isn't listed yet," and shows the detected address.

## Monitoring

- **Right access ISP on silent first miles** - some fiber/PPPoE first miles don't announce themselves, which let Upstream path discovery crown the wrong provider (in one case a DNS resolver's edge). It now anchors on your gateway's WAN address, and those first-mile hops become monitorable targets.
- **"Did you switch internet providers?"** - when your access ISP actually changed, Upstream path discovery asks; confirm and it pauses the old targets and adopts the new path in one save.
- **Off-path transit networks get cleaned up** - when your ISP re-routes, targets for a transit network you no longer use are surfaced for pausing instead of dragging down ISP Health. Nothing is deleted.
- **First-mile device picks the real WAN gateway** - on a shared WAN segment it no longer reads the device from an unrelated same-subnet neighbor.
- **Flaky monitoring targets advisory clears on recovery** - a flagged target drops off once its monitoring is clean again (about half an hour for a target that was fully down) instead of nagging for up to two days.
- **Flaky monitoring targets advisory on ISP Health** - the advisory now also appears on the ISP Health tab where the score lives, not just Live View.

## LAN Speed Test

- **Speed map auto-fit** - a new result or a time-range change brings the visible results back into view, unless you've manually panned or zoomed. Applies to the Client Performance speed map too.

## Multi-Site

- **Current site opens its dashboard** - clicking the site you're already on now opens it instead of doing nothing. Ctrl/cmd/shift/middle-click still opens a new tab.
- **Cold managed-site connection** - shows the device picker right away and auto-loads once the on-site agent's tunnel comes up, instead of stranding you until a manual refresh.
- **Cleaner logs on agent sites** - ONT, cable modem, and cellular modem poll logs name the configured device host instead of the internal tunnel loopback; agent version labels drop the `+build` suffix.

## Fixes

- **Break out of a wedged reconnect spinner** - if "Reconnecting..." gets stuck and never clears, the app now probes the server and reloads once it answers.
- **Settings polish** - darker row hover so rows read differently from buttons, dark chrome on native form controls, and the site-name field focuses when you click edit.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.0.1

More multi-site fixes and hardening. See the [v2.0.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.0) for the multi-site launch and the rest of the feature set.

**Multi-Site Agent update:** this release updates the On-Site Agent - update it on each external site (re-run the agent install script, or use the in-app update prompt). One-time for this release, not every release.

## Multi-Site

- **Per-tab site context** - each browser tab pins its own site via a `?site=` URL, so you can keep different sites open in different tabs at once.
- **Alert "View" links open the site the alert came from** (including the main site), pinning only that tab instead of the browser-wide default.
- **Site name shown next to the Dashboard header** when multi-site is enabled.

### On-Site Agent

**Monitoring**

- **External sites keep collecting through tunnel and WAN outages.** The agent buffers probe and SNMP data while the tunnel is down and replays it on reconnect, with end-to-end acks so nothing is silently lost. Charts backfill the gap automatically.
- **Alerts aren't silently suppressed by agent clock skew** - if an external site's agent host clock is off, its samples could look too old and quietly skip alerting; that's now surfaced instead of silent.

**Console & SSH Proxy**

- **Switching to an offline external site is instant, not a hang** - a dead tunnel is detected fast and the site shows a "waiting for the site's agent" banner instead of freezing.
- **The Ignore-SSL-errors setting is shown as forced-on** for agent-connected consoles (it can't apply through the tunnel), instead of a toggle that does nothing.
- **Agent-owned dial policy** - the proxy only dials site-local addresses by default, with an optional `proxyAllowedCidrs` pin and an agent-side dial audit log.

## Monitoring

### ISP Health

- **Path-shift detection accepts noisy transition windows** - a step whose transition median dips just outside the band is no longer discarded.

### Network Performance

- **Flaky LAN target advisory** - a dismissible hint on LAN latency charts when a non-gateway/non-AP device shows loss that's usually a measurement artifact (roaming, ping deprioritization), linking to its target row. Gateways and APs excluded.

## Fixes

- **Mobile scroll no longer locks up after backgrounding,** and the top bar's hide/reveal is smoother.
- **Returning to the app on mobile keeps your place** - a backgrounded app used to go back to the homepage/dashboard when resuming, now it correctly returns to where you left off
- **Dismissed "install as an app" and channel-analysis banners stay dismissed** across site switches.
- **Live WAN chart no longer clips hover tooltips** at its edges.
- **2D Flow Map** fits devices tighter on the canvas instead of behind the scrubber bar.
- **ONT external refresh button** disables with a spinner while polling, preventing double-taps.
- **Per-device SSH:** setting a key path clears any stored password; a blank password on edit means "keep," not "clear."

## Installation

On a beta build? See "Switching from a beta build" in the [v2.0.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.0) to get back on the stable track.

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 2.0.0-beta.8

**Preview (beta) build of Network Optimizer 2.0 (with new Multi-Site support) for testers.** Pin a beta tag below - `:latest` stays on stable 1.x. Feedback welcome.

Beta.7 plus the below. Already on beta.5 or later? No agent update needed, nothing has changed on the agent since beta.5. Coming from an earlier beta, update your site agents as beta.5 described.

## Site Licensing

2.0 introduces license keys. The short version: personal, non-commercial use on up to 3 sites stays exactly as it is - free, no key, no account, and the app never phones home. That is most of you, and that is by design.

- **License keys** - Commercial use takes a license key (at any site count), and so does going past 3 sites. Keys go in under Settings > Application > Licensing; they stack, cover a set number of sites, and come in perpetual and term flavors, with per-site coverage assignment and status on the Sites page. No accounts, ever - just keys.
- **Grace, not cliffs** - An expired key gives its sites a 10-day grace period with a countdown banner before anything is restricted. Restriction only stops new operations and stats collection; all historic data stays viewable, and entering a new key restores everything within seconds.
- **Built for self-hosters** - Entitlements are signature-verified and cached locally, so a license server outage can never disable your sites. Perpetual keys confirm once about a month after activation and then never phone home again.
- **Firewall note** - Activating or renewing a key makes an outbound HTTPS request to `licensing.ozarkconnect.net`; strict egress rules need 443 allowed to that hostname. Free-tier installs never make this connection.

## WAN Speed Test

- **ISP Health score in the header** - Your ISP Health score now shows right where you run tests, auto-refreshing as results land.
- **Smarter sparse-data scoring** - ISP Health tops up to 4 WAN speed samples from before its window, so a quiet couple of days does not blank the throughput factor.
- **No empty score flash on managed sites** - ISP Health and the header tile wait for the site's UniFi Console connection before computing.

## Monitoring

- **Live View and LAN flow map self-heal** - Both now recover on their own when a site's console connects after the page loads, instead of staying empty until a refresh.

## Fixes

- **Small fixes** - Speed results with no direction show a dash instead of a blank, and the mobile nav logout is icon-only so it fits the bar.

New to the 2.0 beta? See the [beta.5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.0-beta.5) for the Multi-Site overview.

## Installation

**Windows**: Download the MSI installer below

**Docker**: new for beta.8 - a rolling `:beta` tag. Set it once and every future beta is just a pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:beta
image: ghcr.io/ozark-connect/speedtest:beta
```
```bash
docker compose pull && docker compose up -d
```
Prefer to hold a specific build? Pin `2.0.0-beta.8` instead.

**Proxmox** - new install? Run the standard installer first, then pin the beta below:
```bash
bash -c "$(wget -qLO - https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```
Upgrade (new and existing installs). Beta upgrades migrate your database and can't roll back to stable 1.x, so snapshot the LXC first. This pins the rolling `:beta` tag, so future betas are just a pull:
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && cp -n data/network_optimizer.db data/network_optimizer.db.pre-beta8 2>/dev/null; sed -i -E 's#(network-optimizer|speedtest):(latest|beta|2\.0\.0-beta\.[0-9]+)#\1:beta#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.8 && ./scripts/install-macos-native.sh
```

## 2.0.0-beta.7

**Preview (beta) build of Network Optimizer 2.0 (with new Multi-Site support) for testers.** Pin the tag below - `:latest` stays on stable 1.x. Feedback welcome.

Beta.6 plus the below. Already on beta.6? No agent update needed, nothing changed on the agent. Coming from an earlier beta, update your site agents as beta.5 described.

## Wi-Fi Channel Optimizer

- **Soaking APs hold their channel** - A soaking AP keeps its channel for the full soak window, so toggling DFS no longer bumps it mid-measurement.
- **Others avoid a soaking channel** - The optimizer keeps other APs off a channel a soaking AP is holding, and tags mesh children of a soaking leader.
- **Band-aware escape from a bad channel** - A soaking AP can leave a genuinely congested channel early, at per-band airtime thresholds (2.4 GHz 60%, 5 GHz 50%, 6 GHz 45%) instead of a flat 70%.

## Multi-Site

- **External sites need a live agent to probe** - Upstream Discovery and adding Latency Targets require a connected on-site agent; default internet targets seed disabled and auto-enable on first agent deploy.
- **Clearer WAN gateway test status** - When Gateway (Direct) can't run, the reason shows below the option (not just a badge) and links to the right Settings page.
- **LAN Speed Test respects managed sites** - No agent locks out the tests with a setup pointer, and the server iperf3 version badge is hidden (the test runs on the agent).
- **Per-site schedule reminder** - On managed sites the schedule banner notes that schedules are per site.

## Fixes since beta.6

- **Clearer agent-offline wording** - Speed Test, Monitoring Tools, and WAN Steering say tests "can resume when the agent reconnects" rather than implying they auto-run.
- **LAN Speed Test polish on managed sites** - The device list now populates on its own when the agent reconnects (no manual Refresh), no SSH-warning flash on load, connection and setup warnings stay readable while the section is locked, and it degrades gracefully if the gateway status can't be read.

New to the 2.0 beta? See the [beta.5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.0-beta.5) for the Multi-Site overview.

## Installation

**Windows**: Download the MSI installer below

**Docker**: pin the beta tags in `docker-compose.yml` (since `:latest` stays on stable), then pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:2.0.0-beta.7
image: ghcr.io/ozark-connect/speedtest:2.0.0-beta.7
```
```bash
docker compose pull && docker compose up -d
```

**Proxmox** - new install? Run the standard installer first, then pin the beta below:
```bash
bash -c "$(wget -qLO - https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```
Upgrade (new and existing). Beta upgrades migrate your database and can't roll back to stable 1.x, so snapshot the LXC first:
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && cp -n data/network_optimizer.db data/network_optimizer.db.pre-beta7 2>/dev/null; sed -i -E 's#(network-optimizer|speedtest):(latest|2\.0\.0-beta\.[0-9]+)#\1:2.0.0-beta.7#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.7 && ./scripts/install-macos-native.sh
```

## 2.0.0-beta.6

**Preview (beta) build of Network Optimizer 2.0 (with new Multi-Site support) for testers.** Pin the tag below - `:latest` stays on stable 1.x. Feedback welcome.

Beta.5 plus the below. Already on beta.5? No agent update needed, nothing changed on the agent. Coming from an earlier beta, update your site agents as beta.5 described.

## New in this beta

- **Transit route changes don't count against your access line** - When a transit or backbone network on your path goes fully unreachable for more than a few minutes, that's a routing (BGP) change, not your access line dropping packets. ISP Health now carves that window out of your access-layer Packet Loss and shows it as a path change on the timeline and RTT chart. The network's own health still reflects it; brief flaps and lossy-but-reachable transit still count as loss.
- **"That was me" on outages** - Mark your own maintenance (pulled the coax to add a splitter, unplugged a fiber to clean the connector, swapped gear) so it doesn't count against your ISP Health score. On each outage and its finding, with undo. Remembered per site.

## Also improved

- **Pull to refresh on ISP Health** - Pull down on the tab to recompute the scorecard instead of reloading the page.

## Fixes since beta.5

- **Mobile top bar** - Scrolling up reliably reveals it and keeps it visible.
- **Mobile site switcher** - No longer goes tap-dead after the top bar auto-hides.
- **ISP Health findings on mobile** - Cleaned up cramped, mislaid cards on narrow screens.

New to the 2.0 beta? See the [beta.5 notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v2.0.0-beta.5) for the Multi-Site overview.

## Installation

**Windows**: Download the MSI installer below

**Docker**: pin the beta tags in `docker-compose.yml` (since `:latest` stays on stable), then pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:2.0.0-beta.6
image: ghcr.io/ozark-connect/speedtest:2.0.0-beta.6
```
```bash
docker compose pull && docker compose up -d
```

**Proxmox** - new install? Run the standard installer first, then pin the beta below:
```bash
bash -c "$(wget -qLO - https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```
Upgrade (new and existing). Beta upgrades migrate your database and can't roll back to stable 1.x, so snapshot the LXC first:
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && cp -n data/network_optimizer.db data/network_optimizer.db.pre-beta6 2>/dev/null; sed -i -E 's#(network-optimizer|speedtest):(latest|2\.0\.0-beta\.[0-9]+)#\1:2.0.0-beta.6#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.6 && ./scripts/install-macos-native.sh
```

## 2.0.0-beta.5

**This is a preview (beta) build of Network Optimizer 2.0 for testers.** Pin the tag below - do not use `:latest`, which stays on stable 1.x. The headline is Multi-Site, and there's plenty here for single-site users too. Feedback very welcome.

This build is beta.4 plus the changes below.

## Update your on-site agents with this release

This beta updates the agent's speed test web server with a new identity endpoint that Client Performance uses to recognize devices at remote sites, so update each site's agent alongside the server: the agent list flags outdated agents and shows the upgrade one-liner right next to the flag (or `docker compose pull && docker compose up -d` for Docker agents). This churn is a beta thing - after 2.0 ships, agent updates will be rare, and a built-in update system is planned.

## New in this beta

- **Client Performance works for devices at managed sites** - Opening Client Performance on a remote site used to dead-end at "Device Not Found", since the central server only ever sees the site's public IP. The page now asks the on-site agent who you are and lands straight on your device with full features (live signal, walk-test mapping, speed tests). If the agent can't answer (offline, or your browser hasn't trusted its certificate), you get a device picker instead, remembered per browser.
- **Telekom Glasfaser-Modem 2 ONT support** - Optical stats (TX/RX power, errors, uptime) for Telekom Germany's Glasfaser-Modem 2 in ONT Device Monitoring, verified on real hardware. Contributed by @Optic00 (#962) - thank you!
- **HTTPS retrofit for existing Proxmox installs** - New installs have offered automatic HTTPS (Traefik + Let's Encrypt) for a while; existing containers had no way to add it later. Run this on the Proxmox host and follow the prompts (needs a Cloudflare DNS API token):
```bash
bash -c "$(wget -qLO - https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/v2.0.0-beta.5/scripts/proxmox/add-https.sh)"
```

## Fixes since beta.4

- **Agent-run WAN speed test traces** - The path trace for a WAN test run at a remote site's agent either failed ("could not determine server position") or traced to a random device. It now traces from the agent through the site's own gateway and WAN, like the server test does at the main site.
- **ISP Health: outage break attribution rebuilt** - "Break upstream of X" could name a target that isn't on the traced path at all, an internet endpoint (everything is upstream of a destination), or a clean sibling transit branch while the loss sat elsewhere. Attribution now only anchors on trace-mapped path hops with everything nearer verified clean, names the lossy network's ASN when no clean boundary exists, and says "Path-wide" when the loss picture has no single culprit.
- **ISP Health: brief total outages no longer read "Partial loss"** - A short sharp outage that straddled detection bucket edges landed in the partial-loss pass and undersold itself. When the loss hit the blackout threshold on essentially every monitored hop, the event now reads "Total loss / Path-wide total loss".
- **ISP Health: coalesced outages read whole-WAN correctly** - An outage window padded by gap-bridging could dilute every hop's dark time below the attribution threshold, so an everything-went-dark event claimed a break "upstream of" the deepest hop. Darkness is now measured against the outage's own dark span, immune to padding.
- **Agent WAN test progress text** - The status line under the progress bar during an agent-run WAN test just repeated the progress bar's own label, so it's gone. The result summary still appears when the test completes.

## What's New in 2.0

- **Multi-Site** - Manage multiple networks from one Network Optimizer. Each site is fully isolated: its own database, monitoring, speed tests, alerts, threat intelligence, and UniFi Console connection. Turn it on under **Settings > Multi-Site**.
- **Agent-backed remote sites** - Add a site on another network by running a lightweight on-site agent that tunnels back to your main instance. Gateway/device SSH, modem and ONT status, WAN and LAN speed tests, SNMP and custom OID polling, path analysis, and Network Tools probes all work - no VPN, no port forwarding. A guided wizard handles enrollment.
- **Per-site everything** - Monitoring, ISP Health, alerts and digests, threat intelligence, path analysis, and InfluxDB buckets are all scoped per site.

## Also improved for everyone (single-site too)

- **Settings reorganized into tabs** - Connection, Monitoring, Speed Tests, Security & Alerts, Application, Multi-Site.
- **Network Tools** - TCP ping does a real TCP connect from gateway and device vantages; friendlier vantage labels.
- **WAN Speed Test** - The gateway (direct) test raises completion and degradation alerts.

## Trying this preview

Pin the beta tag - do not use `:latest`, which stays on stable 1.x. When 2.0 ships for real, switch back to `:latest` to rejoin the stable track. Multi-site is off by default, so your single-site experience is unchanged until you enable it.

## Installation

**Windows**: Download the MSI installer below

**Docker**: edit your `docker-compose.yml` to pin the beta tags (since `:latest` stays on stable), then pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:2.0.0-beta.5
image: ghcr.io/ozark-connect/speedtest:2.0.0-beta.5
```
```bash
docker compose pull && docker compose up -d
```

**Proxmox** - new install? Run the standard installer first (creates the LXC on stable, with optional automatic HTTPS), then pin the beta with the one-liner below:
```bash
bash -c "$(wget -qLO - https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```
Upgrade to the beta (new and existing installs - best-effort backs up the database, rewrites the compose tags, then pulls). Beta upgrades migrate your database and can't be rolled back to stable 1.x, so existing installs should snapshot the LXC first:
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && cp -n data/network_optimizer.db data/network_optimizer.db.pre-beta5 2>/dev/null; sed -i -E 's#(network-optimizer|speedtest):(latest|2\.0\.0-beta\.[0-9]+)#\1:2.0.0-beta.5#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.5 && ./scripts/install-macos-native.sh
```

When 2.0 ships for real, switch back to the stable track: Docker/Proxmox rewrite the image tags back to `:latest`; macOS `git checkout main && git pull && ./scripts/install-macos-native.sh`.

## 2.0.0-beta.4

**This is a preview (beta) build of Network Optimizer 2.0 for testers.** Pin the tag below - do not use `:latest`, which stays on stable 1.x. The headline is Multi-Site, and there's plenty here for single-site users too. Feedback very welcome.

This build is beta.3 plus the fixes below.

## Update your on-site agents with this release

This beta fixes agent-side bugs, so update each site's agent alongside the server: the agent list flags outdated agents and now shows the upgrade one-liner right next to the flag (or `docker compose pull && docker compose up -d` for Docker agents). This churn is a beta thing - after 2.0 ships, agent updates will be rare, and a built-in update system is planned.

## Fixes since beta.3

- **Agents now survive extended server downtime** - If the central server's host was powered off long enough (think hardware maintenance), agents stopped retrying entirely and sat "running" but disconnected until manually restarted: a timed-out heartbeat was mistaken for a shutdown signal. Agents now keep retrying every ~30 seconds for as long as the outage lasts and reconnect promptly when the server comes back.
- **False packet loss when an agent restarts** - Stopping or updating an on-site agent killed its in-flight pings, and the agent reported them as real packet loss before shutting down - planting a loss spike on the site at every agent update. The agent now shuts down cleanly and discards in-flight probes; stops are also instant instead of hanging for 90 seconds.
- **Upgrade one-liner in the UI** - The "Update agent" flag in Settings > Multi-Site now shows the copyable upgrade command (enrollment is preserved; only the binaries update).
- **Smarter transit hop selection in Upstream Discovery** - When a transit network appears twice in your path (ingress near you, egress on the far side), discovery now auto-selects the lowest-latency reachable hop in each run instead of just the first hop it saw - so ISP Health can tell which end of a transit network is misbehaving.
- **ISP Health speed test load failures are now logged** - If ISP Health can't read your WAN speed test history (for example database contention right after a restart), the Speed vs Plan card could claim "no recent tests" until the next recompute even though tests exist. The failure now logs a warning so it's diagnosable; a fuller fix distinguishing "couldn't read" from "none exist" is planned.

## What's New in 2.0

- **Multi-Site** - Manage multiple networks from one Network Optimizer. Each site is fully isolated: its own database, monitoring, speed tests, alerts, threat intelligence, and UniFi Console connection. Turn it on under **Settings > Multi-Site**.
- **Agent-backed remote sites** - Add a site on another network by running a lightweight on-site agent that tunnels back to your main instance. Gateway/device SSH, modem and ONT status, WAN and LAN speed tests, SNMP and custom OID polling, path analysis, and Network Tools probes all work - no VPN, no port forwarding. A guided wizard handles enrollment.
- **Per-site everything** - Monitoring, ISP Health, alerts and digests, threat intelligence, path analysis, and InfluxDB buckets are all scoped per site.

## Also improved for everyone (single-site too)

- **Settings reorganized into tabs** - Connection, Monitoring, Speed Tests, Security & Alerts, Application, Multi-Site.
- **Network Tools** - TCP ping does a real TCP connect from gateway and device vantages; friendlier vantage labels.
- **WAN Speed Test** - The gateway (direct) test raises completion and degradation alerts.

## Trying this preview

Pin the beta tag - do not use `:latest`, which stays on stable 1.x. When 2.0 ships for real, switch back to `:latest` to rejoin the stable track. Multi-site is off by default, so your single-site experience is unchanged until you enable it.

## Installation

**Windows**: Download the MSI installer below

**Docker**: edit your `docker-compose.yml` to pin the beta tags (since `:latest` stays on stable), then pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:2.0.0-beta.4
image: ghcr.io/ozark-connect/speedtest:2.0.0-beta.4
```
```bash
docker compose pull && docker compose up -d
```

**Proxmox** (upgrade an existing LXC install - best-effort backs up the database, rewrites the compose tags, then pulls). Beta upgrades migrate your database and can't be rolled back to stable 1.x, so snapshot the LXC first:
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && cp -n data/network_optimizer.db data/network_optimizer.db.pre-beta4 2>/dev/null; sed -i -E 's#(network-optimizer|speedtest):(latest|2\.0\.0-beta\.[0-9]+)#\1:2.0.0-beta.4#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.4 && ./scripts/install-macos-native.sh
```

When 2.0 ships for real, switch back to the stable track: Docker/Proxmox rewrite the image tags back to `:latest`; macOS `git checkout main && git pull && ./scripts/install-macos-native.sh`.

## 2.0.0-beta.3

**This is a preview (beta) build of Network Optimizer 2.0 for testers.** Pin the tag below - do not use `:latest`, which stays on stable 1.x. The headline is Multi-Site, and there's plenty here for single-site users too. Feedback very welcome.

This build is beta.2 plus the fixes below.

## Update your on-site agents with this release

This beta changes the agent tunnel contract, so update each site's agent alongside the server: re-run the install one-liner from **Settings > Multi-Site > (site) > Agents**, or `docker compose pull && docker compose up -d` for Docker agents. The agent list now flags agents running an older release. This churn is a beta thing - after 2.0 ships, agent updates will be rare, and a built-in update system is planned.

## Fixes since beta.2

- **Port Statistics "Client" column on managed sites** - The agent never relayed the SNMP interface index needed to correlate switch ports, leaving the column empty. Fixed.
- **Phantom gateway ports** - Virtual interfaces could claim real port numbers and names, showing duplicate port rows on gateways. Fixed, and old bad rows heal themselves after upgrading.
- **Client column in playback** - Scrubbing Port Statistics back in time now shows which client was on which port. History from before this release has no port data, so it fills from upgrade time.
- **UI freeze switching to a site whose agent is down** - Console calls now fail fast into the "waiting for the agent" state instead of hanging pages for a minute-plus, and reconnect the moment the agent returns.
- **Monitoring charts after a console outage** - Charts on the Monitoring page stayed blank once the console (re)connected until you switched tabs. They now load on their own.
- **Optical (SFP / ONT) tables blank after a restart** - The live readings grid now warms itself from recorded data at startup instead of waiting minutes for the next polling cycle.
- **Site status indicators disagreed** - The site picker, All Sites page, and Multi-Site settings each had their own stale idea of agent status. All now share one live, tunnel-driven definition.
- **WAN speed tests on agentless managed sites** - The test buttons and links now explain the site's agent is required instead of silently measuring or recording against the wrong network.
- **2D LAN map fullscreen** - Fixed fullscreen not expanding the 2D topology map.
- **Monitoring chart polish** - Tooltips on the RTT, Network Performance, and Device Health charts sort by value to match the line order and no longer clip; compacter filter badges and spacing tweaks throughout.
- **Monitoring deep links before setup** - Now land on Setup instead of an empty page.

## What's New in 2.0

- **Multi-Site** - Manage multiple networks from one Network Optimizer. Each site is fully isolated: its own database, monitoring, speed tests, alerts, threat intelligence, and UniFi Console connection. Turn it on under **Settings > Multi-Site**.
- **Agent-backed remote sites** - Add a site on another network by running a lightweight on-site agent that tunnels back to your main instance. Gateway/device SSH, modem and ONT status, WAN and LAN speed tests, SNMP and custom OID polling, path analysis, and Network Tools probes all work - no VPN, no port forwarding. A guided wizard handles enrollment.
- **Per-site everything** - Monitoring, ISP Health, alerts and digests, threat intelligence, path analysis, and InfluxDB buckets are all scoped per site.

## Also improved for everyone (single-site too)

- **Settings reorganized into tabs** - Connection, Monitoring, Speed Tests, Security & Alerts, Application, Multi-Site.
- **Network Tools** - TCP ping does a real TCP connect from gateway and device vantages; friendlier vantage labels.
- **WAN Speed Test** - The gateway (direct) test raises completion and degradation alerts.

## WAN speed tests on managed sites

- **Start from the site's agent** - The WAN Speed Test page on an agent-backed site links through the on-site agent (`https://<agent>:3000/wan/`), which forwards to your external test server. Results land in the right site, attributed to the client device's LAN IP - no site parameter in any URL. Picking a non-default server routes through `/wan/<server-id>/` automatically.

## Agent improvements

- **Update callout** - Settings > Multi-Site > Configuration > Agents flags agents running an older release.
- **Plain-HTTP opt-out** - Set `AGENT_SPEEDTEST_TLS=0` to serve the agent's LAN speed test over HTTP instead of self-signed TLS (for sites behind their own reverse proxy). LAN tests only - the WAN post-back needs HTTPS. Details in the agent README.
- **Clearer speed test override** - The per-site override field shows the auto-detected agent address as its placeholder, with a gear-icon shortcut from the speed test banner. SFP module codes show their vendor on hover.

## Windows (MSI)

- **Agent tunnel out of the box** - The bundled Traefik config now routes the multi-site agent tunnel, so remote agents can enroll against a Windows-hosted server without manual reverse-proxy work.

## Trying this preview

Pin the beta tag - do not use `:latest`, which stays on stable 1.x. When 2.0 ships for real, switch back to `:latest` to rejoin the stable track. Multi-site is off by default, so your single-site experience is unchanged until you enable it.

## Installation

**Windows**: Download the MSI installer below

**Docker**: edit your `docker-compose.yml` to pin the beta tags (since `:latest` stays on stable), then pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:2.0.0-beta.3
image: ghcr.io/ozark-connect/speedtest:2.0.0-beta.3
```
```bash
docker compose pull && docker compose up -d
```

**Proxmox** (upgrade an existing LXC install - best-effort backs up the database, rewrites the compose tags, then pulls). Beta upgrades migrate your database and can't be rolled back to stable 1.x, so snapshot the LXC first:
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && cp -n data/network_optimizer.db data/network_optimizer.db.pre-beta3 2>/dev/null; sed -i -E 's#(network-optimizer|speedtest):(latest|2\.0\.0-beta\.[0-9]+)#\1:2.0.0-beta.3#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.3 && ./scripts/install-macos-native.sh
```

When 2.0 ships for real, switch back to the stable track: Docker/Proxmox rewrite the image tags back to `:latest`; macOS `git checkout main && git pull && ./scripts/install-macos-native.sh`.

## 2.0.0-beta.2

**This is a preview (beta) build of Network Optimizer 2.0 for testers.** Pin the tag below - do not use `:latest`, which stays on stable 1.x. The headline is Multi-Site, and there's plenty here for single-site users too. Feedback very welcome.

This build is beta.1 plus the fixes below.

## Fixes since beta.1

- **Alerts now name their site** - Notifications from a managed (agent-backed) site were indistinguishable from your main site: no site name, and the "View" link ignored the site. Delivered alerts now carry the site name and a link that takes you straight to that site.
- **Roaming failures rated by success rate** - The roaming-failures health issue flagged any AP pair with a single failed roam and escalated on the raw count, so busy links looked broken. It now fires only when the roam success rate drops below 95% (critical below 90%).
- **Site switcher lands on the dashboard** - Switching sites via the nav bar site picker while on the All Sites overview now takes you to the new site's dashboard instead of reloading the All Sites list, and nav-ing to a site from an alert link no longer gets you stuck on the linked site.
- **Fixed a reconnect crash loop** - A console reconnect could throw a dispatcher error that crash-looped the app on several pages (Wi-Fi, Dashboard, Adaptive SQM, Monitoring). Reconnects now refresh cleanly.

## What's New

- **Multi-Site** - Manage multiple networks from one Network Optimizer. Each site is fully isolated: its own database, monitoring, speed tests, alerts, threat intelligence, and UniFi Console connection. Turn it on under **Settings > Multi-Site**.
- **Agent-backed remote sites** - Add a site on a different network by running a lightweight on-site agent that tunnels back to your main instance. Once connected, that remote site's gateway and device SSH, cable modem / ONT status, WAN and LAN speed tests, SNMP and custom OID polling, path analysis, and Network Tools probes all work - no VPN, no port forwarding. A guided wizard walks you through enrollment.
- **Per-site everything** - Monitoring, ISP Health, alerts and digests, threat intelligence, path analysis, and InfluxDB buckets are all scoped per site, so one site's data never bleeds into another.

## Also improved for everyone (single-site too)

- **Settings reorganized into tabs** - Connection, Monitoring, Speed Tests, Security & Alerts, Application, and Multi-Site.
- **Network Tools** - TCP ping now does a real TCP connect to the port (instead of silently falling back to ICMP) from gateway and device vantages; friendlier vantage labels; ping limited to the modes that make sense.
- **WAN Speed Test** - The gateway (direct) test now raises completion and degradation alerts, with a smoother progress animation.
- **Polish** - MaxMind GeoIP gets its own Settings card; the pre-setup ISP Health tile links to Upstream Discovery.

## Trying this preview

Pin the beta tag - do not use `:latest`, which stays on stable 1.x. When 2.0 ships for real, switch your image back to `:latest` to rejoin the stable track. Multi-site is off by default, so your single-site experience is unchanged until you enable it.

## Installation

**Windows**: Download the MSI installer below

**Docker**: edit your `docker-compose.yml` to pin the beta tags (since `:latest` stays on stable), then pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:2.0.0-beta.2
image: ghcr.io/ozark-connect/speedtest:2.0.0-beta.2
```
```bash
docker compose pull && docker compose up -d
```

**Proxmox** (upgrade an existing LXC install to the beta - rewrites the compose tags, then pulls):
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && sed -i -E 's#(network-optimizer|speedtest):latest#\1:2.0.0-beta.2#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.2 && ./scripts/install-macos-native.sh
```

When 2.0 ships for real, switch back to the stable track: Docker/Proxmox rewrite the image tags back to `:latest`; macOS `git checkout main && git pull && ./scripts/install-macos-native.sh`.

## 2.0.0-beta.1

**This is a preview (beta) build of Network Optimizer 2.0 for testers.** Pin the tag below - do not use `:latest`, which stays on stable 1.x. The headline is Multi-Site, and there's plenty here for single-site users too. Feedback very welcome.

## What's New

- **Multi-Site** - Manage multiple networks from one Network Optimizer. Each site is fully isolated: its own database, monitoring, speed tests, alerts, threat intelligence, and UniFi Console connection. Turn it on under **Settings > Multi-Site**.
- **Agent-backed remote sites** - Add a site on a different network by running a lightweight on-site agent that tunnels back to your main instance. Once connected, that remote site's gateway and device SSH, cable modem / ONT status, WAN and LAN speed tests, SNMP and custom OID polling, path analysis, and Network Tools probes all work - no VPN, no port forwarding. A guided wizard walks you through enrollment.
- **Per-site everything** - Monitoring, ISP Health, alerts and digests, threat intelligence, path analysis, and InfluxDB buckets are all scoped per site, so one site's data never bleeds into another.

## Also improved for everyone (single-site too)

- **Settings reorganized into tabs** - Connection, Monitoring, Speed Tests, Security & Alerts, Application, and Multi-Site.
- **Network Tools** - TCP ping now does a real TCP connect to the port (instead of silently falling back to ICMP) from gateway and device vantages; friendlier vantage labels; ping limited to the modes that make sense.
- **WAN Speed Test** - The gateway (direct) test now raises completion and degradation alerts, with a smoother progress animation.
- **Polish** - MaxMind GeoIP gets its own Settings card; the pre-setup ISP Health tile links to Upstream Discovery.

## Trying this preview

Pin the beta tag - do not use `:latest`, which stays on stable 1.x. When 2.0 ships for real, switch your image back to `:latest` to rejoin the stable track. Multi-site is off by default, so your single-site experience is unchanged until you enable it.

## Installation

**Windows**: Download the MSI installer below

**Docker**: edit your `docker-compose.yml` to pin the beta tags (since `:latest` stays on stable), then pull:
```yaml
image: ghcr.io/ozark-connect/network-optimizer:2.0.0-beta.1
image: ghcr.io/ozark-connect/speedtest:2.0.0-beta.1
```
```bash
docker compose pull && docker compose up -d
```

**Proxmox** (upgrade an existing LXC install to the beta - rewrites the compose tags, then pulls):
```bash
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && sed -i -E 's#(network-optimizer|speedtest):latest#\1:2.0.0-beta.1#' docker-compose.yml && docker compose pull && docker compose up -d"
```

**macOS** (native):
```bash
cd NetworkOptimizer && git fetch --tags && git checkout v2.0.0-beta.1 && ./scripts/install-macos-native.sh
```

When 2.0 ships for real, switch back to the stable track: Docker/Proxmox rewrite the image tags back to `:latest`; macOS `git checkout main && git pull && ./scripts/install-macos-native.sh`.

## 1.24.2

More refinements to ISP Health and the Wi-Fi Channel Optimizer. See [v1.24.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.24.0) for what's new in v1.24.0+.

## Monitoring: ISP Health

- **Optical readings survive a transient glitch** - The Physical Link score reads a fiber ONT's optical power (GPON and XGS-PON), where a single bad reading could briefly ding a healthy link. It now grades receive and transmit power over the whole window instead of one sample, and compensates receive power for temperature (an optic reads a little lower when it runs cool, higher when warm). A brief thermal swing no longer looks like a signal drop, but a genuine dip still gets flagged.
- **Brief WAN load is recognized as load** - A congestion event that lined up with a short download or a quick speed test was being reported as external congestion instead of "under heavy WAN load." Short bursts of local saturation are now recognized, so they get labeled correctly. Sustained events are unchanged.
- **Congestion rows show the real latency rise** - A congestion row could show a near-zero latency/jitter change that didn't match what actually happened. Rows now use the affected hop's own numbers, so you see its real rise. Display only; scoring is unchanged.
- **Outages split by a monitoring gap are stitched together** - An outage with a gap in the middle of monitoring could show up as two separate events. They now merge into the single outage they really were.

## Wi-Fi Channel Optimizer

- **The optimizer now has a memory** - Channel Recommendations learn from the channels you've actually run and the neighbors it has actually seen, instead of judging every candidate on a single live snapshot. Each channel's real-world performance (utilization, interference, TX retries) is recorded per radio and kept for months, well past the UniFi Console's short retention, with older evidence aging out. Remembered neighbors are weighted by how consistently they show up, so a one-off guest hotspot can't pile up into load a channel never carried. Works on all bands but bites hardest on noisy 2.4 GHz, where a single scan could otherwise talk the optimizer into a confident but pointless swap.
- **No ping-ponging after a channel change** - Once a radio moves, the channel it just left is held out of recommendations for a 16-hour soak, long enough for a real evening peak to prove out the new channel. If the new channel turns out genuinely catastrophic (70%+ of airtime from other networks), the soak lifts so a bad move can be corrected. A "Soaking" badge shows which APs are in their soak window and until when.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.24.1

Expanding the timeline history to 90 days, locking down noisy 2.4 GHz channel churn, and rolling out massive performance and timeout fixes for ISP Health on lower-power hardware. See [v1.24.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.24.0) for what's new in v1.24.0+.

## What's New

* **Extended Live View timeline history** - Unlocked the scrubber from its 24-hour limit. You can now select presets up to 30 days and Max (the 90-day retention cap), using a server-side cache so younger installs cleanly clamp to their actual data duration.
* **Smarter 2.4 GHz optimization** - Raised the bar for channel moves on the crowded 2.4 GHz band. The optimizer now requires an 8% whole-site score improvement (up from 3%) before recommending a change, stopping zero-sum channel churn.
* **Adaptive ISP Health fallback** - Low-power boxes and spinning disks no longer hang on heavy computations. The engine now automatically scales back the evaluation window ($48\text{h} \to 24\text{h} \to 16\text{h}$) if a step exceeds the time budget.

## Wi-Fi Optimizer

* **Surfaced scan permission errors** - Read-only accounts no longer fail silently or loop through re-authentication. The UI now catches the 403 error immediately and prompts you to grant the account the Network: Site Admin role.
* **Streamlined scan button and UI** - Condensed the wordy scan banner into a single line, moving details to a tooltip. The scan button now stretches full-width on mobile and shows live per-band progress (e.g., "Scanning… 2/3 bands").
* **Updated connection guidance** - Changed the setup instructions in Settings to recommend Network: Site Admin, adding a note that View Only covers everything except on-demand RF scans.

## Monitoring

### ISP Health

* **5x faster computations** - Optimized in-memory hot paths to prevent timeouts on 30-day windows. The engine now precomputes indexes, sorts series exactly once instead of 4 to 5 times, and skips per-bucket object allocations. Output remains bit-identical.
* **Adaptive fallback badges** - Added a small badge next to the date selector when the compute window has been auto-reduced. Hovering explains why, and clicking it re-probes the full target window.
* **Fixed InfluxDB query timeouts** - Raised the default query timeout past the compute budget, fixing a bug where heavy database reads were canceled mid-flight (#941).
* **Hero loading states** - Changing time windows, refreshing, or switching access technology now shows a styled loading spinner in the score area instead of sticking on stale numbers.

### Network Performance

* **Pooled loss percentage investigation** - Modified the Latency & Packet Loss "Investigate" highlight band to show the pooled mean loss across the exact target definitions used to grade the score, eliminating data drift.

## Fixes

* **2D Map Mobile Scrubber** - Fixed a layout bug to ensure the mobile timeline scrubber renders correctly beneath the 2D canvas area.
* **Congestion timeline phrasing** - Gated the phrase "and the hops beyond" strictly on a placed bottleneck hop, preventing unlocalized events without saved traces from using intermediate hop phrasing.

## Installation

**Windows**: Download the MSI installer below

**Docker**:

```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):

```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.24.0

Bringing measured RF spectrum into the Channel Optimizer, deeper ISP Health investigation tools, and a round of accuracy fixes across Wi-Fi and Monitoring. See [v1.23.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.23.0) for the bigger picture.

## What's New

- **Channel Optimizer now measures real RF** - Channel recommendations factor in UniFi's per-channel spectrum scan (actual airtime and RF noise floor), not just neighbor network and historic AP airtime metric data, with on-demand scans when a radio has no recent measurement. See below for the full writeup.
- **ISP Health Physical Link factor** - ISP Health grades the actual health of your WAN's connection medium (fiber ONT optical power, DOCSIS SNR/FEC/power, or cellular signal) and folds it into the Access Layer score. (v1.23.4)
- **Smarter outage scoring** - Outages score by severity, recurrence, and time of day, not just total duration, with the heavy-vs-idle profile derived automatically from recorded throughput. (v1.23.4)
- **Re-pair Uplink for mesh APs** - A per-AP button that nudges a stuck wireless mesh child to re-roam to its strongest available parent, now working across the U6 and U7 lines. (v1.23.3, v1.23.4)
- **Upstream Discovery fallback** - When no first-mile hop inside your ISP answers ICMP, discovery falls back to a curated reachable ISP speed-test endpoint so the access-ISP cloud still resolves. (v1.23.2)
- **Performance Tweaks on UniFi OS 5.1.21** - Validated up to UniFi OS 5.1.21 on the UCG-Fiber, plus a module-update banner when a deployed gateway module has a newer version. (v1.23.1, v1.23.2)
- **Fixed Netgear CM700 support** - Netgear modems that emit malformed HTTP (the CM700 is the usual culprit) now report their DOCSIS status via a lenient reader. (v1.23.1)

## Wi-Fi Optimizer

- **Measured RF spectrum in scoring** - Recommendations now use actual airtime utilization and RF noise floor from UniFi's spectrum scan. A channel that looks quiet by neighbor network and historic AP airtime metric data but is noisy in RF (radar, microwaves, other non-Wi-Fi interference, or hidden congestion) is now correctly penalized. Wide channels are aggregated across their whole span the way UniFi's own wide-channel scan does, and an AP's current channel is read from a neighbor's vantage so it isn't penalized for traffic that follows it wherever it moves. (#940)
- **Span-aware neighbor influence** - A wide neighbor's full spectral footprint now counts against every channel it overlaps, instead of only its control channel, so a nearby 160 MHz network is scored against its whole span. (#940)
- **On-demand RF scans** - When a radio has no recent spectrum measurement, the recommendation page prompts you to run a quick scan on exactly those radios, then re-runs on the fresh data. Scans run at each radio's current bandwidth, one band at a time per AP and in parallel across APs. Mesh APs are excluded (they can't scan without dropping their uplink), and the wording adapts to each AP's scan hardware. (#940)
- **Safer, more honest recommendations** - The engine never recommends a plan that would worsen the overall network score, per-AP fallback moves are judged on the real network objective, and DFS handling gets a span-aware penalty, a badge on the current channel, and friction when leaving DFS for unscanned channels. (#940)
- **DFS toggle defaults from your console** - The 5 GHz DFS toggle now defaults to match your UniFi Console's Auto-Optimize (RF Scanning) setting instead of always starting on Include DFS. Once you pick an option yourself, your choice is preserved. (#937)

## Monitoring

### ISP Health

- **Investigate links on loss findings** - The "Packet loss under load" and "Packet loss above acceptable" findings now link straight to the matching event on the Network Performance charts, so you can confirm which series drove the finding. (#938)
- **Anycast DNS on the Per-Network RTT chart** - Cloudflare (1.1.1.1) and Google (8.8.8.8) now plot as their own lines, giving a known-good baseline to read a noisy ISP or transit hop against. (#938)
- **Smarter loss advice** - Persistent-loss recommendations now name oversubscription alongside physical-plant faults on shared media, stay physical-layer-only on dedicated media, and defer to Adaptive SQM's own tuning knobs when it's already shaping the WAN. (#938)
- **DOCSIS 3.1/4.0 label** - The Physical Link RF-health description reads "DOCSIS 3.1/4.0" when OFDMA is detected, since OFDMA alone doesn't distinguish 3.1 from 4.0. (#939)
- **WoodyNet / PCH excluded from Transit** - IXP route-server and anycast DNS infrastructure no longer lands in the Transit dimension, since it doesn't haul traffic upstream. (#939)
- **Branded loading spinner** - The initial load now shows a centered loading state that matches the ISP Health hero card instead of a tiny left-aligned spinner. (#939)
- **Re-score by access technology** - You can select the connection's access technology to re-score, and the Physical Link subheader links to its monitoring tab.

### Network Performance

- **Event-based loss investigation** - Stepping through Packet Loss / Loaded Loss events now coalesces contiguous loss minutes into distinct events and steps event-to-event (landing on each event's peak-loss minute), with the investigated event highlighted by a labeled band. The Investigate card moved above the chart and is now collapsible with a saved state. (#938)

## Client WAN Speed Test

- **Steadier charts** - Charts refresh after a new result and only re-render when results actually change.

## Fixes

- **Visited links keep their color** - Dropped a global `a:visited` override so visited links no longer fade into body text.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.23.4

This release deepens ISP Health with a new Physical Link factor and a smarter outage score, plus a cross-platform fix for the Wi-Fi mesh Re-pair Uplink action. See [v1.23.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.23.0) for what's new in v1.23.0+.

## Monitoring

### ISP Health

- **New Physical Link factor** - ISP Health now grades the actual health of your WAN's connection medium and folds it into the Access Layer score. It automatically matches your connection's access technology and grades the real signal: fiber ONT optical power (PON or active Ethernet, via SFP DDM or an external ONT), DOCSIS cable (downstream SNR/MER, FEC, and power levels), or cellular signal quality. If there's no monitored source for that WAN, the factor is simply left out: no penalty, no free points. When more than one source could match, you choose which one.
- **Smarter outage scoring** - Outages now score by severity, recurrence, and time of day, not just total duration. A widespread near-total drop reads hotter than a narrow shallow one, ten separate micro-drops cost far more than one slightly-longer dip, and a drop during your heavy-usage hours counts in full while one at a typically-idle hour dings less. The heavy-vs-idle profile is derived automatically from throughput already being recorded, so there's nothing to set up.

### ONT Monitoring

- **8311 ONT error counters** - SFP ONT sticks running 8311 firmware now have their FEC and BIP error counts read from the pontop page, feeding the fiber Physical Link score.

## Wi-Fi Optimizer

- **Re-pair Uplink works across more access points** - The mesh Re-pair Uplink action was tuned for the U7 line and failed on others (notably the U6 line) with "Couldn't read the mesh backhaul status." It now adapts to each AP's wpa_supplicant socket layout, so it works across platforms.

## Device Status

- **Provisioning devices no longer show as Offline** - A device that's reprovisioning, updating, adopting, or pending now shows an accurate status (a yellow "Provisioning" or "Updating") instead of grey "Offline." This applies to the Dashboard Device Status list, the Wi-Fi Optimizer AP cards, and the Client Speed Test device list. A device mid-reprovision is also no longer briefly dropped from monitoring and speed-test target lists.

## Alerts & Schedule

- **Device event reference completed** - The Device Health group now lists every device event (offline, high temperature, gateway CPU, gateway memory), and `device.offline` is grouped with them instead of being stranded under Schedule.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.23.3

One-click function to roam a stuck mesh AP to its strongest parent, plus accurate mesh channel width, and a UDM gateway temperature monitoring fix. See [v1.23.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.23.0) for what's new in v1.23.0+

## Wi-Fi Optimizer

- **Re-pair Uplink for mesh APs** - A new per-AP button that re-scans a wireless mesh child's backhaul so it reconnects to its strongest available parent. Mesh children often get stuck on a weaker parent after you reconfigure the parent or after a firmware upgrade, and don't re-roam on their own; this nudges them to. It only prompts the scan (UniFi Network still decides which parents are eligible), is safe to re-run, and reports whether the AP actually moved.
- **Accurate mesh channel width** - The radio panel now shows the width a mesh backhaul is actually running at, not just the configured width. An AP set to 160 MHz but negotiated down to its parent's 80 MHz now correctly reads 80 MHz.

## Signal Map

- **Map frames to your real layout** - The Signal Map and floor plan editor now fit the view to your actual placed content (APs, drawn walls, floors with an uploaded image) instead of being dragged off to a default location by a brand-new building or floor that hasn't been positioned yet. New buildings and floors are also seeded wherever you've got the map pointed rather than at a fixed default.

## Monitoring

- **Gateway temperature when SNMP is quiet** - Some gateways (like the UDM family) report CPU and memory over SNMP but not temperature. Gateway temperature now falls back to UniFi Network data when SNMP leaves it out, while gateways that do report it over SNMP are left untouched.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.23.2

This release sharpens the Wi-Fi Optimizer's channel recommendations and broadens Upstream Discovery so it can still map your ISP even when its first-mile routers stay silent to pings. See [v1.23.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.23.0) for what's new in v1.23.0+.

## Wi-Fi Optimizer

- **Signal Map framing** - The map no longer zooms out to the whole globe when a floor or AP was created but never placed; un-positioned items are excluded from the map fit.
- **Better co-channel detection** - Two APs on different control channels that share the same bonding block (e.g. 100/160 and 112/160) are now correctly scored as fully co-channel.
- **Mesh-aware recommendations** - Mesh children stay pinned to their leader's channel through the whole recommendation flow, so suggested plans are always physically valid for the backhaul.
- **More accurate channel scoring** - Airtime contention and raw utilization are now scored separately instead of as one lumped penalty.

## Monitoring

- **Upstream Discovery: ISP test-server fallback** - When no first-mile hop inside your ISP's own network answers ICMP, discovery now falls back to a curated, reachable ISP speed-test endpoint so the access-ISP cloud still resolves on the map. Currently covers Deutsche Telekom, T-Mobile / T-Mobile Fiber, and Spectrum (Charter). Discovery also counts as complete when the path is proven through transit alone. If your ISP also exposes no pingable access-network hops, open an Issue and we'll try to add fallback targets for it.
- **WAN globes** - A down WAN now reports zero throughput instead of inheriting the gateway's aggregate rate, unused WANs are hidden, and labels and discovery messaging are clearer.
- **Flex 2.5G latency probing** - Flex 2.5G switches are re-asserted as disabled latency targets on every reconcile, so a target missed during an offline or reconnect window self-heals once the model resolves.
- **Custom OID discovery** - The Setup tab's device card is now "SNMP Devices and Custom OIDs" and auto-expands the first device once, so custom OID polling is easier to find.

## Performance Tweaks

- **Lighter MongoDB eMMC backups** - The MongoDB SSD-offload backup now keeps a single compressed archive on eMMC instead of an uncompressed copy, with a one-time migration. Your console's stock boot failsafe is untouched.
- **Module update banner** - A banner now surfaces when a deployed gateway module (WAN Steering, Adaptive SQM, Performance Tweaks) has a newer version available.

## Alerts & Schedule

- **Bulk incident actions** - New "Acknowledge All" and "Resolve All" actions handle the whole incident list at once.
- **Easier speed test scheduling** - "Add Test" buttons and helper text make it clear you can schedule a separate test for each WAN line or device.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.23.1

Performance Tweaks unlocked on UniFi OS 5.1.21, plus steadier upstream change detection, fixed Netgear CM700 support, and a smarter WAN Steering redeploy prompt. See [v1.23.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.23.0) for what's new in v1.23.0.

## ISP Health

- **Steadier upstream change detection** - Scheduled re-discovery now compares your upstream on stable per-ASN identity instead of exact hop IPs, so normal ECMP hop shuffling no longer looks like a change. A hop has to go missing for three runs in a row before it's flagged as removed, and once something's pending the recheck happens daily so a real change confirms in days instead of weeks.
- **Results-ready banner** - When a scheduled re-discovery finds your path changed, a dismissable banner now appears on the Live View and Network Performance tabs so you can review and update your targets. It re-arms on its own if the next run finds something new.
- **Manual targets stay put** - Transit and Access ISP targets you add by hand are now treated as curated, so re-discovery won't flag them as removed or keep suggesting them back.
- **Scheduled runs match manual ones** - The background scheduler now carries your saved access technology forward, so an automatic re-discovery infers roles and reachability exactly the way a run you kick off yourself does.

## Cable Modems

- **Netgear modems that emit malformed HTTP** - Some Netgear modems (the CM700 is the usual culprit) intermittently send slightly corrupted HTTP that .NET refuses to parse, even though browsers read it fine. We now fall back to a lenient reader on exactly that failure so these modems report their DOCSIS status. Modems that behave normally are untouched.

## WAN Steering

- **Only nag when the daemon actually changed** - The "binary outdated, redeploy" prompt now tracks the daemon's behavior version rather than the app version, so it only shows up when redeploying would actually change something, not after every release. One heads-up: on Mac, Windows, and Linux bare-metal installs you'll see the prompt once after updating. Do a single WAN Steering deploy to push the version-aware binary and it stays clear from then on.

## Performance Tweaks

- **UniFi OS 5.1.21 support** - Performance tweaks are now validated up to UniFi OS 5.1.21 on the UCG-Fiber.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.23.0

Smarter Wi-Fi channel planning, configurable temperature and SFP alert thresholds, and a round of ISP Health improvements. See [v1.22.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.22.0) for the bigger picture.

## What's New

- **Address search on maps** - Search an address to jump there on the Speed Test and Signal maps, with zoom improvements. (#887, #888)
- **Satellite imagery toggle** - Switch the maps between street and satellite views. (#888)
- **More cable modem support** - Added the Netgear CM2050V, plus a CM700 auth fix for gateways that need an anti-CSRF cookie primed. (#883, #881)
- **More accurate ISP Health** - Loaded latency and loss now align with WAN rate windows, and brief loaded-event edges are captured via window dilation. (#875, #882)
- **Threat Intelligence accuracy** - Disabled port-forwarding rules are no longer counted as exposure. (#886)
- **Adaptive SQM** - Stopped flagging the firmware regression on gateways that are already patched. (#884)

## Wi-Fi Optimizer

- **Smarter channel recommendations** - Fixes and improvements to the physical interference model behind channel planning, with better per-AP channel moves. (#890)
- **Stable suggestions between scans** - Marginal channel suggestions no longer flicker on and off as conditions shift slightly between scans. (#893)
- **Overview auto-refresh** - The Overview tab refreshes itself when its data goes stale instead of showing old numbers until a manual reload. (#895)

## Monitoring

- **Configurable temperature and SFP alert thresholds** - Switch and gateway high-temperature alerts are now configurable per device type (Monitoring -> Device Stats), and the per-transceiver-type SFP thresholds (PON / Active Ethernet / generic SFP+) are editable (Monitoring -> SFP Stats) instead of hard-coded. Each falls back to the built-in default when unset. (#894)
- **ISP Health improvements** - Detects brief and partial-loss disruptions, more accurate congestion scoring, a clearer timeline, and faster data loading (initial load and when switching tabs). (#891)

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.22.3

By request, satellite imagery and a smarter address search for the Wi-Fi Optimizer maps. See [v1.22.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.22.0) for what's new in v1.22.0+

## Wi-Fi Optimizer: Signal & Speed Maps

### Satellite imagery

- **Satellite toggle** - Flip the base layer to satellite imagery on the Signal and Speed Test maps. Works out of the box with Esri World Imagery, which needs no account or API key. A one-time confirm notes the built-in imagery is free for personal, non-commercial use.
- **Optional Mapbox token for commercial use** - A new Settings > Satellite Imagery section accepts a Mapbox public token. When set, the satellite layer uses commercially licensed Mapbox imagery instead of Esri, with a badge showing the active provider.

### Address search

- **Smarter zoom by place type** - Searching a country zooms to a wide view, a city to a regional view, and a specific house all the way in, instead of one fixed zoom for everything.
- **Grid-style address matching** - Addresses like "1234 S 5678 W" now resolve by retrying without the cardinal direction when the first pass comes up empty.
- **Clear button** - An X appears in the search field when you have text, to clear and start over without retyping.
- **Staged Esc** - Esc steps back one level at a time: close the suggestions, then clear the text, then collapse the search box, so dismissing suggestions no longer wipes what you typed.
- **Result pin cleanup** - The pin dropped on a search result goes away when you clear the search.

### Map controls

- **Esc exits fullscreen** - On the Signal Map, after backing out of any open dialog, mode, or building selection, a final Esc leaves fullscreen.
- **Zoom button styling** - The zoom buttons on the Signal and Speed Test maps now match the 2D / 3D LAN flow maps, including a muted look when you are at the zoom limit.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.22.2

A couple of fixes plus a handy map addition. See [v1.22.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.22.0) for what's new in v1.22.0+

## Wi-Fi Optimizer

- **Address search on the maps** - Both the Speed Test Map and the Signal Map (Floor Plan Editor) now have a collapsible search control in the top-right corner. Click the magnifying glass, type a street address or place name, and the map jumps there with a dropped pin instead of you panning around by hand. This should help with getting your initial bearings when placing your APs and buildings.

## Threat Intelligence

- **Disabled forwarding rules no longer counted as exposed** - A disabled port forwarding rule isn't passing any traffic, so it no longer shows up in the exposure report as an exposed service under attack. UPnP rules are still treated as live since they inherently are.

## Config Optimizer

- **SQM firmware regression advisory knows about the fix** - The "SQM Performance Regression on Current Firmware" advisory now knows the download-throughput regression is fixed in UniFi OS 5.1.17 on the UXG line and 5.1.19 on the UCG line. It only fires for firmware in the affected window, and it now points you forward ("upgrade to the fixed version or later") instead of recommending a rollback to 5.0.10.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.22.1

More improvements on ISP Health and added cable modem support. See [v1.22.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.22.0) for what's new in v1.22.


## ISP Health

- **More accurate Loaded Latency and Loaded Loss** - In short: loaded latency and loss are now measured more accurately during normal usage (like user-initiated speed tests), without mis-attributing downstream loss to the upstream direction or vice versa. Under the hood, the measurements are matched against a dilated loaded window that captures the ramp-in and drain edges of a load event, which previously fell in transition windows and got dropped. The dilation never crosses into an opposite-direction loaded run, so a speed test's download phase can't be misattributed to its upload phase; it's direction-symmetric, so it's equally correct for download- and upload-bottlenecked connections. The idle baseline stays a strict, clean uncongested floor.

## Cable Modem Monitoring

- **Netgear CM2050V support** - The Netgear / Nighthawk CM provider now also handles the CM2050V and the newer .htm web UI it serves: it auto-detects the form login (instead of HTTP Basic) and parses the DOCSIS 3.1 OFDM and OFDMA channels, all from the same provider entry with nothing new to pick. Other newer Netgear cable modems may work too; if yours doesn't, please open an issue with a scrubbed HAR capture so we can add support.
- **Netgear CM700** - Primes the anti-CSRF cookie before Basic auth, which should fix CM700 support.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.22.0

The headline this release is deep per-port visibility: a live, timeline-synced statistics table for every switch and gateway port, plus the ability to poll any SNMP OID your gear exposes.

## The 1.21 line, recapped

If you're jumping up from 1.21.0 or earlier, here's what landed across that cycle:

- **ISP Health grew up** - Line-aware scoring (per-technology jitter, fair grading for sprawling regional ISPs), internet-outage detection with a per-hop recovery waterfall, congestion pinned to the exact bottleneck hop, flaky-target detection, and a date/time filter for the whole tab.
- **Your network, in motion** - Monitoring Interfaces can now reach a modem or ONT that sits behind your WAN, and the 2D/3D LAN maps play back what the network was actually doing (device up/down, Wi-Fi roaming, signal and throughput) live and across the timeline.
- **More devices, more visibility** - Quantum Fiber Q1000K ONT, Motorola and Realtek modem/ONT fixes, EF-Core and UNVR-G2 support, and sortable mean/min/max stats tables on every monitoring tab.

## Monitoring

### Live View

- **Per-port statistics** - A new per-port table below the maps shows link rate (in/out), cumulative bytes transferred (in/out), unicast/multicast/broadcast packet counters, and errors/discards for every SNMP-polled switch and gateway, synced to the map timeline with live updates and historical playback (current support for -24 h but your NO instance is already collecting data for looking even further back). Color-coded RJ45/SFP connector glyphs show negotiated link speed, and each access port links to its connected client's performance dashboard. Includes VPN / tunnel interfaces, raw UniFi 5G / LTE modem interfaces, raw AP Wi-Fi interfaces, and VLAN sub-interfaces.
- **Note** - _On many gateways and APs the raw SNMP stats from the device can be misleading. For example, on UCG-Fiber/UXG-Fiber and other IPQ gateways, the WAN VLAN sub-interface byte counters / rates are double-counted. This is taken into account in our Live views, ISP Health, displayed WAN rates and graphs, but in the raw port table the double-counted data can be seen on these interfaces._

### SNMP & Device Stats

- **Custom OID polling** - Add any SNMP OID per device, test it against the live device, map it to a named field, and it auto-charts on the Device Stats tab with mean/min/max columns. Standard per-port packet counters now poll on the 5s fast tier too.

### ISP Health

- **Loaded latency, separated from congestion** - When every monitored path slows together under load, that's your access link (bufferbloat or a busy shared-access network), not a single ISP hop. It now reads as Loaded Latency and no longer counts against your ISP Health score.

### Cable Modem

- **Netgear CM700** - Added alongside the CM600 and CM1000, pulling full downstream/upstream power, SNR, and error-correction stats whether your modem requires a login or serves its status page openly.

## Security Audit

- **Sharper DNS leak detection** - More precise detection of DNS that bypasses your configured resolver, reported as clear rule-level findings.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.21.5

A big upgrade to ISP Health: congestion localizes to the exact hop, the whole tab gets a date/time filter, and LAN/gateway outages are told apart from real WAN outages. See the [v1.21.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.21.0) for what's new in v1.21.0+.

## Monitoring

### ISP Health

#### Congestion
- **Bottleneck localization** - Congestion is pinned to the specific hop that's actually congested instead of being merged into a time-based blur of networks. The feed names the hop.
- **A disposition for every event** - Each event says whether it's a confirmed bottleneck, control-plane (ICMP) noise, self-inflicted bufferbloat, or unverifiable, with a plain-language reason so you know how much to trust it.
- **Sibling confirmation** - A dead-end hop with nothing monitored beyond it is confirmed when a sibling hop on the same network is congested in the same window.
- **Latency and jitter** - The feed reports both, and tells you when other monitored paths stayed clean under the same load, so you can separate a single-hop problem from your access link.

#### Date and time filter
- **Filter any window** - The standard Monitoring date/time filter is now on the ISP Health tab (24h, 48h, 7d, 14d, 30d, or a custom range from 4 hours up to a month), defaulting to 48h. The chart and report follow the window.

#### Outages
- **LAN/gateway vs WAN** - If your own gateway goes unreachable, it's surfaced as a "LAN / Gateway outage" and does not lower your ISP score, since it isn't the ISP's fault. Real WAN outages score as before.
- **Score impact on hover** - Each outage shows what it cost the score, or "not scored", on the badge and the type text.

## Dashboard
- **LAN Speed Test client IP** - For a client that doesn't match a known device (such as a VPN client), the LAN Speed Test panel on the dashboard shows its IP in a code block instead of "Unknown".

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.21.4

More accuracy fixes for ISP Health upstream discovery, plus a couple of dependency-install fixes. See [v1.21.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.21.0) for what's new in v1.21.0+

## Monitoring

- **More accurate upstream transit detection** - Reworked how we decide which upstream hops actually belong to your ISP versus the wider internet backbone. The near-transit window is now computed per individual traceroute and unioned across them, so multi-homed connections keep all their genuine direct upstreams instead of dropping one when several surface at the same hop. Tier-1 backbone ASNs that only ever sit above another tier-1 are now treated as core peering and excluded, while a tier-1 that's genuinely your ISP's upstream is kept. The result is fewer bogus monitoring targets and a truer picture of where your transit horizon actually ends.
- **Tier-1 transit probes gated to the near-transit window** - Probing toward a well-known anycast IP always enters that provider's network near the probe destination, which used to make it look like your upstream even when it wasn't. These probes now only count when the provider lands within the first couple of hops past your ISP, and are dropped when they're three or more transitions out.
- **Collapsible ISP Health - ISP Network list** - The ISP Network hop list now caps at 5 entries with an expand/collapse toggle, with a smooth open/close animation, so long paths don't dominate the page.

## Fixes

- **SSH probe installs traceroute reliably** - A UniFi Console with stale or empty package lists couldn't install traceroute from a bare install command. We now refresh the package index first (and bumped the timeout to cover the fetch).
- **Adaptive SQM installs dependencies reliably** - Same fix for the bc/jq dependency install: refresh the package index first so a console with stale lists can resolve them.
- **Fixed broken CSS animations** - A couple of animations (toast fade-in and a purpose fade) were dead due to a double-`@` escaping issue in plain CSS. They animate properly again.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.21.3

More ISP Health depth and upstream-discovery accuracy. See the [v1.21.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.21.0) for what's new in v1.21.0+.

## Monitoring

### ISP Health

- **Fairer scoring for large access networks** - ISP access hops are now graded against where the internet actually sits, not just the nearest hop, so a regional ISP whose network spans a whole state no longer gets dinged for normal in-region distance.
- **Jitter graded by connection type** - jitter is measured against a per-technology baseline (cable runs a few ms by nature, fiber sub-ms, Starlink a bit more), so DOCSIS and LEO connections stop being penalized for jitter that's normal for the medium.
- **Flaky target detection** - when a monitored hop shows packet loss well above its peers (usually a router deprioritizing ICMP), ISP Health surfaces it in a panel above your Latency Targets and lets you disable it in one click so it stops skewing your score. A Live View banner points you to it.

### Upstream Discovery

- **Smarter first-hop detection** - 1.1.1.1 and 8.8.8.8 (UniFi's WAN SLA ping targets) are no longer mistaken for your ISP's first hop; discovery prefers the actual on-link WAN gateway, and any saved by mistake get cleaned up automatically.
- **Stricter target selection** - a target must answer a full quick ping burst before it's auto-selected (relaxed for fixed-wireless and cellular), keeping flaky routers out of your monitoring set.
- **Level 3 transit visibility** - when your path crosses Level 3 (Lumen) but none of its routers answer, 4.2.2.2 is monitored as a stand-in so you still get transit health for that hop.
- **Cleaner discovery list** - transit hops group by network (nearest first), and renaming a target during review no longer occasionally loses the edit.

## Dashboard

- **Security Findings** - renamed the "Active Alerts" stat and "Recent Audit Issues" panel to "Security Findings" to better reflect what they show.

## Fixes

- **Realtek ONT login** - fixed sign-in on Realtek-based ONT sticks that use different login field names across firmware variants.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.21.2

More refinements to ISP Health outage reporting. See the [v1.21.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.21.0) for what's new in the 1.21 line, and [v1.21.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.21.1) for the last patch.

## Monitoring

### ISP Health
- **Per-hop outage waterfall** - Access ISP hops are broken out per target, so you can see which hop dropped and which recovered first (the inside-out heal), with ASN-based row labels and internet endpoints trimmed to two.
- **More accurate outage boundaries** - A target with no data during an outage no longer shows as a spurious "stayed up" row, and a single outage that briefly clears during staggered recovery is no longer split into several separate outages.
- **ISP Network ordered by RTT** - The hop list now sorts by round-trip time, nearest first.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.21.1

Internet outage detection lands in ISP Health, and the LAN map now plays back what your network was actually doing - live and across the timeline. See the [v1.21.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.21.0) for what's new in v1.21.0.

## Monitoring

### ISP Health

- **Internet outage detection** - ISP Health now spots internet-unreachable outages and tells them apart from monitoring gaps: it only counts an outage when your internet targets all go dark while the Monitoring Agent keeps probing (if the gateway itself drops there are no samples, so that's a gap, not an outage). It pins where the break sat - your access OLT can stay reachable while everything upstream goes dark, which means an ISP-side fault, not your network - scores it by how long you were actually down, and draws a recovery-shape timeline. A brief blip barely moves your score; a multi-hour outage tanks it. Outage windows are kept out of the regular packet-loss grades so they don't double-count.
- **Speed hero links to WAN Speed Tests** - The "Speed vs Plan" section now links to the WAN Speed Tests page, with a subtle hover highlight.
- **Truer path-shift reporting** - Path RTT reverts now show their real magnitude instead of "0 ms", and a correlated path shift is labeled from the transit network it happened in rather than a CDN endpoint that just routes through it.
- **Cleaner transit names** - Hand-added transit hops now get the same household-name cleanup as auto-discovered ones (e.g. "Level 3", not "Level 3 Parent"), and a few providers show their familiar names (Arelion, Sparkle, and "Zayo" instead of "Zayo Bandwidth").

### LAN Map

- **Live and historic playback** - The 2D and 3D LAN maps now reflect what the network was actually doing instead of freezing the current snapshot. Device online/offline state plays back correctly through the timeline and updates live; offline devices dim and drop to zero throughput instead of holding their last sample.
- **Wi-Fi client stats over time** - Band, signal, and PHY link rate play back at the scrubbed instant rather than always showing current values.
- **Wi-Fi roam tracking** - A client now shows up on the AP it was actually connected to, live and during playback. A seamless roam (no disconnect) used to never move the client on the map until a disconnect or page refresh.
- **Map polish** - 3D throughput labels and client pipes respect the band/overlay/name filter (no orphaned pipes after a redraw); the 2D map fits tighter to the top with label-aware spacing.

## Security Audit

- **Power devices no longer flagged for tagged VLANs** - UPS, PDU, and RPS devices were getting a "Port Issue: Excessive Tagged VLANs" finding on their single internal management port, which isn't a real downstream port and can't be reconfigured. They're now skipped (the upstream switch port they plug into is still audited), which also clears an inconsistency where UPS-2U was skipped but USP-PDU-Pro wasn't.
- **Technitium DNS** - Recognized as a DNS provider, with a 1-second per-port probe timeout so detection doesn't hang.

## Device Support

- **EF-Core, UNVR-G2, UNVR-G2-Pro** - Three newly shipped UniFi devices now resolve with friendly names and icons: the Enterprise Firewall Core gateway and the Gen 2 / Gen 2 Pro Network Video Recorders. EF-Core is correctly treated as a gateway, not an AP, even when the API reports phantom radios.

## Performance Tweaks

- **Firmware support extended to UniFi OS 5.1.19** - All performance tweaks and patches, including SGMII+ 2.5 Gbps support, were vetted on a UCG-Fiber and by two community members on the new firmware.

## Fixes

- **Database concurrency errors** - Fixed recurring "second operation started on this context" / disposed-context errors that filled the logs over time. The threat dashboard now uses its own isolated database context per operation.
- **Alerts: jump to the form** - Adding an alert rule now scrolls to the Add Rule form once it renders, so it doesn't open off-screen.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.21.0

The big one this release is Monitoring Interfaces: Network Optimizer can now reach a modem or ONT that lives behind your WAN, so you can poll and view a device that was previously unreachable from the LAN.

## What's New

A recap of what landed across the 1.20.x patches, in case you're jumping up from 1.20.0 or earlier:

- **ISP Health loaded-latency scoring** - A series of refinements to how loaded latency is measured and graded, including a pooled global baseline across ISP, transit, and internet targets and per-target deltas, so the score better reflects what your line actually does under load.
- **Alerts for gateway, cable modem, ONT, and cellular** - New alert evaluators so you can get notified when these devices report trouble.
- **Data Usage pay-as-you-go mode** - A manual-reset bucket for plans that don't follow a fixed monthly cycle.
- **Kiosk mode** - Hide the side menu for a clean mini-display or wall-mount presentation.
- **DNS provider detection** - Auto-detects on-gateway NextDNS CLI and ControlD, with an expanded list of public DNS provider IPs.
- **More modem support** - Added Xfinity XB8/XB10, ARRIS Surfboard S33/S34, and Cox CGM4981.

## Monitoring

- **Monitoring Interfaces: reach an ONT or modem behind the WAN** - Some modems and ONTs have a management IP that sits on the WAN side, unreachable from your LAN. Monitoring Interfaces deploys a small, self-contained, idempotent script to your gateway (modeled on Adaptive SQM and Performance Tweaks) that makes that device reachable for polling and from the LAN. It includes preflight checks for network overlap and duplicate IPs, a "try a native UniFi static route first" callout, and optional VLAN-tagged WAN support for fiber ISPs that run the WAN on a tagged VLAN. Reachable from the CM/ONT/Cellular monitor forms and from their failure messages.
- **Quantum Fiber Q1000K SmartNID ONT** - New provider that polls the Q1000K's CGI JSON API for link health, PON type, full DDM optics (Rx/Tx power, temperature, voltage, bias), link uptime, and OLT identity.
- **Statistics tables on every monitoring tab** - SFP, ONT, CM, Cellular, and Device Stats tabs now show a sortable mean/min/max table below the charts, matching the latency stats pattern. Click any column to sort, click device names to filter, and the tables hold their scroll position on mobile when data refreshes.
- **Motorola HNAP modems connect reliably** - The MB8611 and siblings exposed a .NET-on-macOS TLS quirk that stalled HTTPS until timeout. We now auto-detect HTTP vs HTTPS so these modems poll cleanly.

### 3D LAN Map

- **3D map no longer collapses from one bad placement** - A single device placed far outside the cluster (bad geocode, mis-drag, stale placement) used to drive the whole scene scale and shrink real buildings to a speck. Outlier anchors that are both more than 6x the median distance and past 200 m are now ignored, while spread-out campus layouts are left untouched.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.7

More ISP Health scoring improvements and some monitoring polish. **If you're on v1.20.6, this release improves the loaded-latency estimator - we recommend updating.** See the [v1.20.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.0) for what's new in v1.20.0+.

## Monitoring - ISP Health

- **Smarter loaded-latency scoring** - Loaded latency now pools all monitored targets (ISP access hops, transit, and internet destinations), filters out noise below the jitter floor, and takes the lowest quartile as the result. This is robust to ICMP deprioritization at any hop, destination degradation, and poll timing differences - so one bad target or one load event can't swing your score. Still computed passively from whatever real load your connection sees, no bufferbloat test required.
- **Counter lag compensation** - SNMP interface counters lag behind real-time ping probes by several seconds. Loaded latency and loaded packet loss now compensate for this so the highest-latency samples land in the correct load-classified window instead of being misclassified as idle.
- **Adaptive SQM probe windows excluded** - Adaptive SQM briefly lifts the shaper to measure your true line speed, which looks like bufferbloat but isn't your shaped experience. Those windows are now carved out of the loaded-line analysis.
- **Retuned idle latency** - The idle baseline is more robust to outliers and the per-technology curves were retuned so a top score is genuinely earned.
- **Consistent primary-WAN resolution** - ISP Health, the 2D / 3D Live Views, and upstream discovery now agree on which WAN is your configured primary (by load-balance weight and failover priority), and rate and Adaptive SQM data resolve to the correct counter and data-path interfaces, including VLAN-tagged WANs. Live throughput cards still follow the active uplink so failover stats stay correct.
  - **NOTE for PPPoE users:** please report any breakage in a GitHub issue, as we refactored some of the code that controls WAN interface mapping.
- **Lighter footprint** - Added WAN summary caching so the app stops re-reading it on every request.

## Monitoring - 2D / 3D Live Views

- **Cleaner timeline playback** - Scrubbing back through history no longer paints latency on secondary WAN globes that aren't being monitored.

## Monitoring - Live View

- **WAN chart tooltip timezone** - Tooltips on the Live WAN throughput chart now show local time instead of UTC.

## Security Audit

- **More DNS providers recognized** - Detects on-gateway NextDNS CLI and ControlD, and recognizes more public DNS provider IPs.

## Fixes

- **Standalone UniFi Network Server (legacy)** - Self-hosted UniFi Network Server installs no longer fall back to UniFi OS API paths that don't exist on them. UniFi OS Server consoles were unaffected.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.6

More ISP Health scoring improvements and some monitoring polish. See the [v1.20.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.0) for what's new in v1.20.0+.

## Monitoring - ISP Health

- **Smarter loaded-latency scoring** - Loaded latency now cross-checks your ISP access hops against end-to-end internet targets, so a single router that deprioritizes ping under load, or one anycast destination having a bad night, no longer inflates the measured loaded latency and unfairly drags your score down. Still computed passively from whatever real load your connection sees, no bufferbloat test required.
- **Adaptive SQM probe windows excluded** - Adaptive SQM briefly lifts the shaper to measure your true line speed, which looks like bufferbloat but isn't your shaped experience. Those windows are now carved out of the loaded-line analysis.
- **Retuned idle latency** - The idle baseline is more robust to outliers and the per-technology curves were retuned so a top score is genuinely earned.
- **Consistent primary-WAN resolution** - ISP Health, the 2D / 3D Live Views, and upstream discovery now agree on which WAN is your configured primary (by load-balance weight and failover priority), and rate and Adaptive SQM data resolve to the correct counter and data-path interfaces, including VLAN-tagged WANs. Live throughput cards still follow the active uplink so failover stats stay correct.
  - **NOTE for PPPoE users:** please report any breakage in a GitHub issue, as we refactored some of the code that controls WAN interface mapping.
- **Lighter footprint** - Added WAN summary caching so the app stops re-reading it on every request.

## Monitoring - 2D / 3D Live Views

- **Cleaner timeline playback** - Scrubbing back through history no longer paints latency on secondary WAN globes that aren't being monitored.

## Security Audit

- **More DNS providers recognized** - Detects on-gateway NextDNS CLI and ControlD, and recognizes more public DNS provider IPs.

## Fixes

- **Standalone UniFi Network Server (legacy)** - Self-hosted UniFi Network Server installs no longer fall back to UniFi OS API paths that don't exist on them. UniFi OS Server consoles were unaffected.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.5

More monitoring and data-usage improvements, plus a 3D map stability fix. See [v1.20.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.0) for what's new in v1.20.0+

## Data Usage

- **Pay-as-you-go bucket mode** - Data usage tracking can now run as an open-ended bucket that accumulates until you manually reset it, instead of resetting on a calendar billing day. Built for prepaid balances that don't expire monthly. Hit "Reset bucket" when you top up to start a fresh count; the previous total is archived to history.

## Monitoring

- **LAN flow map: fixed blank 3D view** - On networks with no AP placements on the Signal Map, the 3D force layout could blow up to invalid positions and blank the whole scene with no error. The layout now stays bounded and recovers cleanly.
- **WAN live chart: smarter time labels** - The x-axis tick spacing now sizes to the chart's own width instead of the viewport, so half-view and mobile panels space their time labels out instead of overlapping.
- **CM / ONT / Cellular stats: hide orphaned series** - Deleting a modem, ONT, or cellular config no longer leaves phantom leftover series on the charts.
- **Added Cox CGM4981** - Recognized for cable modem stats (shares the Xfinity/Technicolor web UI).

## Network Tools

- **Moved to its own route** - Network Tools now lives at /network-tools so it no longer double-highlights the Monitoring section in the nav.

## Kiosk Mode

- **New kiosk display mode** - A per-device setting that forces the collapsed layout at any width and hides the side menu, so a mini-display shows just the content. Applied before render so the sidebar never flashes in. Find it under Settings -> UI / Display Settings.

## Performance Tweaks

- **Firmware support raised to UniFi OS 5.1.18** - Performance tweaks are now validated through UniFi OS 5.1.18.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.4

ISP Health gets a lot sharper this release: it now grades every hop on your ISP's path and can tell a genuinely congested router from one that just deprioritizes ping. Plus new alerts for your gateway, modem, ONT, and cellular WAN. See the [v1.20.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.0) for the bigger picture since v1.20.0.

## ISP Health

- **Every ISP hop is graded** - The ISP Network score now reflects packet loss and congestion on every hop in your provider's path, not just the nearest one. The closest hop still sets your idle-latency baseline.
- **Honest jitter, even across split paths** - When a clean upstream (a transit provider, a deeper ISP router, or a destination reached through a hop) proves the path is actually steady, ISP Health stops penalizing a router whose high "jitter" is really just ICMP deprioritization. It only does this when it can prove traffic truly flows through that router, so a clean detour can't hide a genuinely congested hop. Sub-0.05 ms differences are treated as noise.
- **Clearer cards** - Each provider card shows the effective jitter with an info icon explaining when a reading was absorbed and why, the RTT range across hops, and transit RTT as a winsorized mean so one bad probe doesn't skew it. Packet-loss expectations now scale with how loaded your WAN is.
- **A nudge to re-map your path** - If ISP Health doesn't have your hop layout yet, a banner points you to re-run Upstream Discovery, and it clears itself once you do.
- **Lighter on InfluxDB** - Watching Live View no longer kicks off a heavy ISP Health recompute every few minutes. The query runs far less often now, cutting periodic database CPU spikes. Same scores, computed more sparingly.

## Monitoring - Alerts

- **New modem / ONT alerts** - You can now get alerts on your gateway, cable modem, ONT, and cellular WAN, alongside the existing ones.

## Fixes / Improvements

- **Clearer IFB error** - When a device is missing its IFB interface, the message now explains the QoS-rule workaround instead of leaving you guessing.
- **Footer version links to release notes** - Click the version in the footer to jump to that release's notes.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.3

More fixes and polish for ISP Health and mobile UX. See [v1.20.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.0) for what's new in v1.20.0+

## Monitoring

- **Xfinity XB8/XB10 cable modem support** - SNMP-based monitoring for Xfinity gateway devices including signal levels, channel stats, and uptime.
- **ISP Health: reliable multi-network tooltips** - Per-Network RTT chart tooltip now consistently shows all ASN series at every point, not just one. Fixed by aligning all series to a shared time grid.
- **ISP Health: step-change detection tuning** - Lowered the detection threshold, improved transit ASN labeling, and fixed step-down detection after short-lived transit shifts so path changes are caught more reliably.

## Fixes

- **Mobile nav bar scroll behavior** - Fixed an edge case where the nav bar could get stuck hidden on short pages (like Client Dashboard tabs with no data). The bar now reappears automatically when switching to a tab with less content.
- **Touch tooltips on buttons** - Tapping buttons on mobile no longer leaves a tooltip stuck on screen after the action or after navigating away.

## Wi-Fi Optimizer

- **Clickable links from band distribution and AP load balance** - Client counts in band distribution and AP load balance now link directly to client stats.

## Documentation

- **Proxmox updating guide** - Added a clear "Updating" section to the Proxmox README and deployment guide.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
# or if you just need to update
pct exec <CT_ID> -- bash -c "cd /opt/network-optimizer && docker compose pull && docker compose up -d"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.2

More ISP Health tuning and a new "Dig deeper" section for BGP exploration. See [v1.20.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.0) for the ISP Health launch and [v1.20.1](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.1) for ARRIS Surfboard support and hero card improvements.

## ISP Health

- **"Dig deeper with BGP tools"** - A new collapsible section under the Per-Network RTT chart that links directly to your ISP's ASN on HE BGP Toolkit, bgp.tools, and RIPE RIPEstat, so you can explore peering, prefixes, and routing when you spot something interesting
- **More sensitive path/transit shift detection** - Lowered the step-change threshold from 2.0 ms to 1.5 ms and relaxed the relative gate from 15% to 6%, so smaller but real transit shifts on higher-latency paths are no longer filtered out

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.1

More ISP Health polish and ARRIS Surfboard HNAP support. See [v1.20.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.20.0) for what's new in v1.20.0+

## ISP Health

- **Plan speed in the hero card** - Best, Typical, and Plan speeds stacked so you can see how your connection compares to what you're paying for
- **Last updated timestamp** - Shows how fresh the report is in the hero card upper right
- **Idle latency scoring and findings** - Tuned the curve so normal-range values aren't penalized as harshly, and added a finding when first-hop latency exceeds the normal band for your access technology
- **Refresh picks up speed changes immediately** - Changing your ISP speeds in UniFi Network no longer takes minutes to show up
- **Mobile layout improvements** - Better chart fill, dimension gauges scale and wrap cleanly on narrow screens

## Cable Modem Monitoring

- **ARRIS Surfboard S33/S34 support** - New HNAP provider for Surfboard modems that use HNAP-over-HTTPS (S33/S34 firmware). Supports both SHA256 and MD5 login digests, with a raw-socket fallback for the S34's malformed HTTP headers.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.20.0

ISP Health is the headline of v1.20.0, and it's the payoff for everything the self-hosted Monitoring stack has been collecting. All that SNMP polling, latency and loss probing, WAN throughput tracking, and Upstream Path Discovery finally comes full circle: a single 0-100 score for how well your internet connection is actually performing.

New to Monitoring? It's worth catching up - ISP Health builds directly on top of it. See the [v1.18.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.18.0) for the self-hosted monitoring foundation (SNMP, latency/loss, Live View maps, Upstream Discovery) and the [v1.19.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.19.0) for access network monitoring (cable modem, fiber ONT, and cellular signal tracking).

## ISP Health

A new sub-feature of Monitoring that turns the data you're already collecting into one score for your internet connection. No new agents or probes - it reads your existing latency, loss, throughput, and discovered path back over a trailing 48-hour window and grades it.

- **Technology-aware scoring** - Thresholds are anchored to your access technology (GPON, XGS-PON, DOCSIS, DSL, fixed wireless, cellular, Starlink, and more), so a latency number that's healthy on DOCSIS doesn't read as a red flag on fiber. The score splits into equal thirds across your Access Layer, your ISP's network, and the Transit networks your traffic crosses, with a per-factor breakdown so a low score tells you exactly where the problem lives.
- **Per-ASN transit grading** - Every network in your path is graded on its own (latency stability, jitter, loss, and congestion), with co-located hops clustered so monitoring a deep hop never drags down a network's grade.
- **Congestion and path-shift detection** - Surfaces sustained latency and jitter under load (the bufferbloat / oversubscription tell, usually in the evenings) and flags path shifts where your traffic gets rerouted onto different infrastructure, kept informational since a BGP change isn't necessarily a problem.
- **Speed vs Plan** - Grades demonstrated WAN throughput against the plan speeds you've set in UniFi Network, showing best and typical.
- **SQM recommendations** - Points you at Smart Queues when loaded latency or loss crosses the line for your connection type, or recommends Adaptive SQM when it spots a recurring time-of-day congestion pattern.
- **Live tile** - A color-coded ISP Health score on the Dashboard and Monitoring live views, linking straight to the tab.
- **Upstream Discovery accuracy** - WAN L2-neighbor selection now prefers public over CGNAT over private and fresh over stale entries, and no longer proposes RFC1918 CPE LAN-side addresses as access hops.

Coming soon: multi-WAN support for both Monitoring and ISP Health. The per-WAN stats are already being collected; today the scoring and dashboards grade your primary connection.

## Monitoring

### Cable modems

- **Motorola HNAP login fixed (MB8611/MB8600)** - The provider failed to authenticate against current Motorola firmware and could trip the modem's failed-login lockout, which drops packets for 5 minutes and surfaced as connection timeouts. The login handshake now matches the firmware, sessions persist across polls instead of re-authenticating every cycle, and a failed login backs off for 5 minutes so the lockout can't be re-tripped. The timeout message now explains the lockout, and decimal-MHz channel frequencies parse correctly.

### WAN live chart

A round of accuracy and smoothness work on the WAN RTT chart. If you've ever reloaded the page and watched the latency line redraw at a different shape, or seen the left edge spike for no reason, this one's for you.

- **It reads the same on reload as it does live** - History and live samples used to weight your ISP and transit targets differently, so every reload or tab-refocus nudged the RTT line to a new level, and a 60s moving average quietly flattened real events (like a speed-test bufferbloat hump) right out of the primed history. Both now use the live feed's weighting, the warmup rows that skewed the oldest minute are gone, and short events survive a reload intact.
- **Scrolling is smooth** - The live window slides continuously instead of ticking forward a notch at a time, and historic playback interpolates between the once-per-second seeks. Draw-only, so no extra polling or fetches.
- **Labels stay put** - X-axis labels are pinned to a fixed 20s grid (60s on mobile) in 24-hour time and scroll with the data instead of re-snapping as the window slides. And scrubbing just behind live no longer leaves the first few minutes of the chart blank.

### Live View maps

A pass of consistency and interaction polish across the 3D and 2D Live View maps.

- **The two maps feel like one feature now** - The 2D map gained a collapsible Controls legend matching the 3D map's (limited to the interactions 2D actually supports), both maps share the same title-click collapse pattern for their Filter, Overlays, and Controls panels, and the 2D Overlays panel lines up with Filter on mobile.
- **Scrubbing and playback behave** - Keyboard scrub keys now register while the 2D map is on screen (camera WASD/QE keys still need the 3D canvas in view), pausing in live mode clearly shows "Live (Paused)" on both maps, and 2D playback-speed changes publish instantly instead of waiting for the next tick.

## Settings

- **Consistent manual add/edit form styling** - The Modem, Cable Modem, and ONT add forms share common styles with refined sizing and spacing.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.19.6

More monitoring improvements and a dashboard refresh. See [v1.19.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.19.0) for what's new in v1.19.0+

## Network Monitoring

- **Motorola MB8611 / MB8600 cable modem support** - New provider for Motorola DOCSIS modems using the HNAP protocol. Polls downstream/upstream channel stats and auto-detects the model from firmware. Select "Motorola MB8611, MB8600 (HNAP)" in CM Settings.
- **Smarter ONT detection** - AT&T gateway provider now identifies GPON vs XGS-PON from the SFP wavelength, records the BWP provisioned speed, and shows PON registration state with human-readable labels (e.g. "Connected (O5)").
- **Gateway latency fix** - Latency targets for gateways now use the LAN-side IP, fixing broken pings for users on PPPoE or CGNAT.
- **CM, ONT, and Cellular panels redesigned** - Metric boxes reorganized into Connection and Stats groupings. CM correctables/uncorrectables now in the right place. Fixed paging between SFP ONTs and external ONTs when both are configured.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.19.5

More fixes and polish for monitoring. See [v1.19.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.19.0) for what's new in v1.19.0+

## Network Monitoring

- **PPPoE WAN throughput** - WAN throughput charts were completely blank on PPPoE connections (#669). The interface resolver looked for the physical uplink port, which never yields the `ppp0` tunnel where the counters actually live. Fixed with a shared interface-selection helper that picks the right counter source per connection type (PPPoE, GRE-tunneled cellular, plain Ethernet). Existing data appears retroactively since SNMP was collecting it all along.
- **Corrupt SNMP counter rejection** - A single garbled SNMP read could produce terabit-per-second spikes on the chart (observed as 10 Tbps on a 2.5 G WAN port). Rates above 1.4x link speed are now discarded and the baseline recovers automatically.
- **Counter reset recovery** - SNMP rate computation now detects device reboots and firmware upgrades (counter resets) and reseeds the baseline instead of charting a spike.

## Client Stats

- **Clearer traffic direction labels** - Disconnect events now show "Device downloaded X / uploaded Y" instead of ambiguous up/down labels, and Wi-Fi rates are labeled "AP TX/RX Rate" to make the perspective explicit.
- **Client IP in detail header** - The detail banner shows the client IP next to the MAC address.

## Fixes

- **HTML instead of JSON from console** - During a console firmware upgrade (or other maintenance), the UniFi Console may serve an HTML page instead of JSON. The error now includes the page title and a clear explanation instead of a cryptic deserialization failure.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.19.4

More monitoring quality-of-life in this one. See [v1.19.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.19.0) for what's new in v1.19.0+

## Monitoring

- **Drag to zoom on stats charts** - Drag across any chart on the Network Performance, Device Stats, SFP Stats, CM Stats, ONT Stats, and Cellular Stats tabs to zoom into that window, Grafana style. Syncs with the time range selector and refetches at finer detail; live polling pauses until you pick a preset again.
- **Why readings differ from UniFi Network** - New info panel under Device Stats: CPU temp is the SoC die sensor over SNMP, memory excludes Linux page cache (matches htop). Our numbers are the raw truth, not the smoothed ones.
- **WAN live chart: faster and more accurate** - Polls twice as fast for snappier real-time feedback, and every SNMP sample is now plotted exactly once - no more duplicated or missed points making the line stutter or double back.

## Adaptive SQM

- **"Awaiting Status" panel state** - App cold starts briefly showed "Not Deployed" even with SQM enabled. Now shows "Awaiting Status" while polling; "Not Deployed" means no enabled config.

## Fixes

- **Proxmox installer: LXC template matches host architecture** - No longer assumes amd64.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.19.3

A hefty batch of Monitoring and dashboard improvements this round. See the [v1.19.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.19.0) for what's new in v1.19.0+.

## Monitoring

- **SNMP Devices list** - A new table under Monitoring -> Setup shows every device, whether SNMP looks enabled, whether we're actively polling it, and when it was last polled. Now it's obvious at a glance which devices are feeding data and which need a look.
- **Heads-up when your gateway isn't being polled** - If a key device like your gateway isn't reporting over SNMP, the Live view shows a banner that takes you straight to the device list, expands it, and scrolls right to it.
- **Faster recovery after reboots** - When a device stops answering SNMP (a firmware update or reboot, say), it's now set aside for 5 minutes instead of an hour, so it rejoins monitoring much sooner.

### Live Map

- **Open a client straight from the map** - Double-click any client on the 2D or 3D map to jump to its dashboard. Wi-Fi clients open right to the Signal tab.
- **Jump to the live map from your Dashboard** - The Live View card header on the Dashboard now links to the Monitoring Live tab.
- **Clearer device tooltips** - Tooltips now show a device's IP, and for wireless devices their Wi-Fi link rate. Throughput on access points and bridges (including UDBs) now reads from the network's perspective, toward the gateway, so it lines up with every other device. The layout is tidied up too: link speed sits right above the live throughput, and Network shows next to the SSID.

## Data Usage

- **Monthly usage history** - WAN data usage now keeps a permanent total for each past billing cycle, so you can look back month to month. Previously only the last couple of months of raw data were retained. It even backfills the cycles it already has data for.
- **Data Usage on the Monitoring page** - Added a Data Usage tab to Monitoring that links over to the existing one under Alerts.

## Client Dashboard

- **Clearer Wi-Fi rate labels** - The top-bar rates now read "AP RX" / "AP TX" to make clear they're measured at the access point.
- **All LAN speed tests show up** - Server-initiated iperf3 tests (where the app connects out to a device to test it), both scheduled and ones you run manually, now appear in the speed history alongside client-initiated and browser tests. Internet (WAN) tests still live elsewhere.

## Fixes

- **Accurate LAN latency on macOS** - macOS once again uses the native ping for sub-millisecond LAN latency, matching what you'd see in Terminal. Heads-up for Apple Silicon: there's an occasional harmless crash on startup from a .NET runtime bug, and the app recovers on its own.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.19.2

More mobile polish and chart fixes for the monitoring release.

## What's New in v1.19

- **Cable Modem Monitoring** - Poll DOCSIS modems for downstream/upstream power, SNR, and FEC error rates. Supports Netgear CM and ARRIS Surfboard families.
- **ONT Device Monitoring** - Poll fiber ONTs for RX/TX power, temperature, voltage, and bias current. Supports AT&T gateways, Realtek GPON sticks, and 8311 XGS-PON sticks.

## Mobile UX

- **Smoother nav bar** - No more content jump when the bar hides/shows on scroll
- **Client Dashboard auto-hide** - Nav bar auto-hides after 2 seconds, tab switches preserve scroll position

## Monitoring

- **Throughput labels on clients** - Wi-Fi and wired clients now show download/upload rate badges on the 2D flow view
- **Live WAN chart Y-axis fixed on mobile** - Packet loss and throughput axes were auto-scaling poorly on small screens
- **Chart switch-back lines fixed** - 30-day latency and device health charts no longer draw backwards lines
- **3D map fit button** - Reset camera to fit the full topology, matching the 2D map
- **Animated map panel collapse** - Filter and Overlays panels animate open/close

## Fixes

- **macOS ARM64 ping stability** - Switched ping method to reduce crashes on Apple Silicon
- **Stats panel CSS cleanup** - Consolidated duplicated styles across ONT, CM, and Cellular panels

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.19.1

Quick follow-up to v1.19.0 with 8311 ONT firmware support and several fixes. See [v1.19.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.19.0) for what's new in CM/ONT monitoring.

## ONT Monitoring

- **8311 community firmware support** - New provider for Lantiq/MaxLinear GPON and XGS-PON SFP sticks running 8311 firmware (WAS-110, PRX126, Nokia G-010S-P, and others). Scrapes the LuCI JSON endpoint for RX/TX power, temperature, voltage, and bias current. Defaults to HTTPS on port 443 with LuCI session auth.
- **Self-signed TLS cert bypass** - All ONT providers now accept self-signed certificates since these are local network devices. Fixes connection failures on sticks serving HTTPS with self-signed certs.
- **HTTP/HTTPS auto-fallback** - Providers try the port-based scheme first, then automatically try the opposite on connection or SSL failure. No manual configuration needed.

## Cellular Monitoring

- **LTE-only signal quality fix** - Signal quality wasn't written to InfluxDB when a cellular modem fell back to LTE-only mode. Charts now show signal quality regardless of whether the modem is on 5G, NSA, or LTE.

## Fixes

- **Device monitor services start at app launch** - CM, ONT, and Cellular monitor services now begin polling immediately on startup instead of waiting for the first page visit.
- **macOS ARM64 crash fix** - Disabled single-file compression that caused crashes on Apple Silicon Macs running the native install.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.19.0

Cable modem and fiber ONT monitoring - track your access network equipment's signal quality, power levels, and error rates over time.

## What's New

- **Cable Modem Monitoring** - Poll DOCSIS modems for downstream/upstream power, SNR, and FEC error rates. Supports Netgear CM (CM600, CM1000, CM1200, etc.) and ARRIS Surfboard (SB8200, SB6183) via HTTP scraping.
- **ONT Device Monitoring** - Poll fiber ONTs for RX/TX power, temperature, voltage, and bias current. Supports AT&T residential gateways (BGW320, BGW210) and Realtek-based GPON sticks (ODI DFP-34X-2C2, V-SOL V2801F, T&W TWCGPON657, and other RTL960x modules).
- **Dashboard Panels** - New Cable Modem Stats card and unified ONT Stats card that handles both SFP-based and device-polled ONTs with navigation between them.

## CM Stats

- New CM Stats tab on the Monitoring page with DS Power, DS SNR, US Power, and FEC Errors charts
- FEC error chart shows both correctable and uncorrectable error deltas per interval
- Settings section with provider selection, test connection, and polling interval

## ONT Stats

- New ONT Stats tab on the Monitoring page with RX/TX Power and Temperature charts
- Unified dashboard panel shows SFP-based ONTs or device-polled ONTs (or both) with prev/next navigation
- Empty state provides clear paths for SFP monitoring vs standalone ONT configuration
- Settings section with AT&T Gateway, Realtek ONT Stick, and Generic HTTP ONT providers

## Fixes

- **LanFlowMap startup resilience** - Per-device InfluxDB query timeout on startup prevents cascade crashes when InfluxDB is slow after a restart.
- **Proxmox arm64 install** - Skip AppArmor LXC config on hosts without AppArmor support, fixing installation on arm64 Proxmox (e.g., Raspberry Pi 5).

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.18.3

More polish for the live monitoring views. See [v1.18.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.18.0) for what's new in v1.18.0+

## Monitoring Live View

- **2D map relayouts on filter changes** - Toggling Wi-Fi/Wired overlays, band filters, or text search now rebuilds the tree layout so the map compacts to use the available space instead of leaving gaps where hidden clients were
- **Grid-wrap clients with infra siblings** - APs with downstream infra (like a UDB bridge) now grid-wrap their clients at 6 columns instead of one long horizontal line
- **Dark background pills on device labels** - Device name and throughput rate labels below network devices now have the same dark pill background as link speed labels, improving readability over connector lines
- **Smooth WAN chart scrolling** - The live WAN throughput chart now scrolls continuously instead of jumping on each poll cycle. Poll cadence aligned to the 5 s SNMP interval for consistent data
- **Tooltip stays while inspecting** - Hovering a data point on the WAN chart pauses updates so the tooltip doesn't disappear while you're reading it
- **WAN chart mobile full-width** - Y-axis labels hidden and padding optimized on mobile so the chart uses the full screen width
- **Tab refocus catch-up** - Alt-tabbing away and coming back reloads the WAN chart history so there's no gap in the data

## Fixes

- **Missing InfluxDB buckets handled gracefully** - Renamed, deleted, or inaccessible buckets no longer crash the app. Returns empty data and marks InfluxDB unhealthy with a banner linking to Setup.
- **Cellular Stats tab waits for InfluxDB** - Charts now wait for InfluxDB to be confirmed reachable before mounting, matching SFP tab behavior. Shows a loading spinner instead of empty charts during app startup.
- **Packet loss line breaks fixed** - Null loss values from the API no longer create gaps in the WAN chart loss line

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.18.2

Patch fix for the config import/export feature introduced in [v1.18.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.18.0). See [v1.18.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.18.0) and [v1.17.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) release notes for what's new in recent versions.

## Fixes

- **Config import no longer corrupts the database on restart** - Importing a .nopt backup replaced the database file but left stale SQLite WAL/SHM files from the previous database. On restart, SQLite replayed the old write-ahead log against the new database, corrupting the schema and crash-looping the app.

- **Import preview shows export date in local time** - The export timestamp on the import confirmation screen now displays in server-local time instead of UTC.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.18.1

More fixes for WAN monitoring and Docker compatibility. See [v1.18.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.18.0) for what's new in v1.18.0+

## Monitoring Live View

- **Packet loss accuracy** - Loss is now a flat average across all WAN targets per time window instead of per-target smoothed. Gives a cleaner, more representative loss signal on the live WAN chart.

## Client Speed Test

- **Health check fix for bridge networking** - The browser speed test availability check was hardcoded to `127.0.0.1`, which failed on Docker setups where the speedtest container port is bound to a specific IP. Now uses `HOST_IP` when set. Fixes #724.

## Fixes

- **Docker: Speedtest container starts on IPv4-only hosts** - The OpenSpeedTest container no longer crashes on hosts with IPv6 disabled. The entrypoint now detects missing IPv6 support and skips the IPv6 listen directive. Fixes #724.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.18.0

Significant update for cellular 5G / LTE modem monitoring and live WAN visibility.

## What's New

- **Live WAN chart** - Real-time download, upload, packet loss, and mean ISP/transit RTT on the Dashboard and Monitoring Live View. Pre-loads 5 min history, then polls every 3 seconds. Follows the map timeline scrubber during historic playback.
- **Cellular monitoring overhaul** - Multi-provider architecture for cellular modem polling, with support for Ubiquiti, Netgear Nighthawk, and GL-iNet/Quectel modems. Signal metrics charted over time via InfluxDB.
- **U5G-Backup support** - Full product database entries for the new UniFi U5G Backup modem (US and EU variants).

## Monitoring Live View

- **Map swap buttons** - Swap 3D and 2D map display order, persisted to settings.
- **Map mode: Off** - The 2D/3D toggle now cycles 2D, 3D, Off to hide the map entirely.
- **Add to Dashboard** - Button on Monitoring Live tab when Live View isn't on the dashboard.

## Cellular Monitoring

- **Netgear Nighthawk hotspot support** - New HTTP provider for M-series hotspots (thanks @jedis00 for PR #661).
- **GL-iNet / Quectel modem support** - SSH provider for third-party cellular routers using AT+QENG commands with per-modem credentials. Closes #158, reported by @kwschnei.
- **uiwwand polling** - All UniFi modems now poll via the uiwwand ubus daemon first, falling back to raw qmicli. Faster startup recovery after modem reboot. Closes #635, reported by @jimstrang.
- **Cellular Stats monitoring tab** - RSRP, RSRQ, SNR, and Signal Quality time-series charts with per-band per-device series, filter badges, and time range controls.
- **InfluxDB time series** - Signal metrics written to the longterm bucket with separate data points for LTE and NR5G in NSA dual-connectivity mode.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.19

More SFP monitoring improvements - this one's for the Active Ethernet / P2P fiber folks. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## SFP Monitoring

- **Active Ethernet support** - Users with AON / P2P fiber can now mark their SFP modules as Active Ethernet instead of the "pretend it's PON" workaround. Dedicated thresholds, health color bands, and alert rules tuned for point-to-point links where RX power should be much stronger than through a 1:32 splitter.
- **Dashboard card links to SFP chart** - Clicking the ONT Stats / Fiber Stats card on the dashboard jumps straight to the SFP Diagnostics chart in Monitoring, pre-filtered to the module you were viewing.
- **Dynamic card title** - Shows "ONT Stats (GPON / XGS-PON)" when all monitored modules are PON, switches to "Fiber Stats" when any AE module is present.
- **"Set ONT" replaces "Set PON"** - Clearer labeling in the Optical table, plus a new "Set AE" button for P2P modules.

## Performance Tweaks

- **Firmware gate raised to 5.1.15** - Performance Tweaks now supports UniFi OS through 5.1.15 (previously capped at 5.1.13).

## Fixes

- **SFP vendor name cleaning** - Corporate suffixes like "Inc", "Ltd", "Technologies" are stripped from vendor names on the dashboard.
- **Paging buttons on dashboard card** - Navigation arrows no longer accidentally trigger card click.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.18

More monitoring refinements. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **INDATEL/GLC transit probe** - Added INDATEL (AS30517, Everstream infra) as a new transit probe target. Small transit networks where the probe endpoint itself is the only hop in the ASN are now supported, gated by ASN proximity so only networks within 2 ASN transitions of your access ISP are proposed.
- **Tiered packet loss coloring** - Loss Mean and Loss Max in the stats table now use a 5-tier color scale with separate thresholds for each. Loss Mean is shown at 3 decimal places for more precision.
- **Loss chart scale** - Y-axis now defaults to 5% instead of 100%, expanding dynamically when data exceeds that. Small loss events are no longer invisible.
- **Active targets badge** - The "N active" badge on the Latency targets card no longer counts paused targets.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.17

Fix for database corruption on Unraid. See [v1.17.0](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) and the patch release notes since then for what's new in v1.17.

## Fixes

- **Database corruption on Unraid/FUSE filesystems** - SQLite's WAL journal mode requires shared-memory via mmap, which doesn't work correctly on Unraid's FUSE filesystem (shfs), mergerfs (common on OpenMediaVault), or network mounts (NFS, SMB). The app now detects these filesystems at startup and automatically switches to DELETE journal mode, which is fully safe. If you've been experiencing database corruption or data loss on Unraid, this should resolve it. For best performance, map your data volume to a cache drive path (e.g., `/mnt/cache/appdata/...` instead of `/mnt/user/appdata/...`) - this bypasses FUSE entirely and keeps the faster WAL mode.

- **Reduced log noise from SNMP monitoring** - Interface rejection messages during SNMP polling moved from Debug to Trace level.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.16

More improvements for upstream discovery and monitoring. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **AT&T transit probe** - New trace endpoint surfaces AT&T (AS7018) as a transit ASN during upstream discovery
- **Border router detection** - Discovery now walks each individual trace to detect where traffic exits the access ISP, catching multiple border routers when the ISP peers through different exits for different transit providers
- **Multi-hop transit candidates** - Up to 3 nearest responding hops per transit ASN proposed as candidates, with verified RTT shown
- **Target naming** - All targets follow a consistent `<Org> <PTR-derived-name>` format. Corporate suffixes stripped from ASN org names. User-edited names persist across re-discovery.
- **PTR resolution** - Explicit PTR lookup on proposed transit IPs, so Windows users get meaningful hostnames too
- **Split review UI** - Transit networks and path-end Internet hosts shown in separate sections with editable labels
- **DB reconciliation** - Existing targets matched on re-discovery: enabled targets pre-checked, disabled ones stay unchecked, unreachable targets clearly disabled
- **Access technology preserved** - Your selection carries forward across re-discovery runs

## Performance Tweaks

- **MongoDB on SSD data loss fix** - Stale-data detection now uses WiredTiger.turtle (written on every checkpoint) instead of WiredTiger (written once at creation), preventing unnecessary re-migrations that could lose data. Thanks to @coreclk (#704).

## Fixes

- **Fabric throughput** - Fixed ingress/egress calculation on new Live Dashboard panel that was only computing for the gateway instead of all fabric devices
- **Navigation guard** - Unsaved discovery warning now only fires when leaving the Network Performance tab, and clears immediately after saving
- **Status indicator min-width** - Prevents dot indicators from collapsing in flex layouts

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.15

More improvements for monitoring and network tools. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Dashboard

- **Live View panel** - New dashboard card that embeds the live 2D or 3D topology map alongside WAN rates, latency stats, and gateway health. Disabled by default; enable and toggle between 2D/3D in dashboard edit mode.

## Network Tools

- **WAN interface selection** - On multi-WAN gateways, a new dropdown lets you bind ping and traceroute to a specific WAN link by friendly name (e.g. "Comcast Cable (WAN1) - eth4"). Useful for isolating per-WAN latency and path.
- **Gateway SSH credential fix** - Probes from the gateway vantage now use gateway-specific SSH credentials instead of generic UniFi SSH creds, fixing auth failures on sites where the two differ.
- **Traceroute auto-install** - If traceroute isn't installed on the gateway, it's installed automatically via apt on first probe attempt.

## Fixes

- **Traceroute probe count** - Fixed the output parser showing doubled probe counts on successful hops (e.g. "3 / 6" instead of "3 / 3").
- **Live View mobile UX** - Touch interaction fixes, responsive layout improvements, iOS orientation change handling, and scroll behavior tuned for tablet landscape for the 2D/3D topology maps.
- **ONT/Cellular stats panels** - Fixed font-size override on ONT model display and centered metric rows in WAN panels.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.14

Monitoring improvements and chart polish. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **L2 neighbor as first-mile target** - Upstream discovery now proposes the gateway's directly connected L2 neighbor (OLT on GPON, CMTS on DOCSIS, BNG on PPPoE) as a monitoring target. Useful on GPON where the OLT is L2-transparent and invisible to traceroute but still responds to ICMP. Reachability check auto-disables it if it doesn't respond.
- **ISP RTT shows nearest hop** - The ISP RTT stat card and globe label now pick the lowest latency across all access hop targets instead of the deepest one, giving a better read on first-mile health.
- **Link rate gap fix** - Fixed intermittent zero-rate gaps on live map links caused by SNMP counter refresh lag vs poll cadence. Rates no longer show a sawtooth pattern.
- **SNMP health fallback** - Devices where SNMP is configured but doesn't return health OIDs (e.g. USW-Flex-XG) now get CPU/memory from the UniFi API instead of silently dropping the data.
- **WAN link labels at lower threshold** - WAN/transit flow labels now appear at 500 Kbps instead of 1 Mbps on both 2D and 3D maps.

## Charts

- **33-color chart palette** - New chart palette (Observable 10 + Tableau + D3 Paired) replaces the old 6-color rotation. All color pairs are perceptually distinct, and devices keep the same color across tabs and restarts.
- **Ctrl+Click filter badges** - Hold Ctrl (Cmd on Mac) when clicking a chart filter badge to toggle that single series. Normal click still does solo/show-all. Applied across Latency, Device Stats, SFP, WAN Speed Test, and Threat Dashboard.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.13

More monitoring improvements. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **Differential SNMP polling** - The SNMP poller now skips OID walks whose cached data hasn't expired. Traffic counters are walked every 5s, oper status and error counters every 30s, and static metadata (interface names, speeds) every 300s. Reduces per-device SNMP requests by ~60%, which adds up on larger fabrics with many switches.
- **Poller instance caching** - The SNMP poller is reused across polling cycles instead of being rebuilt every 5 seconds, preserving the V3 discovery cache and per-device state.
- **SNMP failure learning for all tiers** - Medium and slow polling tiers now skip devices that don't speak SNMP (like USW-Flex-Mini), matching the fast tier's existing behavior. Eliminates repeated timeouts against non-SNMP devices.
- **Per-device SNMP setup guidance** - The monitoring setup wizard and status page now explain that SNMP must be enabled on each UniFi device individually (Settings > SNMP > set Location or Contact), not just the global Console setting.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.12

Hotfix for v1.17.11. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **SNMP uptime fix** - Device uptime was always showing 0h in tooltips. The SNMP TimeTicks value wasn't being parsed correctly from the formatted string. Now extracts raw ticks directly, and uptime is included in historic playback.
- **Port rate data restored** - A device cache change in v1.17.11 caused port rate deltas to compute as zero most of the time, killing switch throughput data. Reverted to the original 4s cadence (the upstream API cache handles call reduction).
- **Historic playback performance** - Rewrote historic queries to skip InfluxDB's aggregateWindow and pivot (unnecessary at native 5s cadence), and added a 5-minute result cache so consecutive playback ticks don't re-query. Sustained InfluxDB CPU during playback drops from ~40% to near-zero between cache fills.
- **Scrubber fixes** - Fixed play button auto-pausing after scrub, historic-to-live transition flicker, scrub-during-playback not stopping the timer, and playback jumping backward after fast arrow scrubbing.
- **2D keyboard parity** - Arrow keys, Shift acceleration, and Space play/pause now work when the 2D scrubber is focused.
- **2D layout polish** - Tighter horizontal spacing, longer device name labels (24 chars), longer client name labels (32 chars), ISP expected rates in italic.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.11

More monitoring improvements and a new topology view. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **2D LAN Topology Flow Map** - A new interactive hierarchical map on the Live View tab showing your full network topology with live throughput rates, device health, and client connections. Pan, zoom, and hover for details.
- **Device health for non-SNMP devices** - Devices without SNMP (Flex Mini, devices with SNMP toggled off) now show CPU, memory, and temperature on Device Health charts, sourced from the UniFi API.
- **Switch temperature monitoring** - Switch temps now appear on the temperature chart. SNMP doesn't report switch temps, so these come from the UniFi API automatically.
- **Wired client throughput** - Wired clients behind non-SNMP switches now show live throughput on the 2D map, with InfluxDB storage for historic playback.

## WiFi Optimizer

- **Gateway-only console fix** - UDM-Beast, UDM-Pro, UDM-SE, and EFG were sometimes misclassified as access points when connected through a WAN Switch. These rack-mount consoles now always stay classified as gateways.

## Fixes

- **API call optimization** - Reduced redundant UniFi API device calls from ~7/min to ~2/min with a response cache. Network-only fetches save over 500 KB per call by skipping unnecessary device and client data.
- **Container startup hang** - Stale migration locks from interrupted startups are now cleared automatically, preventing the container from hanging on restart.
- **3D map stability** - Guard against NaN geometry when device placement data contains invalid coordinates.
- **Docker healthcheck** - Start period increased from 40s to 120s to accommodate larger databases during migration.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.10

More monitoring fixes. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **Device health charts now show all monitored devices** - Devices with latency probing disabled (manually or automatically) were missing from the temperature, CPU, and memory charts. Health data comes from SNMP, not latency probes, so these charts should always be visible regardless of latency settings.
- **Flex 2.5G-8 latency probing disabled by default** - USW-Flex-2.5G-8 switches don't respond reliably to ICMP latency probes, which generated noisy data. New Flex 2.5G targets now auto-discover with latency off, and existing ones are automatically migrated on upgrade.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.9

Self-Hosted Network Monitoring reliability and live 3D map improvements. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **SNMP resilience** - a transient SNMP error on one interface no longer zeroes all interface counters for the entire device. The poller now preserves partial data when a walk encounters a bad response, and recovers on the next cycle.

- **SNMP exclusion recovery** - devices excluded from SNMP polling (after consecutive failures) are now retried after 1 hour instead of staying excluded until app restart. The failure threshold was also raised from 3 to 10 consecutive failures to avoid false exclusions during brief outages.

- **PPPoE WAN throughput** - WAN rate lookups now fall back to the logical uplink interface when the physical port has no active SNMP counters, fixing missing WAN throughput on PPPoE connections.

- **Trunk link live rates** - switch-to-switch uplink links now update on the 5-second SNMP cadence instead of lagging behind and bursting every 30 seconds. The live tick reads per-port SNMP rates directly instead of a device-level aggregate that was never written for switches.

- **Port alias filter fix** - the SNMP interface filter was dropping any port whose alias starts with "Lo" (e.g., "Loft Lower", "Lobby") because the loopback filter used a prefix match on "lo". Rebuilt the filter from actual device data to use exact matches for kernel defaults and safe prefixes for bridges.

- **Upstream Discovery ping check** - discovered upstream targets are now pinged before being proposed, filtering out unreachable hops.

- **Upstream Discovery guidance** - the Live View now guides users to run Upstream Discovery when ISP or transit targets aren't configured, with a navigation guard to prevent losing unsaved results.

- **Packet Loss Events false positives** - the loss event navigator no longer finds old data from disabled/paused targets.

- **"Last verified" showing "just now"** - fixed a timezone bug on non-UTC servers where the relative time display always showed "just now" for old timestamps.


## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.8

More fixes for monitoring and the 3D map. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Monitoring

- **WAN speed now shows on UDM gateways** - Live stats cards were missing WAN Download/Upload on UDM-Pro, UDM-SE, and UDM-Pro-Max because SNMP reported hardware descriptions instead of Linux interface names for the physical NICs. The SNMP poller now prefers ifName when it's a real interface name and the alias isn't.
- **Gateway type filter expanded** - The WAN interface extraction now uses the canonical gateway classification, picking up UCG and USG devices that were previously skipped.
- **SNMP re-detection on page load** - The Monitoring page now re-detects SNMP settings every time you visit it, avoiding stale false positives (e.g., showing SNMP v3 when the device only supports v2c).

## 3D Map

- **Live scrubbing** - The 3D map and stat cards now update as you drag the timeline scrubber, not just when you release it.
- **Arrow key scrubbing improvements** - Better UX for arrow key scrubbing with hold-to-accelerate and Shift for fast scrub.

## Fixes

- **GeoLite2 database updates no longer fail** - Downloads now extract to a staging file and swap into place after closing the reader, preventing file-in-use errors.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.7

More DNS audit improvements and a fix for missing monitoring data and intermittent errors. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Security Audit

- **NextDNS CLI detection** - The audit now recognizes NextDNS CLI as a known DNS provider alongside Pi-hole and AdGuard Home. If your LAN DNS points to a local NextDNS CLI instance, the audit identifies it automatically and treats it as a trusted provider (no score penalty). Thanks to @jedis00 for the contribution (#655).
- **IP-based DoH/DoH3 blocking detection** - Firewall rules that block DoH by destination IP (via IP groups or inline IP lists) are now recognized. This is a common deployment pattern on UniFi gateways, especially for users who prefer IP-based rules over domain or DPI-app targeting. Thanks to @jedis00 (#656).
- **Stricter DoH provider matching** - DoH block rules now require coverage of all four major providers (Cloudflare, Google, Quad9, OpenDNS) to receive credit. Previously, a rule blocking just one or two providers could satisfy the check. This eliminates false positives from partial blocks and better reflects what a comprehensive DoH-bypass prevention setup looks like.

## Fixes

- **Database reliability after config import** - Importing a configuration backup could leave the database in DELETE journal mode instead of WAL, which could cause missing monitoring data, intermittent errors, or other seemingly random issues. The app now enforces WAL mode on every startup.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.6

Important performance fix for SNMP monitoring. When we ported the monitoring stack from our internal tooling, the batched SNMP APIs didn't make it over - so the poller was doing individual round-trips for every OID on every interface. If you have monitoring enabled, this release significantly reduces CPU and memory usage. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Monitoring

- **Fix N+1 SNMP polling** - The SNMP poller was issuing ~26 individual GET requests per interface per poll cycle, each blocking a thread pool thread on a UDP socket. Replaced with batched multi-OID GET (one packet for scalar metrics) and GETBULK walks (one walk per counter column). Static interface metadata (description, name, speed, type) is now cached for 60 seconds so only counters are re-walked on each tick. CPU usage drops substantially and working set drops from ~744 MB to ~310 MB.

- **V3 discovery cache** - SNMP v3 engine discovery is now cached for 60 seconds instead of re-running on every request.

- **Filter chipset pseudo-interfaces** - Qualcomm radio USB descriptors ("Device 17cb:1109" etc.), MII register, and traffic equalizer interfaces are now excluded from monitoring. These reported meaningless counter values that produced garbage throughput rates.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.5

More improvements to Self-Hosted Network Monitoring, faster traceroutes, and a community contribution for audit rules. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Self-Hosted Network Monitoring

- **Multi-WAN 3D map** - All active WANs now render as separate access globes with their own live throughput rates, speed test results, and friendly names from your UniFi Network configs.
- **WAN detection overhaul** - The upstream tracer now reads the device's wan1...wan6 objects directly instead of relying on port_table.is_uplink, which may not be set for PPPoE, VLAN-tagged, or GRE tunnel connections. Fixes #651.
- **Faster traceroute probes** - Reduced per-hop timeout and probe count so traces complete within the deadline even on paths with silent intermediate hops.
- **Access technology selector** - Set your access network technology (GPON, DOCSIS, Active Ethernet, etc.) during upstream discovery review.
- **Target deduplication** - Re-running upstream discovery no longer creates duplicate monitoring targets.
- **Right-click WAN globe** - Context menu navigates directly to upstream discovery.
- **Historic playback per-WAN** - Historic mode now resolves rates per-WAN. Speed test lookback extended to 30 days.
- **Timeline controls** - 10x scrubber resolution, arrow key scrubbing (shift for 10x), spacebar pause/play, 0.5x playback speed.
- **WASD sensitivity** - Reduced ~33% for smoother camera control.

## Security Audit

- **Mirror-port awareness** - Port-evaluating audit rules now skip mirror/span ports, avoiding false positives on monitoring ports. Thanks @jedis00! (#650)

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.4

More 3D Live Map work - buildings from your Wi-Fi Signal Map floor plans now render in 3D with material textures, and all device types can be repositioned.

## Self-Hosted Network Monitoring

- **3D floorplan buildings** - Floor plan buildings render on the 3D map with walls, floor planes, and pitched roofs. Wall materials match what you set in the Wi-Fi Signal Map with procedural textures (brick, siding, wood, concrete, glass, doors, windows). Interior and exterior faces render differently based on winding direction
- **WAN globe** - Wireframe lat/lng globe replaces the old cloud shapes for internet nodes
- **Device repositioning** - All device types can now be right-click repositioned, including Wi-Fi and wired clients
- **Overlay and camera persistence** - Toggle states and camera position save across sessions
- **RTT precision** - 3 decimal places in the statistics table, 2 on stat cards
- **Faster ping bursts** - 0.1 s interval on macOS, reduced process concurrency to mitigate a .NET 10 ARM64 runtime bug

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.3

More monitoring improvements - this time for the Live View timeline. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Monitoring

- **Historic playback for stat cards** - The stat cards above and below the 3D map (WAN rates, latency, gateway health, fabric load) now reflect the timeline position during playback, showing point-in-time values from InfluxDB instead of only live data
- **Full map data during playback** - The 3D map now shows correct historic data for all link types during playback, including uplinks, WAN, mesh backhaul, wired clients, and switch-behind-mesh-AP links. Node badges show historic CPU, memory, temperature, and fabric rates. Cloud stats show historic latency.
- **Playback speed control** - +/- buttons let you adjust playback speed from 1x (real-time) through 1440x, with the rate displayed between the buttons
- **Growing scrubber window** - The timeline's left edge is anchored at page load, so the window grows as you leave the page open instead of dropping older time periods
- **Historic badge** - Click the "Historic" badge to snap back to live. Tooltip only appears when in historic mode.
- **Investigation timestamps** - Packet loss and SFP anomaly investigation results now include the local date and time in parentheses alongside the relative "19h ago" format
- **GetWansAsync performance** - The WAN port table structure is now cached for 30 seconds instead of hitting the UniFi controller API on every 2-second live poll

## Fixes

- **SNMP concurrency limit** - Fast-tier and medium-tier SNMP polls previously fanned out to all devices with no concurrency limit, which could overwhelm the .NET runtime on macOS native installs. Now bounded to 8 concurrent SNMP operations across all tiers.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.2

More monitoring upgrades. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Monitoring

- **Tabbed navigation** - Monitoring is now organized into five tabs: Live View, Network Performance, Device Stats, SFP Stats, and Setup. Each tab mounts/unmounts its charts independently so switching is fast and resource-friendly.
- **Live View stat cards** - Real-time summary cards showing WAN download/upload (from SNMP), gateway RTT and packet loss, ISP and transit mean latency, gateway CPU/memory/temperature, and total fabric ingress/egress throughput.
- **Statistics table** - Per-target mean, min, max, P95, and P99 for RTT plus mean and max for loss, rendered below the latency charts. Updates with the selected time range and badge filters.
- **WAN throughput chart** - When viewing ISP, Transit, or Internet latency, a third chart shows summed WAN interface throughput over the same time window so you can correlate latency spikes with traffic patterns.
- **Packet loss investigation** - A "Packet Loss Events" button finds the most recent 1-minute-averaged loss event across all WAN targets and navigates the chart to it. Back/forward arrows step through events chronologically.
- **SFP threshold alerts** - New alert events for PON RX power below -25 dBm, TX power above 4 dBm, and temperature above 75 C (87 C for non-PON). Default rules auto-created on startup. Hysteresis prevents flapping.
- **SFP anomaly investigation** - Similar to packet loss, finds the most recent SFP temperature or signal anomaly and jumps the chart to it.

## Setup & UX

- **InfluxDB recovery flow** - When the InfluxDB connection fails (expired token, unreachable), the Setup tab now shows "Update Token" (links to Settings) and "Re-run Setup" (re-provisions inline) buttons instead of requiring manual navigation.
- **Wizard improvements** - The status card updates immediately when provisioning succeeds; Continue just collapses the wizard panel. Token field unlocks the provision button on input, not blur. Password managers no longer autofill the token field.
- **Tab availability after restart** - Tabs are available immediately based on persisted config, no waiting for health checks to complete. Setup tab auto-selects when there's a known error.

## Other

- **Event catalog** - The Alerts Event Type Patterns dialog now lists all monitoring events (target offline/recovered/sustained loss, SFP thresholds) and WAN data usage events.
- **Component extraction** - Latency Targets and SFP Modules cards extracted into standalone Razor components.
- **Chart cleanup** - Removed fullscreen coupling from chart JS modules (tabs handle lifecycle). Category switching preserves the selected time window. Popover inputs stay in sync on preset changes.
- **Upstream tracer** - Renamed "Access hop" to "ISP hop" for clarity.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.1

More monitoring polish. See [v1.17.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.17.0) for what's new in v1.17.0+

## Monitoring

- **SFP management** - All detected SFP modules now visible on the Monitoring page with controls to add or remove them from monitoring, and to tag modules as PON or standard SFP. Collapsible table with pagination, sorted by device IP.
- **SFP time-series charts** - RX/TX optical power and temperature charts for monitored SFPs, with the same date/time filtering and module selector badges as the latency and device health charts. Defaults to a 24-hour window.
- **Manual latency targets** - Add custom latency targets with configurable name, address, type (Custom, Internet, ISP, Transit), probe mode (ICMP or TCP), and polling interval.
- **Per-target probe cadence** - Change the polling interval on any latency target directly from the table (2 s to 5 m).
- **Chart polling optimization** - All chart modules now pause data fetching when scrolled out of view or when the 3D map is fullscreen, and catch up immediately when visible again. Reduces unnecessary API calls and fixes the stutter caused by background chart refreshes competing with the WebGL renderer.
- **GPON Rx power range** - Corrected the displayed healthy range from -3 to -25 dBm to the actual ITU-T spec range of -15 to -25 dBm typical.
- **Dashboard ONT Stats** - Now shows only PON modules (GPON / XGS-PON), not regular SFPs that happen to be monitored.
- **Aggregate window scaling** - InfluxDB queries now scale proportionally (~150 data points) regardless of time range, preventing browser memory issues on very wide custom date ranges.

## Fixes

- **Negative packet loss** - Duplicate ICMP replies no longer produce negative loss percentages. The parser now clamps received count to never exceed sent.
- **3D map WASD navigation** - Keyboard shortcuts no longer fire while typing in input fields.
- **Button tooltips** - Clicking a button no longer triggers its tooltip; tooltips are hover-only on all buttons.
- **Latency chart mobile layout** - Time range controls (arrows + presets) now wrap as a unit on narrow screens instead of splitting apart.
- **Input validation** - Manual latency target addresses are validated as IP or hostname before saving.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.17.0

The big one. Full time-series network monitoring with a 3D real-time traffic visualization, latency and device health charting, and automated upstream path discovery. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what came before.

## What's New

- **Network Monitoring** - SNMP-based polling with InfluxDB 2.x storage. Interface counters, device health, latency probes, SFP optical levels, and WiFi client snapshots - all with configurable retention and a setup wizard that handles bucket and token provisioning automatically.
- **3D LAN Flow Map** - Real-time Three.js visualization of your entire network topology with directional particle-flow traffic. WASD navigation, fullscreen mode, double-click any client to open their performance dashboard. Filter by band, network, or search by name.
- **Upstream Path Discovery** - Automated traceroute-based discovery of your ISP's access infrastructure, transit networks, and internet service endpoints. Identifies your OLT/CMTS, ISP edge routers, and transit ASNs with both ICMP and UDP probes.
- **SFP/ONT optical monitoring** - Live RX/TX power, temperature, voltage, and bias current for PON SFP modules. Auto-detects GPON vs XGS-PON from a database of common modules (Calix, Zyxel, Nokia, Leox, ODI, SourcePhotonics, and more). Shows a 2.5 Gbps upgrade hint for GPON modules on UCG/UXG-Fiber gateways.

## Latency & Packet Loss

- Time-series RTT and packet loss charts across four target categories - LAN fabric, ISP access hops, transit networks, and internet services
- Per-target filter badges with solo-click UX
- Time range presets (15m to 30d), shift arrows to pan the window, and a custom date range picker
- Sub-15 ms query performance via InfluxDB tag-indexed queries

## Device Health

- Temperature, CPU, and Memory charts per network device
- Gateway temperature via LM-SENSORS SNMP OID
- AP CPU collection via hrProcessorLoad walk (ssCpuIdle not supported on APs)
- Memory calculation excludes cache to show actual usage
- Dashboard device cards show live CPU, memory, and temperature at a glance

## Security Audit

- **DNS VIP support** - New TrustedDnsRedirectTargets setting lets operators allowlist virtual IPs (keepalived, HAProxy, anycast) as valid DNAT redirect targets. Thanks to @jedis00 for the contribution.

## Fixes

- **Firmware 5.1.12** - Bumped max supported firmware
- **Reverse proxy docs** - Clarified .env configuration for reverse proxy setups
- **Settings defaults** - InfluxDB bucket defaults now match the setup wizard
- **API endpoint refactor** - Moved from inline Program.cs to Endpoints/*.cs modules

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.11

Multiple WAN speed test server support and smarter Config Optimizer checks. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## Client WAN Speed Test

- **Multiple external speed test servers** - You can now configure more than one external OpenSpeedTest server in Settings. The speed test page shows a dropdown when you have multiple, with a configurable default.
- **Speed, Latency, and Jitter charts** - New tabbed charts with per-server series, a time slider from 1 hour to all time, and click-to-scroll from chart points to results in the table.
- **Server filter** - Filter the history table and charts by server, alongside the existing device filter.

## Config Optimizer

- **Trunk ports excluded from Flow Control check** - Ports connecting switches and/or gateways on both sides are no longer flagged when Flow Control is disabled. Disabling FC on high-speed inter-switch links is common and often optimal. Port profiles with "trunk" in the name are also excluded.

## Threat Dashboard

- **IPS v2 detection fix** - Sites running IPS v2 now correctly show threat data. Previously, a successful v2 response was being ignored in favor of the v1 endpoint. Thanks to @jedis00 for the fix!

## Performance Tweaks

- **Fan control standby PWM reverted to stock** - Left at the factory default (20) since the standby role isn't fully understood.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.10

Fixes and a navigation improvement. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## WAN Steering

- **Promoted to top-level nav item** - WAN Steering now has its own icon in the sidebar instead of being nested under Adaptive SQM.

## Config Optimizer

- **SQM firmware regression warning** - UCG-Fiber, UXG-Fiber, UCG-Max, and UXG-Max on firmware newer than 5.0.10 with WAN speeds above 500 Mbps now get a performance suggestion. SQM download throughput regressed to ~800 Mbps or less on these models with recent firmware.

## Fixes

- **Threat Dashboard client name resolution** - The UniFi API returns device fingerprinting fields as floats (e.g. `4.0` instead of `4`), which broke client list deserialization. The JSON converter now handles float-typed numbers.
- **WiFi Optimizer propagation data loading** - Fixed an error that occurred when the Blazor circuit ended while background health evaluation was still running.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.9

More audit fixes for advanced network setups. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+.

## Security Audit

- **L3 switch-routed VLAN support** - Networks routed by a switch (instead of the gateway) are now properly included in the audit. Previously, enabling L3 switching on a VLAN would cause it to disappear from the audit entirely, leading to false positives for cameras and missing firewall rule checks.

- **Inter-VLAN routing network excluded** - The system "Inter-VLAN routing" network (used internally by UniFi for L3 switching) is no longer shown in the Network Reference list or treated as a user network.

- **PPSK subnet mismatch false positives fixed** - Devices on PPSK SSIDs (where the AP assigns VLANs by password) no longer trigger incorrect "VLAN Subnet Mismatch" warnings when UniFi temporarily reports the wrong network assignment.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.8

More fixes and improvements. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## Security Audit

- **Cellular WAN DNS false positive fixed** - The DNS audit no longer flags cellular WAN interfaces (U5G, LTE modems) for missing static DNS. UniFi doesn't allow DNS configuration on cellular WANs, so the warning was a false positive.

## Wi-Fi Optimizer

- **Roaming Assistant reads SSID-level settings** - Newer UniFi Network versions moved Roaming Assistant from per-AP radio settings to per-SSID WLAN config. The optimizer now checks SSID-level settings first, with a fallback to per-AP for older controller versions. Supports both 5 GHz and 6 GHz bands.

## Fixes

- **IPv6 binding support** - The app now binds to both IPv4 and IPv6 interfaces instead of IPv4 only. Users on IPv6-only or dual-stack networks can now reach the web UI without extra configuration.
- **syslog-ng persist file moved to tmpfs** - The volatile log tweak now also redirects syslog-ng's persist file from eMMC to tmpfs, reducing unnecessary flash writes on UniFi gateways.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.7

More device support updates. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## Product Catalog

- **UDM-Beast support** - Added the new Dream Machine Beast (14-port, 25 Gbps rack console) to the product database with device icon
- **7 additional new products** - Added EAV-24-PoE, EAVAGG, EAVBRIDGE, ENVR-Core, U-AirWire, and gen2 hardware revisions for USW-Lite-16-PoE and USW-24-PoE from Ubiquiti's latest public.json catalog

## Performance Tweaks

- **Firmware gate bumped to UniFi OS 5.1.11** - PerfTweaks deployment now supported on the latest firmware

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.6

More Zyxel GPON stick compatibility fixes. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## SFP Tweaks

- **Recommend V2.50 firmware for Zyxel PMG3000-D20B** - The V1.00 firmware branch has an incomplete auto-negotiation state machine that can fail to converge at 2.5 G after host reboots. V2.50 fixes this and defaults to 2.5 G out of the box - no manual SFP configuration needed. The compatibility dialog now leads with this recommendation and links to the community firmware archive.
- **Fix Zyxel lanpcs command parameters** - Corrected the `onu lanpcs` command for V1.00 users who can't upgrade (parameter and frame size fixes based on firmware RE findings). The V1.00 workaround is still available but collapsed by default.
- **General GPON stick guidance** - Added a note that firmware upgrades may help other Lantiq and Realtek-based sticks with similar auto-negotiation issues.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.5

More SFP tweaks improvements and a Wi-Fi Optimizer fix. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## SFP Tweaks

- **Boot scripts wait for carrier before loading module** - SFPs like the Zyxel PMG3000 need ~15 seconds after boot to configure their SerDes for 2.5 G auto-negotiation. The boot scripts now wait up to 90 seconds for a 1 G link before loading the SGMII+ module, avoiding a race condition that could leave the link down. If no link appears (e.g., the SFP is hard-locked at 2.5 G), the module loads anyway. The script also backgrounds itself so it doesn't block other on_boot.d scripts.
- **Carrier wait status in UI** - After deploying or rebooting, the tweak card now shows an informational note explaining the link wait period instead of immediately showing an error state.
- **Zyxel frame size corrected** - Updated the `onu lanpcs` command in the Zyxel compatibility instructions to use frame size 9990 instead of 1518.

## Wi-Fi Optimizer

- **Channel Issues tab shows full details** - Issue entries on the Channel Issues tab now show their detail text, matching the behavior of the main audit issues list.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.4

More fixes for the SFP SGMII+ patch and Client Performance page. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## Performance Tweaks

- **GPON stick pre-flight instructions** - The SFP tweak cards now include a compatibility dialog with step-by-step instructions for sticks that won't negotiate 2.5 G cleanly with the UniFi host. Includes Zyxel PMG3000-D20B-specific commands for configuring auto-negotiation and persisting across reboots.

## Client Performance

- **Retry button actually retries** - The Retry button on "Device Not Found" and "Device Offline" screens now does a full page reload so it picks up your current IP. Previously it would retry within the same session, which couldn't detect a new IP after switching networks (e.g., from cellular to Wi-Fi).

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.3

Patch release for Performance Tweaks. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+

## Performance Tweaks

- **Fixed SSD usage display on UniFi OS v5.1+** - The MongoDB SSD status check used a path pattern that only matched old-style `/volume1` mounts, not the `/volume/<uuid>/` structure introduced in UniFi OS 5.1.
- **SFP+ tweak count no longer inflated** - Port 6 and Port 7 SFP+ patches are mutually exclusive for now, so the Active Tweaks counter counts them as a single slot instead of showing 2.
- **Clarified firmware/reset survival table** - Factory reset row now accurately states that boot scripts and custom modules will be wiped, with SSD data depending on reset options. OS upgrade action points to the status indicators rather than a manual CLI check. Table scrolls horizontally on mobile.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.2

Two additions - SFP+ Port 6 support for Performance Tweaks and a udm-boot safety check for WAN Steering. See [v1.16.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.16.0) for what's new in v1.16.0+.

## Performance Tweaks

- **SFP+ Port 6 (eth5) SGMII+ 2.5 G support** - The SGMII+ patch now supports both SFP+ ports on the UCG-Fiber and UXG-Fiber. Port 6 appears as its own card above the existing Port 7 card, with the same status checking, deploy, and remove flow. The two patches are mutually exclusive - each module independently saves and restores the MAC sync polling loop's port bitmap, so loading both would corrupt the restore state. The UI blocks deployment when the other port's patch is active and explains why.

## WAN Steering

- **UDM Boot status check** - WAN Steering now checks whether udm-boot is installed and shows a warning with a one-click install button when it's missing. Without udm-boot, the boot script that restores iptables rules won't run after a reboot or firmware update, silently breaking WAN Steering.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.1

Two fixes for Performance Tweaks.

- **SFP compatibility note for GPON sticks** - Added a warning on the SFP+ 2.5G SGMII+ Patch card noting that Zyxel PMG3000-D20B support is being tested, and that other GPON sticks may not negotiate 2.5G cleanly with the UniFi host. Feel free to try the patch, but be prepared to remove it if the link doesn't stabilize.
- **Fixed CRLF in perf tweak scripts on Windows** - Shell scripts embedded in the Windows MSI could be deployed with Windows line endings, breaking execution on the gateway. Scripts are now normalized to Unix line endings before deploying.

## What's New

For users upgrading from v1.15.0, here's what landed in the v1.15.x patches:

- **External WAN Speed Test Server** - Settings-driven deployment with a ready-to-copy deploy command, interactive deploy script with `--update` mode, and accurate HTTPS browser guidance.
- **SQM monitor reliability** - Replaced netcat HTTP server with busybox httpd, fixing a race condition that caused ~30 watchdog restarts per hour and hammered eMMC.
- **GPON/XGS-PON afternoon relief** - Congestion profiles model the 3-5 PM commute gap, and baselines interpolate at 15-minute intervals for smoother rate transitions.
- **WAN speed test throughput** - Raised TCP autotuning ceilings and enabled BBR congestion control in the speedtest container, fixing single-stream throughput caps on high-RTT links.
- **WAN link speed override** - Override auto-detected WAN port speed in SQM config for SFPs that report lower than actual.
- **VLAN-tagged and GRE WAN interfaces** - WAN Steering now discovers WANs on VLAN-tagged interfaces and GRE tunnels from LTE/5G modems.
- **Filter-to-device toggle** - Click the funnel icon next to any device in speed test history tables to filter results to that device.
- **UniFi OS Server compatibility** - Fixed string-typed integers in network config responses that broke Config Optimizer, Device SSH Test, and Adaptive SQM on some consoles.
- **Speedtest container BBR fallback** - Container now boots cleanly on kernels without the BBR module (Synology, QNAP, some Proxmox/LXC).

## Performance Tweaks

- **New gateway optimization system** - Deploy and monitor optimizations on UCG-Fiber, UXG-Fiber, and UCG-Max directly from the UI. Four tweaks: fan control PID tuning for earlier fan engagement, MongoDB offload from eMMC to NVMe SSD with automated backup, journald volatile logging with syslog-ng eMMC route disabling, and SFP+ 2.5G SGMII+/HSGMII kernel patch for GPON ONT modules. Each tweak knows which gateway models it supports.
- **On-demand health checks and safe deploy** - SSH-based health checks show fan speeds, CPU temps, bind mounts, SFP registers, and eMMC routes. Deploy confirmation with backup verification and warranty acknowledgment. Boot script version checking with one-click updates. Firmware gating through 5.1.10.
- **Removal and cleanup** - Every tweak has a proper removal path with confirmation: SDB stock reset for fan control, clean MongoDB SSD-to-eMMC migration, config restoration for journald/syslog-ng, and kernel module unload for SFP.

## Config Optimizer

- **Flow Control consistency check** - Flags individual switch ports and port profiles that have Flow Control explicitly disabled when the global setting is enabled. Helps catch accidental overrides that can cause packet loss on trunk links.

## Adaptive SQM

- **Configurable speedtest boot delay** - Optional per-WAN delay before the first speedtest after gateway boot. Useful for connections that take time to stabilize after a reboot - Starlink, cellular modems, GPON/XGS-PON SFP ONTs that need time to negotiate with the OLT.

## Security Audit

- **Improved UNAS detection** - UNAS devices share Ubiquiti OUI prefixes with Protect cameras, which made the MAC-based detector misclassify them. Now uses the V2 device API's drive_devices array to positively identify NAS devices at highest detection priority.
- **Cloudflare IP list tolerance** - Users who add a few personal management IPs alongside Cloudflare ranges in a port forward restriction were getting a misleading "consider restricting to Cloudflare IPs" recommendation. Now tolerates up to 10 individual host IPs without losing the "properly restricted" classification.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.16.0

v1.16.0 introduces the Performance Tweaks system - deploy and monitor gateway optimizations directly from the UI. Plus Flow Control consistency checking, configurable SQM boot delays, and improved device classification.

## What's New

For users upgrading from v1.15.0, here's what landed in the v1.15.x patches:

- **External WAN Speed Test Server** - Settings-driven deployment with a ready-to-copy deploy command, interactive deploy script with `--update` mode, and accurate HTTPS browser guidance.
- **SQM monitor reliability** - Replaced netcat HTTP server with busybox httpd, fixing a race condition that caused ~30 watchdog restarts per hour and hammered eMMC.
- **GPON/XGS-PON afternoon relief** - Congestion profiles model the 3-5 PM commute gap, and baselines interpolate at 15-minute intervals for smoother rate transitions.
- **WAN speed test throughput** - Raised TCP autotuning ceilings and enabled BBR congestion control in the speedtest container, fixing single-stream throughput caps on high-RTT links.
- **WAN link speed override** - Override auto-detected WAN port speed in SQM config for SFPs that report lower than actual.
- **VLAN-tagged and GRE WAN interfaces** - WAN Steering now discovers WANs on VLAN-tagged interfaces and GRE tunnels from LTE/5G modems.
- **Filter-to-device toggle** - Click the funnel icon next to any device in speed test history tables to filter results to that device.
- **UniFi OS Server compatibility** - Fixed string-typed integers in network config responses that broke Config Optimizer, Device SSH Test, and Adaptive SQM on some consoles.
- **Speedtest container BBR fallback** - Container now boots cleanly on kernels without the BBR module (Synology, QNAP, some Proxmox/LXC).

## Performance Tweaks

- **New gateway optimization system** - Deploy and monitor optimizations on UCG-Fiber, UXG-Fiber, and UCG-Max directly from the UI. Four tweaks: fan control PID tuning for earlier fan engagement, MongoDB offload from eMMC to NVMe SSD with automated backup, journald volatile logging with syslog-ng eMMC route disabling, and SFP+ 2.5G SGMII+/HSGMII kernel patch for GPON ONT modules. Each tweak knows which gateway models it supports.
- **On-demand health checks and safe deploy** - SSH-based health checks show fan speeds, CPU temps, bind mounts, SFP registers, and eMMC routes. Deploy confirmation with backup verification and warranty acknowledgment. Boot script version checking with one-click updates. Firmware gating through 5.1.10.
- **Removal and cleanup** - Every tweak has a proper removal path with confirmation: SDB stock reset for fan control, clean MongoDB SSD-to-eMMC migration, config restoration for journald/syslog-ng, and kernel module unload for SFP.

## Config Optimizer

- **Flow Control consistency check** - Flags individual switch ports and port profiles that have Flow Control explicitly disabled when the global setting is enabled. Helps catch accidental overrides that can cause packet loss on trunk links.

## Adaptive SQM

- **Configurable speedtest boot delay** - Optional per-WAN delay before the first speedtest after gateway boot. Useful for connections that take time to stabilize after a reboot - Starlink, cellular modems, GPON/XGS-PON SFP ONTs that need time to negotiate with the OLT.

## Security Audit

- **Improved UNAS detection** - UNAS devices share Ubiquiti OUI prefixes with Protect cameras, which made the MAC-based detector misclassify them. Now uses the V2 device API's drive_devices array to positively identify NAS devices at highest detection priority.
- **Cloudflare IP list tolerance** - Users who add a few personal management IPs alongside Cloudflare ranges in a port forward restriction were getting a misleading "consider restricting to Cloudflare IPs" recommendation. Now tolerates up to 10 individual host IPs without losing the "properly restricted" classification.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.10

More fixes for speed test path analysis, IPv6 support, and device classification. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+

## Speed Tests

- **CPU-bound disclaimer for device speed tests** - When iperf3 results to an AP or cellular modem are 25%+ below the link's line rate, the path analysis now shows a "results limited by device CPU, not network" disclaimer - the same one already used for gateway tests. Previously this only triggered for high-end APs exceeding 4.4 Gbps.

- **Bottleneck description now names the correct device** - The bottleneck label (e.g., "2.5 Gbps link at Switch Main (port 3)") was incorrectly attributing the port to the target device instead of the upstream switch or gateway. Now tracks which device actually owns each port, so the description always names the right one.

## Fixes

- **IPv6 ULA addresses recognized as local** - Users with IPv6 Unique Local Addresses (fc00::/7, typically fd00::/8) had their local hosts misclassified as public WAN IPs, affecting path analysis, geo enrichment, DNS detection, and threat filtering.

- **UNAS no longer misidentified as Protect camera** - The UniFi NAS (UNAS) was being flagged as a security camera needing Security VLAN placement because its model name (e.g., "UNAS-Pro") matched the "Pro" camera pattern.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.9

More Adaptive SQM and WAN Steering fixes. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+

## Adaptive SQM

- **WAN link speed override** - You can now override the auto-detected WAN port speed in the SQM config. Useful when your SFP supports a higher speed than the gateway reports (e.g., a 2.5 G SFP showing as 1 G). The override is used as the shaping ceiling.
- **Tighter speedtest probe rate** - The probe rate during speed tests is now 3% above your max shaping rate instead of 5% above line rate, so TC stays transparent without overshooting your actual link speed.
- **Dynamic burst sizing restored** - HTB burst now scales with your shaping rate again (1500-5000 bytes), eliminating drop_overmemory events at higher speeds.

## WAN Steering

- **VLAN-tagged and GRE interfaces now discovered** - WAN Steering wasn't picking up firewall marks for VLAN-tagged WANs (like `eth4.100`) or GRE tunnels from LTE/5G modems. These WANs showed up in the UI but couldn't actually steer traffic.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.8

More fixes for WAN speed testing. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+

## WAN Speed Test

- **Disabled WANs no longer attributed in speed tests** - If you had a secondary WAN that was disabled in UniFi, speed tests could still tag results with both WANs when download speeds exceeded the configured ISP rate. Now verifies which WANs are actually active on the gateway before attributing.
- **Speed-based multi-WAN detection less trigger-happy** - Added 25% tolerance so ISP overprovisioning and burst headroom don't falsely trigger multi-WAN attribution.
- **Fixed WAN name showing as "WAN1"** - A service registration bug caused WAN identification to silently fail on server-based speed tests, leaving the WAN name blank (displayed as "WAN1" in the UI).

## All Speed Tests

- **Filter-to-device toggle** - Click the funnel icon next to any device name in speed test history tables to filter results to just that device. Works on LAN Speed Test, Client Speed Test, and Client WAN Speed Test pages.
- **Map time range no longer filters the results table** - Changing the map's time range filter was incorrectly filtering the history table above it. Now only affects the map pins.

## Security

- **NuGet package updates** - Resolves known vulnerabilities in MailKit and System.Security.Cryptography.Xml (transitive via EF Core).

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.7

More fixes for Adaptive SQM. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+

## Adaptive SQM

- **Fixed shaping rate double-discount on connections near line rate** - GPON and XGS-PON connections provisioned just under physical link speed (e.g. 965 Mbps on a 1 GbE link) were being shaped 25+ Mbps lower than the UI displayed. The safety cap was being applied to a pre-clamped AbsoluteMax, stacking three ceilings multiplicatively. Link speed is now applied as a final clamp instead, so the congestion range displayed in the UI matches what gets deployed.

- **Reverted burst tuning to stock 1500b** - The scaled burst sizing (up to 5 KB) creates bursty HTB send patterns that increase fq_codel queue depth variance, showing up as latency jitter under load. Reverted to stock pending per-connection configurability.

- **Speedtest probe now runs 5% above line rate** - The TC rate set during the speedtest measurement is now always safely above physical line rate, so the probe runs truly unshaped. The UI parameter has been renamed from "Absolute Max" to "Speedtest Probe Rate" to reflect what it actually does.

- **Smart Queues validation now tolerates 1 Mbps difference** - UniFi Network EA/RC has a bug where Smart Queues breaks unless the rate is set to interface speed minus 1. The pre-deploy validation now accepts this.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.6

One fix this release: the speedtest container now boots cleanly on kernels that don't have the BBR TCP module loaded. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+

## Fixes

- **Speedtest container fails to start on kernels without BBR** - The speedtest container previously tried to enable BBR congestion control via Docker compose sysctls, which hard-failed `docker compose up` on hosts whose kernel doesn't ship the `tcp_bbr` module (Synology, QNAP, some Proxmox / LXC setups). The sysctl is gone, and the container now inherits whatever CC the host has configured. If bbr is loaded and set as the default on the host, speedtests still use it; the entrypoint prints the current CC and, if applicable, shows the exact host-side command to enable bbr (`modprobe tcp_bbr` or `sysctl -w net.ipv4.tcp_congestion_control=bbr`).

  **If you hit this error, grab the latest compose file and upgrade:**
  ```bash
  curl -o docker-compose.yml https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/docker/docker-compose.prod.yml
  docker compose pull && docker compose up -d
  ```

  (macOS with port mapping instead of host networking: `curl -O https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/docker/docker-compose.macos.yml && docker compose -f docker-compose.macos.yml pull && docker compose -f docker-compose.macos.yml up -d`)

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.5

More small fixes and a speed-test tuning improvement. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+.

## WAN Speed Test

- **Higher single-stream throughput on high-RTT links** - Raised TCP autotuning ceilings to 32 MB in the speedtest container and enabled BBR congestion control. Previously the container's bridge namespace started at kernel defaults, capping single-stream throughput around 225 Mbps on 100 ms RTT paths regardless of real link capacity. Measurements now reflect link capacity instead of being bound by cubic's loss-driven cwnd halving.

## Client Performance

- **Signal Map defaults to the client's band** - The Signal Map in Client Performance used to always default to 5 GHz, so Wi-Fi 6E clients on 6 GHz showed no map points until you manually switched the band. It now follows the connected client's band automatically and updates on roam. You can still override it from the dropdown.

## Fixes

- **Config Optimizer, Device SSH Test, and Adaptive SQM failing on some controllers** - Some UniFi Consoles return int fields in the network config response (`ipv6_ra_valid_lifetime`, `upload_kilobits_per_second`, etc.) as strings instead of numbers, which broke deserialization of the whole network config and cascaded into Config Optimizer, Device SSH Test, and Adaptive SQM's WAN rate detection. Every int field on the network config and the nested WAN provider capabilities object now accepts strings, empty strings, and nulls without throwing.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.4

Quick follow-up to v1.15.3 - replaced the SQM monitor's netcat HTTP server with busybox httpd to fix a long-standing race condition. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+

## Adaptive SQM

- **SQM monitor endpoint replaced with busybox httpd** - The netcat-based HTTP server could only handle one request at a time. With multiple consumers polling (Grafana, watchdog, the app), requests raced for a single slot - the watchdog would find the port dead during nc's restart gap and restart the service ~30 times/hour, hammering eMMC. Now uses busybox httpd + CGI, which handles concurrent connections properly. The watchdog cron is also removed since httpd doesn't have this problem.

- **GPON/XGS-PON afternoon relief window** - Congestion profiles now model the 3-5 PM commute gap where usage dips before the evening streaming peak. Baselines also interpolate between hours at 15-minute intervals for smoother rate transitions instead of stepping hourly.

## Fixes

- **UniFi OS Server boolean parsing** - UniFi OS Server returns some network config fields as strings ("true") instead of native booleans, which broke device discovery, AP fetching, wireless clients, and WAN interface detection. Added a flexible converter to handle both formats.

- **Gateway netcat compatibility** - SQM deploy now installs `netcat-openbsd` on gateways that only have the busybox version (e.g., UXG-Fiber). (Superseded by the httpd change above, but still included for users who deployed v1.15.3 - the netcat package remains harmless.)

- **Hardware Acceleration severity** - Upgraded from Info to Recommendation with a clearer description about the SFE fast forwarding path impact.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.3

More fixes and improvements for Adaptive SQM and gateway compatibility. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+

## Adaptive SQM

- **GPON/XGS-PON afternoon relief window** - Congestion profiles now model the 3-5 PM commute gap where usage dips before the evening streaming peak. Baselines also interpolate between hours at 15-minute intervals for smoother rate transitions instead of stepping hourly.

- **Gateway netcat compatibility** - SQM deploy now installs `netcat-openbsd` on gateways that only have the busybox version (e.g., UXG-Fiber). Busybox nc lacks the `-q` flag needed for clean connection teardown on the TC monitor endpoint.

## Fixes

- **UniFi OS Server boolean parsing** - UniFi OS Server returns some network config fields as strings ("true") instead of native booleans, which broke device discovery, AP fetching, wireless clients, and WAN interface detection. Added a flexible converter to handle both formats.

- **Hardware Acceleration severity** - Upgraded from Info to Recommendation with a clearer description about the SFE fast forwarding path impact.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.2

Quick patch for a dependency security update. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+.

## Security

- **Upgraded Scriban templating library** - Updated from 5.12.0/6.5.2 to 7.0.6, addressing multiple known vulnerabilities. Scriban is used internally for alert notification templates.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.1

Quick follow-up to v1.15.0. See [v1.15.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.15.0) for what's new in v1.15.0+.

## External WAN Speed Test Server

- **Settings-driven deploy** - Configure the external server in Settings once, and a ready-to-copy deploy command appears with everything pre-filled. No more double configuration.
- **Deploy script overhaul** - Interactive mode with guided prompts, `--update` mode for pulling new files without reconfiguring, and downloads via tarball instead of a brittle file list. Works on Linux and macOS.
- **Server ID linking** - Auto-generated identifier ties deployed containers to speed test results, foundation for multi-server support down the road.
- **Accurate HTTPS guidance** - Chrome and Edge enforce Private Network Access restrictions; Firefox and Safari don't. All warnings and docs updated to reflect tested browser behavior. Links to NetworkOptimizer-Proxy which has the WAN route pre-configured.

## Fixes

- **Card spacing on Settings and Security Audit** - Cards now have consistent spacing matching the Dashboard layout.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.15.0

v1.15.0 adds API key authentication for UniFi consoles and a bunch of improvements since v1.14.0.

## What's New

For users upgrading from v1.14.0, here's what landed in the v1.14.x patches:

- **WAN speed test accuracy overhaul** - 100 MB download chunks, TCP warmup, and more streams. Accuracy on congested links improved dramatically (565 Mbps to 812 Mbps on one test link). Plus tabbed WAN History charts for Speed, Latency, Loaded Latency, and Jitter.
- **Signal-adjusted heatmap** - Overlay real client signal measurements on the Signal Map and calibrate per-AP propagation models against measured data. Reveals obstructions and dead spots your model alone might miss.
- **Adaptive SQM GPON/XGS-PON profiles** - Separate congestion profiles for fiber types, congestion severity slider, editable latency threshold, and a non-linear latency response curve that's gentle on mild spikes but aggressive on sustained congestion. Ping adjustments now run every 1 minute instead of every 5, verified with no impact to gateway performance or packet routing.
- **WAN stability detection** - Wansteer detects WAN flapping and enters backoff mode to prevent kernel errors during failover. Plus SFE flush coalescing and reconciler drift fixes.
- **RF-aware load imbalance** - Load imbalance health checks use the Signal Map's propagation model to suppress false positives for APs in separate coverage zones.
- **Gateway-only consoles filtered** - UDM-Pro, UDM-SE, UDM-Pro-Max, and EFG no longer show phantom radio entries in the AP list.

## Settings

- **Network API Key authentication** - Connect to your UniFi Console using an API key instead of username and password. Generated in UniFi Network under Integrations -> Create New API Key. The key is encrypted at rest and never exposed in logs or the UI. Useful for sites where you don't necessarily want to create a Local Admin, or when you're using UniFi Fabrics which no longer lets you create Local Admin users.

## Client Speed Test

- **Personal best tracking** - Beat your highest download speed and you might see something fun.
- **Note for WAN speed test users** - If you run an [External WAN Speed Test Server](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md#external-wan-speed-test-server-optional), update it too so the client-side UI picks up the new features.

## Wi-Fi Optimizer

- **Roaming failure deep links** - Health score roaming failure issues now link directly to the affected AP pair in the Roaming tab, so you can investigate without hunting for it.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.11

More Adaptive SQM refinements - connection type profiles, congestion tuning, and smarter latency response. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## Adaptive SQM

- **GPON and XGS-PON profiles** - FTTH is now split into separate GPON and XGS-PON connection types with tailored congestion schedules. GPON dips to 96.5% during streaming prime time, while XGS-PON's 10G headroom means it barely needs to dip at all (98%). Auto-detection maps common fiber service names to the right profile.
- **Congestion severity slider** - New user-tunable slider (0.75x to 1.25x) that scales the magnitude of congestion schedule dips. Higher values make shaping more aggressive during peak hours, lower values soften the schedule.
- **Editable latency threshold** - The latency threshold is now an editable field instead of a fixed default. Only persists to the database when you override it, so future profile default changes are picked up automatically.
- **Non-linear latency response** - Latency adjustments now use an (n+1)^0.7 curve instead of linear scaling. Mild spikes (1-2 deviations) get a gentle nudge while sustained congestion (4+ deviations) still triggers aggressive shaping. GPON/XGS-PON default threshold lowered to 1.0 ms since fiber latency is clean enough to detect mild congestion.
- **Safety cap is now baseline-proportional** - For fiber types, the safety cap scales with the congestion schedule instead of being a flat ceiling. This eliminates the dead zone where latency spikes were detected but produced no visible rate change.
- **1-minute ping adjustment interval** - Down from 5 minutes for faster response to changing conditions.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.10

More Wi-Fi Optimizer improvements. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## Wi-Fi Optimizer

### Signal Map

- **Signal-adjusted heatmap** - Toggle the "Signal Data" button to overlay real client signal measurements on the propagation map, per AP-client connection. Each AP's model is calibrated against measured data, revealing problem spots, obstructions, and more accurately reflecting RF propagation where you have the data for it.
- **Signal data time filter** - Filter signal data markers by time range so you can focus on recent measurements or look at historical data.
- **Band persistence** - The selected band is remembered across sessions so you don't have to reselect it each time.

### Roaming

- **Deterministic roaming topology layout** - APs in the roaming topology diagram are now sorted by name, so the layout is consistent across page loads.

## Speed Test Map

- **LAN speed test results in AP popup** - AP markers on the speed test map now show recent LAN speed test results for that AP.

## Settings

- **SSH setup guide improvements** - Fixed mobile app SSH navigation paths and clarified SSH setup instructions.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.9

More fixes for Adaptive SQM and WAN Steering. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## Adaptive SQM

- **Fixed "No WAN Connections Detected" after session expiry** - When the UniFi session expired, several API methods didn't re-authenticate automatically, causing the SQM page to show no WAN interfaces and lock you out of configuration. Now all API paths handle expired sessions the same way - re-authenticate and retry transparently.

## WAN Steering

- **Fixed Active Rules stat card** - Was showing the raw iptables rule count instead of the number of active traffic classes, which was confusing.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.8

More fixes for WAN Steering and Adaptive SQM. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## WAN Steering

- **WAN stability detection and backoff** - When WAN interfaces flap (gateway reboots, GPON stick swaps, ISP outages), wansteer now detects rapid state changes and enters a backoff mode that suppresses SFE/conntrack flushes. This prevents a race condition with the gateway's own failover engine that was causing kernel errors and packet drops on SFP+ ports. Includes a 30-second startup grace period to let interfaces stabilize after boot.
- **SFE flush coalescing** - Minimum 10-second interval between SFE cache flushes prevents redundant flush pile-up during rapid state changes.
- **Reconciler drift fix** - The reconciliation cycle no longer false-detects rule drift when a WAN is down, eliminating unnecessary SFE flushes every 30 seconds during WAN outages.
- **Version display and mismatch warning** - The daemon status card now shows the deployed binary version. When the app detects the binary is outdated, a warning prompts you to redeploy. The warning clears immediately after a successful deploy, with a spinner while the new binary initializes.
- **Status metrics fix** - Uptime, active rules, and other daemon metrics were not displaying due to a parsing issue. Fixed.

## Adaptive SQM

- **Deploy with all WANs disabled** - You can now deploy with all WANs disabled to cleanly remove SQM from the gateway.

## Fixes

- **Client Performance nav link** - The sidebar link is now hidden when you're already on the Client Performance page.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.7

More fixes for WAN Steering and Adaptive SQM. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## WAN Steering

- **WAN stability detection and backoff** - When WAN interfaces flap (gateway reboots, GPON stick swaps, ISP outages), wansteer now detects rapid state changes and enters a backoff mode that suppresses SFE/conntrack flushes. This prevents a race condition with the gateway's own failover engine that was causing kernel errors and packet drops on SFP+ ports. Includes a 30-second startup grace period to let interfaces stabilize after boot.
- **SFE flush coalescing** - Minimum 10-second interval between SFE cache flushes prevents redundant flush pile-up during rapid state changes.
- **Reconciler drift fix** - The reconciliation cycle no longer false-detects rule drift when a WAN is down, eliminating unnecessary SFE flushes every 30 seconds during WAN outages.
- **Version display and mismatch warning** - The daemon status card now shows the deployed binary version. When the app detects the binary is outdated, a warning prompts you to redeploy.
- **Status metrics fix** - Uptime, active rules, and other daemon metrics were not displaying due to a parsing issue. Fixed.

## Adaptive SQM

- **Deploy with all WANs disabled** - You can now deploy with all WANs disabled to cleanly remove SQM from the gateway.

## Fixes

- **Client Performance nav link** - The sidebar link is now hidden when you're already on the Client Performance page.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.6

Fixes for the Wi-Fi Optimizer. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## Wi-Fi Optimizer

- **RF-aware load imbalance detection** - The "Significant Load Imbalance" health check now uses the Signal Map's propagation model to determine if APs are in separate coverage zones. If they're far apart and clients on the busy AP have strong signal, the warning is suppressed since load steering wouldn't help. Users without APs placed on the Signal Map get a hint to enable this.

- **Gateway-only consoles no longer appear as APs** - UDM-Pro, UDM-SE, UDM-Pro-Max, and EFG were incorrectly showing up in the AP list because the UniFi API reports phantom radio entries for these devices. They're now filtered out. Gateways with real Wi-Fi (UDM, UDR, UX, Dream Wall) are unaffected.

- **Fixed duplicate AP name in load imbalance message** - When two APs had the same client count, the health check could display the same AP name for both sides of the comparison (e.g., "AP-1 has 8 clients while AP-1 has only 8").

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.5

More fixes for speed test tracing and the security audit. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## Speed Tests

- **Link Aggregation in path trace** - Connector tooltip now shows "Link Aggregation: 2x 10 Gbps" when a link between switches uses LAG, so you can see aggregate capacity at a glance
- **Fixed gateway link speed in path trace** - Path traces involving the gateway could show the WAN port speed instead of the actual LAN link speed. For example, a 10 Gbps LAN link to the gateway would incorrectly show as 5 Gbps if the WAN port ran at that speed

## Security Audit

- **Fixed WAN DNS detection** - The "No DNS on WAN1" message could appear even when static DNS was configured. Now falls back to the network configuration API when the device port table doesn't populate the DNS array
- **Inactive port security gap** - Ports that were down but recently used (within the unused port grace period) weren't being flagged by either the unused port rule or the MAC restriction rule. Now flagged with context-aware advice: disable if no longer needed, or add a MAC restriction if still in use

## Wi-Fi Optimizer

- **Weak Signal count fix** - The stat card count now uses the same band-aware signal thresholds as the recommendations list, so the numbers match

## Adaptive SQM

- **Reduced gateway eMMC writes** - Replaced the SQM watchdog systemd timer with a cron job to reduce write cycles on the gateway's flash storage

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.4

More fixes for WAN Steering, Adaptive SQM, and the security audit. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## WAN Steering

- **Fix kernel race condition on Cloud Gateway Fiber** - Conntrack deletions during failover or config reloads could trigger kernel errors on IPQ9574 devices with SFE enabled. Now flushes the SFE cache first to prevent the race.

## Adaptive SQM

- **Reduce excessive kernel warnings on Cloud Gateway Fiber** - The minimum class rate was generating thousands of harmless "quantum is small" warnings, putting unnecessary write pressure on eMMC storage. Adjusted to eliminate the warnings with no change in traffic shaping behavior.

## Wi-Fi Optimizer

- **Smarter high TX retry detection** - A single client with high retries usually means a client-specific problem, not a systemic AP issue. Now requires at least 2 affected clients before raising an alert, and scales severity: Warning for 2-9 clients, Critical for 10+.

## Security Audit

- **Fix false positive subnet mismatch alerts** - The subnet mismatch check could use a stale IP from a previous VLAN config as a fallback. Now uses the most recent known IP, which avoids false positives when devices move between VLANs.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.3

More polish for the dashboard and Wi-Fi Optimizer. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## Wi-Fi Optimizer

- **Disabled and AFC band display** - Bands available on an AP but without an assigned channel now show as "Disabled" instead of blank stats. 6 GHz radios on AFC-enabled APs show "AFC" status.
- **Relaxed 2.4 GHz signal thresholds** - Shifted classification thresholds ~5 dB lower to better reflect real-world 2.4 GHz performance at range. A client at -70 dBm on 2.4 GHz now shows "fair" instead of "weak".

## Speed Tests

- **Test again button** - Speed test results now have a "Test again" button that re-runs the same test with the same settings, then scrolls to the progress area.
- **WAN History empty state** - The WAN History table now shows a helpful message when no results exist or current filters match nothing.

## Dashboard

- **Collapsible issue groups** - WiFi and Audit issue lists on the dashboard now group by category with collapsible headers when there are more than 3 issues. Keeps the dashboard compact without hiding information.
- **Layout and styling fixes** - Tightened gauge spacing, fixed alert group badge positioning, improved mobile layout for SQM cards and WiFi issue rows.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.2

New tabbed WAN History charts for latency, loaded latency, and jitter. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## WAN Speed Test

- **Tabbed WAN History charts** - The Speed History section is now "WAN History" with four tabs: Speed, Latency, Loaded Latency, and Jitter. All tabs share the same time slider and WAN filter badges. Loaded Latency shows base, loaded-down, and loaded-up series with distinct dash patterns so you can see bufferbloat at a glance.

- **Smoother progress bar** - Fixed the progress bar jumping backwards during gateway WAN speed tests, and trimmed about 2 seconds from the animation to better match actual test duration.

## Adaptive SQM

- **WAN Steering included in installers** - The wansteer gateway binary was missing from both Windows MSI and macOS native installers, so deploying WAN Steering would fail with "binary not found". Now included in both.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.1

Accuracy improvements for WAN speed testing, especially on congested links. See [v1.14.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.14.0) for what's new in v1.14.0+

## What's New in v1.14.0+

- **Customizable Dashboard** - Reorder, hide, show, resize, and stack dashboard cards. Your layout is saved per-instance and survives updates.
- **Live WiFiman signal polling** - Client Performance Dashboard polls at 1-second intervals for live signal, channel, band, and link rate updates when WiFiman is enabled.
- **Wi-Fi Optimizer dashboard card** - New card showing site-wide Wi-Fi health score and top issues at a glance.
- **Server network MAC restriction handling** - Server-purpose networks skip MAC restriction audits. Recommends 802.1X Multi-Host mode when supported.

## WAN Speed Test

- **100 MB download chunks** - Speed test servers were returning 200 KB per HTTP response, wasting ~90% of time on round-trips on high-latency links. Now requests 100 MB chunks, matching Ubiquiti's ui-speed behavior. On a congested GPON link (18 ms RTT), download went from ~565 Mbps to ~812 Mbps. No change on clean connections.
- **TCP warmup before measurement** - Connections now ramp for 2 seconds before sampling begins, so TCP slow-start and window scaling don't drag down the reported average.
- **Longer measurement window** - Bumped from 6 to 8 seconds for more steady-state data.
- **More streams in normal mode** - Default streams increased from 16 to 20 for better link saturation without needing Max Load.
- **Improved progress bar timing** - Progress animation now matches the actual test timeline (~23 seconds).

## Fixes

- **Schedule toggle not saving** - Toggling a schedule's enabled state could silently fail when a background task was running, due to an EF Core entity tracking conflict. Same fix as the alert rule toggle in v1.14.0.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.14.0

v1.14.0 adds a customizable dashboard layout and live WiFiman signal polling for the Client Performance Dashboard.

## What's New

For users upgrading from v1.13.0, here's what you missed in the v1.13.x patches:

- **Wi-Fi Optimizer channel recommendation fixes** (v1.13.1) - Fixed several edge cases where partial plan vetoes, external interference, and per-AP fallbacks could produce worse recommendations than the current state.
- **DNS audit accuracy** (v1.13.2) - Fixed false positive DNS IP mismatch for dual Pi-hole setups.
- **Adaptive SQM boot reliability** (v1.13.2) - Fixed boot script blocking udm-boot and xtables lock contention during startup.
- **Broad firewall rule accuracy** (v1.13.2) - Fixed false positives for MAC-based source rules and destination-IP-scoped rules.

## Customizable Dashboard

- **Edit Layout mode** - Reorder, hide, show, resize (half/full width), and stack dashboard cards. Your layout is saved per-instance and survives updates.
- **Wi-Fi Optimizer card** - New dashboard card showing your site-wide Wi-Fi health score and top issues at a glance.
- **Wi-Fi Health stat** - New quick stat in the stats row showing your overall Wi-Fi health score.
- **Unsaved changes warning** - Navigating away from edit mode prompts to confirm, so you don't lose changes.

## Client Performance Dashboard

- **Live WiFiman signal polling** - When WiFiman is enabled in UniFi Network (Settings -> WiFi -> WiFiman Support, on by default), the Client Performance Dashboard polls at 1-second intervals for live signal, channel, band, and link rate updates. Falls back to 5-second stat/sta polling when WiFiman isn't available.
- **LTTB chart downsampling** - Signal and speed charts now use Largest-Triangle-Three-Buckets downsampling for smooth, responsive charts even with thousands of data points.
- **WiFiman-enriched speed test snapshots** - Speed test path analysis uses WiFiman data for more accurate band, channel, and rate reporting during tests.

## Security Audit

- **Server network MAC restriction handling** - Server-purpose networks skip MAC restriction audits (VMs and containers make per-port MAC restriction impractical). Recommends 802.1X Multi-Host mode when the switch supports it.
- **DNS mismatch severity** - Lowered to Informational for isolation VLANs where DNS differences are expected by design.

## Fixes

- **Stale SQM status** - TC Monitor cache now expires after 3 consecutive poll failures instead of showing stale data indefinitely.
- **Alert rule editing** - Fixed EF Core tracking conflict when toggling then editing an alert rule in the same session.
- **SSH troubleshooting tooltip** - Improved CyberSecure IDS/IPS guidance with Detection Exclusions option and link to full troubleshooting docs.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.13.2

Fixes channel recommendations that could make interference worse, plus a DNS audit false positive. See [v1.13.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.13.0) for what's new in v1.13.0+

## Wi-Fi Optimizer

- **Channel recommendation engine overhaul** - The optimizer plans network-wide channel swaps, but per-AP filtering could veto some moves while approving others into the same channel, actually making things worse. Now re-validates all moves against the actual final plan, guards unchanged APs from degradation, and falls back to safe individual moves when the global plan collapses.

- **More accurate stress scaling** - Historical stress penalties were being zeroed out when internal co-channel APs moved away, ignoring external neighbor interference that doesn't go away. Stress now properly accounts for the external interference fraction.

- **Accurate recommended scores** - All APs now show scores reflecting the actual recommended plan, not the optimizer's ideal that may have been partially vetoed.

## Security Audit

- **Fix false positive DNS IP mismatch for dual Pi-hole setups** - Networks using the same pair of DNS IPs (e.g., two Pi-holes for HA) were incorrectly flagged as having inconsistent DNS. The analyzer now compares per-network IP sets instead of individual IPs.

## Fixes

- **Fix xtables lock contention on boot** - WAN Steering reconciler now uses `iptables-save` for rule checks instead of individual `iptables -C` calls, avoiding lock contention during startup.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.13.1

Fixes for WAN Steering boot persistence and a security audit false positive. See [v1.13.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.13.0) for what's new in v1.13.0+

## WAN Steering

- **Gateway boot persistence fixed** - the daemon failed to start after gateway reboot due to iptables lock contention with UniFi's own startup. Now uses `-w` flag to wait for the lock, and the boot script runs in a background subshell so it doesn't block other on_boot.d scripts.

## Security Audit

- **Fixed false positive on MAC-scoped firewall rules** - rules with a specific source MAC (like VoIP devices) were incorrectly flagged as "broad" even though the MAC narrows them to a single device. Also fixed the same gap for rules with specific destination IPs.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.13.0

v1.13.0 adds WAN Steering - load balance traffic across multiple WANs without leaving failover mode - and private WAN speed testing from any client on your network.

## What's New

For users upgrading from v1.12.0, here's what you missed in the v1.12.x patches:

- **Network-wide channel recommendation engine** (v1.12.1) - Analyzes interference graphs, RF scan data, and mesh constraints to recommend optimal channel assignments across all APs. Uses propagation-modeled weights, greedy + local search, and per-channel historical stress scoring.
- **Band-aware signal strength classification** (v1.12.1) - Signal quality thresholds adjust by band based on noise floor differences. A 6 GHz client at -75 dBm is no longer flagged as weak.
- **Mesh backhaul stats on AP cards** (v1.12.1) - Mesh APs show uplink signal and TX/RX rates; parent APs show per-child downlink stats.
- **Adaptive SQM performance tuning** (v1.12.5) - Scaled fq_codel memory, HTB burst tuning, and upstream shaping. Eliminates indiscriminate packet drops during heavy multi-stream downloads on gigabit connections.
- **Pull-to-refresh on mobile** (v1.12.4) - Pull down on any page to refresh data. Smart page-specific callbacks so only data reloads.
- **PWA install banner** (v1.12.4) - Dashboard prompts mobile users to install the app, with browser-aware instructions for iOS and Android.
- **Neighbor triangulation for channel recommendations** (v1.12.6) - APs pool neighbor observations across the site using the propagation model to estimate each neighbor's RF impact.
- **DNS audit and 802.1X accuracy improvements** (v1.12.7) - Fixed false positives around inverted source rules, multi-CIDR groups, Pi-hole cross-VLAN rules, and RADIUS-assigned VLANs.

## WAN Steering

Load balance the traffic you choose across multiple WANs - without leaving failover mode. Send your Steam downloads, Xbox updates, and OS patches across every link you're paying for, while gaming and video calls stay on your fastest WAN. Includes health-check failover and automatic rule recovery after gateway reprovisioning.

- **Traffic rules** - Match by source/destination IP, CIDR, range, MAC, protocol, and port, then assign to a target WAN with configurable probability.
- **Gateway daemon** - A Go daemon deployed directly to your gateway via SSH. Manages iptables mangle rules, runs per-WAN health checks with hysteresis, and reconciles rules automatically. Clean shutdown tears down all iptables changes.
- **Auto-discovery** - WAN interfaces detected automatically from the UniFi API and gateway routing tables. Boot persistence via `on_boot.d`.

## Client WAN Speed Test

- **Private external speed test server** - Host your own OpenSpeedTest instance on a VPS or cloud server and test real-world WAN speed from any client on your network. Results post back automatically with full path analysis.
- **Path trace with WAN hop** - Results show the full path from WAN through gateway, switches, and APs to the client. WiFi rate tooltips and efficiency calculations adjust for the WAN direction.
- **Standalone deploy script** - One-liner setup for the external server, downloads only the necessary files from GitHub.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.7

More audit accuracy fixes, especially around DNS and 802.1X. See [v1.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.12.0) for what's new in v1.12.0+

## Security Audit

- **DNS audit false positive fixes** - Inverted source address rules (e.g., "not 192.168.1.220") were incorrectly flagged as single-IP DNAT coverage. These rules cover all networks except one IP, which is effectively full coverage. Also fixed handling of firewall address/port groups and `invert_address` in DNAT analysis.
- **VLAN isolation no longer flags DNS-only rules** - Cross-VLAN rules limited to port 53 (UDP or TCP+UDP) are now exempt from isolation bypass warnings, since Pi-hole cross-VLAN access is legitimate.
- **DNS IP consistency check** - Networks using a different third-party DNS IP than the majority now get flagged, helping catch misconfigurations. Gateway IPs and Corporate networks are excluded to avoid false positives.
- **Pi-hole/AdGuard Home detection improvements** - The management endpoint setting now accepts a full URL (e.g., `https://pihole.local`) in addition to a port number, for users behind a reverse proxy. Internal probing also skips SSL cert validation since container-internal certs aren't trusted.
- **Multi-CIDR firewall group coverage** - DNAT analysis now checks all CIDRs from firewall address groups instead of just the first, fixing false "Partial DNAT Coverage" warnings for multi-subnet groups.
- **802.1X port placement fixed** - Camera and IoT VLAN rules now use the client's effective network ID for 802.1X/RADIUS-secured ports instead of the unauthenticated VLAN config. Ports with no connected client are skipped since the RADIUS-assigned VLAN can't be determined.

## Config Optimizer

- **Co-channel interference scaled for dense deployments** - When a floor plan is set up and APs outnumber the non-overlapping channels for the band, co-channel warnings downgrade to Info severity since some overlap is unavoidable.

## Fixes

- **Third-party DNS detector no longer false-positives on malformed JSON** - Previously, a JSON parse failure could trigger a false "detected" result if the response body happened to contain the string "dns".
- **Settings validation** - Invalid DNS endpoint input now shows validation feedback instead of silently failing.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.6

More improvements to channel recommendations and Adaptive SQM. See [v1.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.12.0) for what's new in v1.12.0+

## Channel Recommendations

- **Neighbor triangulation** - APs now pool neighbor observations across the site. An AP on channel 36 can learn about channel 149 neighbors from another AP that's already there. Uses the propagation model to estimate each neighbor's impact based on RF proximity, giving the optimizer a fuller picture of the RF environment when recommending channel changes.
- **Uncertainty handling for unobserved channels** - Channels with no direct neighbor data are treated conservatively. The optimizer won't assume an unobserved channel is interference-free just because no AP has checked it yet. Calibrated against real-world testing where triangulated estimates were ~3x lower than actual measured load.
- **Smarter per-AP move thresholds** - APs with low interference scores (below 2.0) are left alone. Channel moves also require both meaningful absolute improvement (1.0+) and relative improvement (30%+) to prevent chasing small gains that aren't worth the disruption.
- **Fix: stress scaling for arriving APs** - The stress penalty now correctly accounts for APs moving onto a channel, not just those leaving. Previously could understate interference when swapping co-channel pairs.

## Adaptive SQM

- **Fix: tc class ID parsing for hex values** - SQM scripts now correctly handle tc class IDs 10+ which Linux represents in hex (1:a, 1:b, etc.). Previously these classes weren't updated during rate changes.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.5

Adaptive SQM performance tuning for high-speed connections, plus speed test fixes. See [v1.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.12.0) for what's new in v1.12.0+

## Adaptive SQM

This is a big one for anyone running SQM on a gig connection (or anything above 300 Mbps, really).

Stock UniFi SQM uses a 4 MB fq_codel memory limit, which is fine for slower connections but way too small for gigabit speeds. During heavy multi-stream downloads (think Steam updates, backups, multiple devices streaming), the queue runs out of memory and starts dropping packets indiscriminately from all flows - including traffic from other devices that aren't even part of the download. Testing showed ~10,000 indiscriminate packet drops per bufferbloat test at stock settings, causing 2.5-4.4% packet loss across all devices.

Adaptive SQM now scales fq_codel memory_limit based on your connection speed: 4 MB (stock) up to 300 Mbps, a linear ramp from 4 MB to 8 MB between 300-750 Mbps, and a flat 8 MB above 750 Mbps. HTB burst is tuned to 5 KB. Combined with shaping headroom below line rate (95% safety cap for fiber), this eliminated downstream packet drops entirely while improving bufferbloat from +1.9 ms (stock) to +0.83 ms (A+ grade) at identical shaping rates.

Upload support was also added - your configured upload speed is now applied as the upstream tc rate, and Adaptive SQM tunes the upstream interface's burst and memory parameters to match. This reduces upstream packet drops and CPU contention that was quietly degrading downstream performance.

What you'll notice: other devices stay responsive during heavy downloads, bufferbloat stays under 1 ms, and you don't have to configure anything. The tuning applies automatically based on your connection speed.

## LAN Speed Test

- **Accurate goodput measurement** - The iperf3 parser now uses sum_received instead of sum_sent, which gives you the actual throughput that made it across the wire.
- **Windows SSH speed tests fixed** - Speed tests from Windows installations now work correctly (was a shell compatibility issue with pwsh).

## Fixes

- **Console unreachable banner** - Fixed false "console unreachable" warnings and tightened up connection validation.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.4

More PWA and mobile polish. See [v1.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.12.0) for what's new in v1.12.0+

## PWA / Mobile

- **Pull-to-refresh on mobile** - Pull down on any page to refresh data without a full page reload. Uses smart page-specific refresh callbacks so only the data reloads, not the whole app. Adaptive resistance so short pages are easy to pull and long scrollable pages don't trigger accidentally.
- **PWA install banner** - Dashboard shows a dismissible prompt encouraging mobile users to install the app to their home screen. Links to a dedicated install page with browser-aware instructions for iOS and Android, including guidance for unsupported browsers like Brave on iOS.

## Wi-Fi Optimizer

- **Channel recommendation disclaimer** - Added a note clarifying that UniFi neighbor scan data may not reflect all nearby networks, so channel recommendations should be taken as guidance rather than gospel.

## Fixes

- **Audit PDF no longer traps PWA users** - Downloading a PDF audit report in PWA standalone mode used to navigate away with no back button. Now uses a direct blob download that keeps you in the app.
- **Pull-to-refresh arrow polish** - Fixed arrowhead clipping, centering, and scaling so the pull indicator looks clean across devices.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.3

More path trace and mobile UX fixes. See [v1.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.12.0) for what's new in v1.12.0+

## Speed Test

- **Mesh overhead factor corrected** - Adjusted from 55% overhead to 45%, which better reflects real-world mesh backhaul performance.
- **Smarter mesh bottleneck detection** - Now uses only the mesh-specific port speed when determining if mesh is the bottleneck, instead of mixing in the client wireless link speed from the other side of the hop.
- **Mesh speed capping** - When mesh is the bottleneck, directional max speeds are now capped to the mesh link's TX/RX rates instead of the client's faster direct Wi-Fi rates.
- **Signal bars on path trace** - Wireless links now show color-coded signal strength bars (band-aware) instead of a generic emoji, with signal tooltips on the client hop.
- **Port speed fallback for APs** - When an AP has no port table data, the path tracer now falls back to the other device's port speed for the same physical link, so wired hop speeds are no longer missing.
- **WAN hop shows network name** - WAN hops now display the configured network name (e.g., "AT&T Fiber") instead of a generic "WAN" label.
- **Client name fallback** - Client hops now properly fall back to hostname when the display name is empty.
- **Mobile path trace fixes** - Speed labels, notes, and bottleneck warnings display correctly on narrow screens.

## Mobile UX

- **Fixed bottom tab bar** - Tabs and time filter on Client Performance are now pinned to the bottom of the screen, always accessible without scrolling back up.
- **Auto-hide navigation** - Top bar hides after inactivity on Client Performance, giving more screen real estate.
- **Compact speed test table** - Results table fits on mobile without horizontal scrolling.
- **General layout and spacing fixes** across speed test results and device tables.
- **Fixed touch scroll locking** - Scrolling on device cards and other content no longer gets blocked by touch event handling. Increased scroll-up threshold so the nav bar doesn't pop back up too easily.
- **Horizontal scroll on tables and tabs** - All table and tab containers now allow proper horizontal scrolling on mobile.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.2

More path trace and mobile UX fixes. See [v1.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.12.0) for what's new in v1.12.0+

## Speed Test

- **Mesh overhead factor corrected** - Adjusted from 55% overhead to 45%, which better reflects real-world mesh backhaul performance.
- **Smarter mesh bottleneck detection** - Now uses only the mesh-specific port speed when determining if mesh is the bottleneck, instead of mixing in the client wireless link speed from the other side of the hop.
- **Mesh speed capping** - When mesh is the bottleneck, directional max speeds are now capped to the mesh link's TX/RX rates instead of the client's faster direct Wi-Fi rates.
- **Signal bars on path trace** - Wireless links now show color-coded signal strength bars (band-aware) instead of a generic emoji, with signal tooltips on the client hop.
- **Port speed fallback for APs** - When an AP has no port table data, the path tracer now falls back to the other device's port speed for the same physical link, so wired hop speeds are no longer missing.
- **WAN hop shows network name** - WAN hops now display the configured network name (e.g., "AT&T Fiber") instead of a generic "WAN" label.
- **Client name fallback** - Client hops now properly fall back to hostname when the display name is empty.
- **Mobile path trace fixes** - Speed labels, notes, and bottleneck warnings display correctly on narrow screens.

## Mobile UX

- **Fixed bottom tab bar** - Tabs and time filter on Client Performance are now pinned to the bottom of the screen, always accessible without scrolling back up.
- **Auto-hide navigation** - Top bar hides after inactivity on Client Performance, giving more screen real estate.
- **Compact speed test table** - Results table fits on mobile without horizontal scrolling.
- **General layout and spacing fixes** across speed test results and device tables.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.1

Big Wi-Fi Optimizer release - a new network-wide channel recommendation engine, band-aware signal classification, mesh backhaul stats, and better mobile UX. See [v1.12.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.12.0) for what's new in v1.12.0+

## Wi-Fi Optimizer

- **Network-wide channel recommendation engine** - Analyzes interference graphs, RF scan data, historical radio stats, and mesh constraints to recommend optimal channel assignments across all APs. Uses propagation-modeled pairwise AP weights, greedy + local search with random restarts, and per-channel historical stress scoring.
- **Band-aware signal strength classification** - Signal quality thresholds now adjust by band based on noise floor differences (2.4 GHz is tightest, 6 GHz most lenient). A 6 GHz client at -75 dBm is no longer flagged as weak. Applied across Client Performance, Client Timeline, Airtime Fairness, and health rules.
- **Mesh backhaul stats on AP cards** - Mesh child APs show uplink signal and TX/RX rates; parent APs show per-child downlink stats from the parent's perspective.
- **AP lock indicators** - Lock icon with tooltip in the client list and "AP Locked" badge on the client detail page when a client has a fixed AP assignment.
- **DFS channel fixes** - Wide channel widths (80/160 MHz) now check the full bonding group for DFS channels, not just the primary. At 160 MHz where DFS avoidance is impossible, falls back to Include DFS with an explanatory notice.
- **Corrected AP catalog EIRP values** - Updated TX power and antenna gain for U7-Pro, U7-Pro-Max, U7-Pro-XG, U6-Enterprise, U6-Pro, U6-Mesh, U6-Mesh-Pro, U6-IW, U6-Extender, U6+, U7-IW, and U7-LR from spec sheets.
- **Channel recommendation deduplication** - Channels in the same bonding group (e.g., 149/153/157/161 at 80 MHz) are now treated as one option, preventing false "optimization" between co-channel assignments.
- **Mesh hop analysis fix** - Filters out 6 Mbps idle Wi-Fi management frame rate that was skewing mesh backhaul speed measurements.
- **Wi-Fi 4 protocol display** - Fixed "ng", "na", "a", "b", "g" radio protocols not resolving to their Wi-Fi generation names on Client Performance.

## Adaptive SQM

- **Fiber-aware safety cap** - Fiber connections now use a 98% safety cap instead of 95%, since the WAN link speed already constrains max throughput and the extra headroom was leaving performance on the table.

## Mobile

- **Redesigned mobile navigation** - Auto-hide nav bar on scroll down, show on scroll up with depth shadow. Sticky top bar, collapsible client identity bar, and proper fragment navigation handling.

## Fixes

- **Client info backfill** - Speed test path analysis now backfills missing client details when the UniFi API lookup fails.
- **Schedule drift for non-anchored tasks** - Next run time now truncates to minute boundaries, preventing sub-minute drift from accumulating across Security Audit runs.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.12.0

v1.12.0 brings interactive Wi-Fi Optimizer drill-downs, smarter CrowdSec threat intelligence, and RF propagation modeling to cut false interference warnings.

## What's New

For users upgrading from v1.11.0, here's what you missed in the v1.11.x patches:

- **ntfy.sh notifications** (v1.11.4) - Push notifications via ntfy.sh with markdown, priority mapping, and auth support
- **Hourly speed test scheduling** (v1.11.7) - Schedule speed tests at 1, 2, or 4 hour intervals
- **Per-device iperf3 overrides** (v1.11.8) - Custom parallel streams and duration per device
- **Editable scheduled tests** (v1.11.8) - Edit existing schedules inline with current settings populated
- **Wi-Fi heatmap improvements** (v1.11.7) - Elevation 0 antenna data for 2D heatmaps, orientation fixes, 50% higher resolution, U7-Mesh support
- **Media and Gaming network types** (v1.11.6) - New purpose types with proper trust hierarchy and device placement
- **Protect camera VLAN detection** (v1.11.2) - Cameras detected via Protect API for reliable VLAN audit checks
- **802.1X multi_host mode** (v1.11.3) - Recognized as a secured port mode
- **Traefik HTTPS for Proxmox** (v1.11.5) - Let's Encrypt via Cloudflare DNS-01 during install

## Wi-Fi Optimizer

- **Click-to-filter channel chips** - Click any channel chip in RF Environment to filter the view. Click AP rows in Channel Analysis to select channel details. Active filters show a blue ring.
- **Clickable AP card radio rows** - Band, channel, utilization, EIRP, and client count cells navigate directly to the relevant tab with filters pre-applied. Deep-linkable URLs with query params.
- **EIRP display** - Each radio row now shows transmit power in dBm.
- **Vendor in neighboring networks** - OUI manufacturer name column in the Neighboring Networks table.
- **Propagation-modeled interference filtering** - Co-channel and high power overlap rules now use ITU-R P.1238 indoor path loss modeling, eliminating false positives for multi-building deployments.
- **Collapsible health issue groups** - Issue categories collapse with count badges and chevrons for easier scanning.

## Client Stats

- **AP and band filters** - Filter the client list by access point and band using dropdown and pill controls.
- **Filter preservation** - AP and band filters persist when navigating to client detail and back.

## Threat Dashboard

- **Auto-enrich threat IPs** - CrowdSec CTI data loads automatically on page load, using up to half the daily quota.
- **Smarter rate limiting** - Burst throttles (transient 429s) no longer trigger unnecessary 1-hour lockouts. Daily quota exhaustion handled separately.
- **Background CTI hydration** - Enrichment runs in the background instead of blocking page load.
- **Benign reputation badge** - Known scanners like ONYPHE show a "benign" badge instead of "unknown".
- **Sensitive value redaction** - API keys and passwords redacted in system settings logs.

## Alerts & Schedule

- **WAN schedule reconciliation** - WAN speed test schedules auto-correct when UniFi reassigns WAN groups, using 2-of-3 field matching.
- **Smart chart grouping** - Custom WAN names group by name alone; generic names (WAN, WAN2) include the group to distinguish interfaces.
- **Schedule drift fix** - Next run time now anchors to the scheduled slot, not task completion time.
- **Stale WAN name sync** - Data Usage WAN names update when renamed in UniFi Console.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.8

Quality of life improvements for speed testing and scheduling. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.

## LAN Speed Test

- **Per-device iperf3 overrides** - You can now set custom parallel streams (-P) and duration (-t) per device, overriding the global defaults. Useful when specific devices need different test parameters. The progress bar also scales to the effective duration now.
- **SQM status in trace tooltips** - WAN hop icons and link connectors in the speed test trace now show whether Smart Queues (SQM) is enabled or disabled on hover.

## Alerts & Schedule

- **Edit scheduled tests** - Schedule cards now have an Edit button that shows the form inline with current settings populated. Save updates in place (preserving execution history).
- **Next run time shown immediately** - New schedules now display "Next run: in Xh Ym" right after creation, instead of waiting for the first execution to complete.

## Fixes

- **iperf3 override validation** - Per-device parallel streams clamped to 1-16 and duration to 1-300s, enforced at input, save, and runtime layers. Out-of-range values snap to bounds on blur.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.7

Wi-Fi heatmap accuracy improvements, hourly scheduling, and a LAG speed detection fix. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.

## Alerts & Schedule

- **Hourly speed test scheduling** - Schedule intervals now go as low as every 1 hour (previously 6 hours minimum). New options: 1, 2, and 4 hour intervals for audit, WAN, and LAN speed test schedules.

## Wi-Fi Heatmaps

- **Elevation 0 antenna data for 2D heatmaps** - Floor plan heatmaps now use extracted Elevation 0 deg cut data for more accurate horizontal coverage shapes. Extracted from Ubiquiti polar plot images for U7-Pro-XGS, U7-Outdoor, U7-Pro-Outdoor, U7-Mesh, E7, E7-Audience (narrow/wide), and E7-Campus - including all EU variants. More APs coming soon.
- **Antenna pattern orientation fixes** - Fixed ceiling, desktop, and wall mount orientation transforms. Ceiling mount uses 180 rotation + LR mirror, desktop uses 180 rotation, and mesh APs skip transforms that were incorrectly flipping their patterns.
- **50% higher heatmap resolution** - Grid resolution increased from 400x500 to 600x750 for sharper coverage visualization.
- **U7-Mesh antenna data** - Added to the antenna pattern catalog with 2.4 and 5 GHz patterns (omni 6 dBi + directional 10 dBi on 5 GHz).
- **E7 AP spec corrections** - Fixed 2.4 GHz gain (4 to 5 dBi) and TX power values for 5 GHz and 6 GHz bands to match the actual tech specs.

## LAN Speed Test

- **LAG speed detection in reversed paths** - When building network paths from gateway to server, the wrong port was used for speed lookups on LAG setups - checking a 2.5G downlink port instead of the 20G LAG uplink. Fixed all three reversed server chain loops.

## Fixes

- **MailKit bumped to 4.15.1** - Fixes CVE-2026-30227 (CRLF injection in SMTP).
- **Proxmox install prompt clarified** - The password prompt now explains the auto-generation behavior.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.6

Fixes and enhancements for the security audit and alerts system. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.

## Device Fingerprint

- **Media and Gaming network types** - New purpose types for entertainment networks (streaming, theater, A/V) and game console networks. Previously, Media auto-classified as IoT and Gaming as Home, which caused false-positive isolation findings when intentional allow rules existed. Trust hierarchy: Guest can access Media but not Trusted/IoT networks; Gaming has Home-level trust so consoles get UPnP access.
- **Correct device placement for Media and Gaming** - Streaming devices and smart TVs on a Media network are correctly placed (no audit finding), since Media is isolated like IoT. Game consoles on Gaming are also accepted.

## Security Audit

- **Fixed false-positive isolation issues on pre-zone-based firewall setups** - A recent change assigned "ANY" matching targets to firewall rules with empty source/dest fields, which caused infrastructure rules (Allow Established/Related, Drop Invalid State) to eclipse the real inter-VLAN block rule. Fixed at three layers: parser, evaluator, and VLAN analyzer.

## Alerts & Schedule

- **Audit severity no longer inflated by system issues** - System-category issues (e.g., fingerprint DB unavailable) are now excluded from critical counts, so a score-100 audit won't trigger Error-severity alerts.
- **Schedule error handling isolated** - A DB update failure after a successful task no longer triggers a false "task failed" alert.
- **Console reconnection before scheduled audits** - Prevents fingerprint cache failures on long schedule intervals where the session goes stale.
- **Source links on all alerts** - Alerts now link back to their source page (e.g., a specific speed test result or audit finding) with "View" buttons in the UI and links in all notification channels.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.5

More fixes and improvements. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.0+

## Security Audit

- **Fixed false positive inter-VLAN isolation warnings on legacy firewalls** - Legacy (pre-zone-based) "Allow Established/Related" rules were being treated as if they allowed all traffic, potentially eclipsing block rules below them. The parser now correctly reads connection state fields so these rules only match established/related connections, not new ones.

## Proxmox Installer

- **Traefik HTTPS reverse proxy option** - The Proxmox LXC installer now offers an optional Traefik setup that auto-provisions Let's Encrypt certificates via Cloudflare DNS-01. This enables geo location tagging and solves the HTTP/1.1 speed test requirement without manual reverse proxy setup.
- **VLAN tag support** - The installer now prompts for an optional VLAN tag when the bridge is VLAN-aware, preventing install failures when the default untagged VLAN doesn't have internet access.

## Fixes

- **Schedule form layout improvements** - Better alignment and sizing of form fields on mobile and desktop for the Alerts/Schedule page.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.4

More fixes and a new notification channel. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.0+.

## Notifications

- **ntfy.sh support** - You can now send alerts to [ntfy.sh](https://ntfy.sh) as a notification channel. Supports markdown messages, priority mapping, emoji tags, and both Bearer token and Basic auth. Great lightweight option if you don't want to set up a full webhook integration.

## Security Audit

- **Fixed false positives on ports staged for new WAN connections** - Ports being prepped for a future WAN connection could get flagged as unused because the forwarding mode field isn't present on WAN-assigned ports. Now correctly detects WAN assignment via `ethernet_overrides` on the device and skips these ports.

## Fixes

- **Notes cursor no longer jumps to end while typing** - Fixed the textarea/input cursor resetting to the end of the text during auto-save. Notes also now sync across detail and table views immediately.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.3

More audit accuracy improvements. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.0+.

## Security Audit

- **802.1X multi_host mode now recognized as secured** - Ports using 802.1X multi_host mode (authenticates the first MAC, then allows subsequent devices) are now correctly treated as secured. Previously only "auto" and "mac_based" modes were recognized, so multi_host ports were incorrectly flagged as unprotected in the audit and port security stats.

- **"Allow All" vs manually selecting all VLANs** - The excessive tagged VLANs rule now distinguishes between the blanket "Allow All" forwarding mode (which automatically includes any future VLANs) and manually selecting every VLAN in "Customize" mode (a deliberate choice that won't auto-include new VLANs). Previously both were treated the same, which could flag intentionally configured ports.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.2

More audit accuracy improvements and UI fixes. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.0+.

## Security Audit

- **Protect cameras now reliably detected for VLAN checks** - The camera VLAN rule previously relied on port names to identify cameras, so it only worked when ports were named something camera-related. Now detects them via the Protect API regardless of port naming, with a fallback for cameras that have no port data at all.
- **Cloudflare IP restriction on port forwards** - Port forwards restricted to Cloudflare IP ranges are now downgraded from Critical to Info since they're properly locked down. Other IP restrictions get Recommended severity with actionable steps to switch to Cloudflare. Issue descriptions now deep-link to the Threat Intelligence drilldown for the specific port.
- **DNS false-positive fix for non-default management VLANs** - Device DNS validation now checks each device's own subnet gateway rather than assuming VLAN 1. Admin-configured DHCP DNS servers (Pi-hole, AdGuard Home) are also accepted as valid targets.

## Fixes

- **Notes auto-save on paste** - Notes fields (speed test details, UPnP inspector) now save on paste and drag-and-drop, not just typing. Also saves immediately when the field loses focus.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.1

More improvements to WAN data usage tracking and audit accuracy. See [v1.11.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.11.0) for what's new in v1.11.0+.

## WAN Data Usage

- **Smarter baseline tracking** - Changing your billing day now recalculates the baseline automatically instead of using a stale value
- **Mid-cycle guidance** - When enabling tracking partway through a billing cycle, you'll see contextual hints about what to expect
- **Local timezone billing boundaries** - Billing cycle rollovers now use your local timezone instead of UTC

## Wi-Fi Optimizer

- **Channel width display** - Client cards now show the negotiated channel width (20/40/80/160/320 MHz) alongside the channel number
- **Wide channel width rule** - Wider channels raise the noise floor and reduce co-channel separation. Recommends stepping down from 320 to 160 MHz on 6 GHz, and from 160 to 80 MHz on 5 GHz when clients have weak signal.

## Security Audit

- **Smart speakers covered by media players setting** - Google Home, Amazon Echo, Sonos, and other smart speakers are now suppressed by "Allow all media players on main network" - previously only Apple HomePods were covered
- **Security/Management networks exempt from third-party DNS requirement** - If you run Pi-hole or AdGuard on most networks but leave your camera and management VLANs on gateway DNS, the audit no longer flags that as inconsistent. DNAT coverage is still checked for these networks since cameras are notorious for hardcoding their own DNS.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.11.0

v1.11.0 adds WAN data usage tracking with billing cycle alerts - useful if you're on a metered connection like Starlink, cellular, or a capped ISP plan.

## What's New

For users upgrading from v1.10.0, here's what you missed in the v1.10.x patches:

- **HTTPS reverse proxy** (v1.10.5) - Automatic Let's Encrypt certificates via Traefik. The Windows MSI includes an opt-in feature; Docker users can use the companion [NetworkOptimizer-Proxy](https://github.com/Ozark-Connect/NetworkOptimizer-Proxy) repo. Per-hostname TLS forces HTTP/1.1 for speed tests while keeping HTTP/2 for the app.
- **Threat search** (v1.10.4) - Search the full threat database by IP, CIDR, country, ASN, or org name
- **Service names for targeted ports** (v1.10.7) - The threat dashboard now shows service names (SSH, RDP, MSSQL, Docker API, etc.) for 60+ commonly targeted ports, with proper ICMP/GRE protocol handling
- **MITRE ATT&CK techniques** (v1.10.2) - CrowdSec CTI enrichment surfaces MITRE ATT&CK technique mappings in IP drilldowns
- **Noise filters suppress alerts** (v1.10.6) - Noise filters now suppress alert notifications for matching patterns, not just dashboard views. Attack pattern detections (brute force, DDoS, exploit campaigns) also trigger alerts with stable dedup to prevent repeat notifications
- **Adaptive SQM: WAN link speed cap and cellular profile** (v1.10.9) - Rates are now capped at the physical WAN port's link speed, with an editable baseline latency, a research-based 7-day cellular congestion profile, and auto-detection for Starlink/LTE/5G/Fiber/DSL
- **RADIUS/802.1X port security** (v1.10.4) - Audit recognizes RADIUS MAC Authentication and 802.1X port profiles, eliminating false "No MAC" warnings
- **Zone-based firewall isolation** (v1.10.3) - Audit recognizes custom firewall zones with block rules as proper network isolation
- **LAG aggregate speed** (v1.10.4) - Path visualization shows combined LAG bandwidth (e.g., 2x10G = 20G)
- **U7-Mesh and UCG-Industrial** (v1.10.9) - Added to the product database with device icons

## WAN Data Usage Tracking (Under Alerts & Schedule)

Track bandwidth consumption per WAN interface against your ISP's data cap. Useful for Starlink, cellular hotspots, or any metered connection where going over means throttling or overage charges.

- **Billing cycle awareness** - Configure your billing day (1-28) and the tracker calculates usage within the current cycle, rolling over automatically each month
- **Data cap alerts** - Set a cap in GB and a warning threshold (default 80%). Get alert notifications when you're approaching or exceeding your limit - one alert per cycle, not spam
- **Gateway reboot handling** - When the gateway reboots mid-cycle, the tracker uses uptime to determine that the raw byte counters represent all usage since boot, so you don't lose data
- **Usage adjustment** - If you enable tracking mid-cycle, enter how much data was already used. Negative values work too if the tracker overcounts. Resets automatically each billing cycle
- **Per-WAN configuration** - Each WAN gets its own cap, billing day, and tracking toggle. Supports multi-WAN setups

## Security Audit

- **802.1X ports with curated VLAN lists** - Ports secured with 802.1X/RADIUS that have a curated set of tagged VLANs (for dynamic VLAN assignment) are no longer flagged as "Excessive Tagged VLANs". Ports with "Allow All" are still flagged as informational.
- **Hardware acceleration + NetFlow** - The "Hardware Acceleration disabled" recommendation is now suppressed when NetFlow is enabled, since UniFi requires offloading to be off for NetFlow to work.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.10.9

Adaptive SQM improvements and new device support. See [v1.10.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.10.0) for what's new in v1.10.0+

## Adaptive SQM

- **Cap rates at WAN link speed** - MaxSpeed, MinSpeed, and AbsoluteMax are now capped at the physical WAN port's link rate (e.g., 1 Gbps for 1GbE), so SQM never shapes above what the link can actually carry. GRE tunnels and unknown link speeds are left uncapped.
- **Editable baseline latency** - You can now override the auto-calculated baseline latency directly in the calculated params grid. Your custom value persists across page loads.
- **Ratio-based latency coloring** - Ping latency color is now based on ratio to baseline (>1.5x warning, >3x danger) instead of a hardcoded 50ms threshold.
- **7-day cellular congestion profile** - Replaced the uniform daily pattern with a research-based 7x24 matrix that reflects real cellular tower load: weekday commute ramps, Friday evening out, Saturday worst evening (people on cellular at restaurants/events, not home on Wi-Fi), Sunday lightest day.
- **Auto-detect connection type** - Automatically selects the right connection profile when the WAN name contains Starlink, LTE, 5G, Cellular, Fiber, FTTH, FTTP, or DSL.
- **Reset fields on WAN change** - Switching WAN interface now resets connection type, nominal speeds, speedtest server, and ping host to appropriate defaults.

## Device Support

- **U7-Mesh and UCG-Industrial** - Added Wi-Fi 7 mesh AP (U7-Mesh) and Cloud Gateway Industrial (UCG-Industrial) to the product database with device icons.

## macOS Installation

- **Root-owned remnant cleanup** - The install script now detects files left behind by a previous `sudo` installation and fixes ownership automatically. It also refuses to run as root/sudo with a clear error message.

## What's New in v1.10

For users upgrading from an older version, here's what's been added since v1.10.0:

- **Threat Intelligence** (v1.10.0) - IPS event analysis with exposure reports, attack sequence detection, geographic breakdowns, CrowdSec CTI integration, and MITRE ATT&CK technique mapping. Recent updates added service names for 60+ commonly targeted ports (v1.10.7), proper ICMP/GRE protocol handling (v1.10.7), noise filters that suppress alert notifications (v1.10.6), and tighter port range grouping for scan patterns (v1.10.6).
- **Alerts & Scheduling** (v1.10.0) - Automated speed tests and security audits on a schedule, with email/webhook notifications for audit score drops, speed degradation, and attack chain detection. Attack pattern detections (brute force, DDoS, exploit campaigns) now trigger alerts (v1.10.6), incident status derives automatically from constituent alerts (v1.10.6), and stable dedup prevents repeat notifications for ongoing attacks (v1.10.6).
- **HTTPS Reverse Proxy** (v1.10.5) - Automatic HTTPS with Let's Encrypt via Traefik. The Windows MSI includes an opt-in feature; Docker users can use the companion [NetworkOptimizer-Proxy](https://github.com/Ozark-Connect/NetworkOptimizer-Proxy) repo. Per-hostname TLS options force HTTP/1.1 for speed tests while keeping HTTP/2 for the app.
- **Threat search** (v1.10.4) - Search the full threat database by IP, CIDR, country, ASN, or org name
- **RADIUS/802.1X port security** (v1.10.4) - Audit recognizes RADIUS MAC Authentication and 802.1X port profiles, eliminating false "No MAC" warnings
- **LAG aggregate speed** (v1.10.4) - Path visualization shows combined LAG bandwidth (e.g., 2x10G = 20G)
- **Zone-based firewall isolation** (v1.10.3) - Audit recognizes custom firewall zones with block rules as proper network isolation

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.10.8

Speed test map improvements and a geolocation fix. See [v1.10.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.10.0) for what's new in v1.10.0+

## What's New in v1.10

For users upgrading from an older version, here's what's been added since v1.10.0:

- **Threat Intelligence** (v1.10.0) - IPS event analysis with exposure reports, attack sequence detection, geographic breakdowns, CrowdSec CTI integration, and MITRE ATT&CK technique mapping. Recent updates added service names for 60+ commonly targeted ports (v1.10.7), proper ICMP/GRE protocol handling (v1.10.7), noise filters that suppress alert notifications (v1.10.6), and tighter port range grouping for scan patterns (v1.10.6).
- **Alerts & Scheduling** (v1.10.0) - Automated speed tests and security audits on a schedule, with email/webhook notifications for audit score drops, speed degradation, and attack chain detection. Attack pattern detections (brute force, DDoS, exploit campaigns) now trigger alerts (v1.10.6), incident status derives automatically from constituent alerts (v1.10.6), and stable dedup prevents repeat notifications for ongoing attacks (v1.10.6).
- **HTTPS Reverse Proxy** (v1.10.5) - Automatic HTTPS with Let's Encrypt via Traefik. The Windows MSI includes an opt-in feature; Docker users can use the companion [NetworkOptimizer-Proxy](https://github.com/Ozark-Connect/NetworkOptimizer-Proxy) repo. Per-hostname TLS options force HTTP/1.1 for speed tests while keeping HTTP/2 for the app.
- **Threat search** (v1.10.4) - Search the full threat database by IP, CIDR, country, ASN, or org name
- **RADIUS/802.1X port security** (v1.10.4) - Audit recognizes RADIUS MAC Authentication and 802.1X port profiles, eliminating false "No MAC" warnings
- **LAG aggregate speed** (v1.10.4) - Path visualization shows combined LAG bandwidth (e.g., 2x10G = 20G)
- **Zone-based firewall isolation** (v1.10.3) - Audit recognizes custom firewall zones with block rules as proper network isolation

## Wi-Fi Optimizer

- **AP markers on Client Dashboard map** - The speed test map on Client Dashboard now shows AP location markers (read-only), giving you a quick sense of where clients are relative to access points.
- **AP locations refresh on tab switch** - Editing AP locations on the Signal Map now immediately reflects on the Speed Map tab without needing a page reload.
- **Map time filter sync** - The map's internal time slider on Client Dashboard now syncs with the page-level time filter, so changing one updates the other.

## Fixes

- **Speed test geolocation timeout** - The browser geolocation prompt could hang the result POST indefinitely if the user hadn't responded to the permission dialog. Added a 3-second safety timeout so results always submit.
- **New speed test results not appearing on map** - Background enrichment (adding PathAnalysis to existing results) didn't trigger a map refresh. The map now tracks filtered count changes in addition to new result IDs.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

## 1.10.7

More Threat Intelligence improvements - the threat dashboard now identifies services by name for 60+ commonly targeted ports, and correctly handles portless protocols like ICMP and GRE. See [v1.10.0 release notes](https://github.com/Ozark-Connect/NetworkOptimizer/releases/tag/v1.10.0) for what's new in v1.10.0+

## Threat Intelligence

- **Service names for targeted ports** - The threat dashboard now shows service names (SSH, RDP, MSSQL, Docker API, Proxmox, etc.) for 60+ commonly targeted ports instead of just port numbers. When we get a generic service name, it falls back to the built-in port lookup for a more useful label.
- **ICMP and GRE protocol handling** - Portless protocols like ICMP and GRE previously showed as "Port 0" and were lumped together. They now display the protocol name and get separate rows in the targeted ports table.
- **Proper service name casing** - Service names like MSSQL, MySQL, MongoDB, and PostgreSQL now display with correct casing instead of all-lowercase.

## Fixes

- **Threat dashboard mobile overflow** - Fixed horizontal scrolling on mobile viewports in the threat dashboard.

## Installation

**Windows**: Download the MSI installer below

**Docker**:
```bash
docker compose pull && docker compose up -d
```

**macOS** (native, recommended for accurate speed tests vs Docker Desktop):
```bash
git clone https://github.com/Ozark-Connect/NetworkOptimizer.git && cd NetworkOptimizer && ./scripts/install-macos-native.sh
# or if you already have it cloned
cd NetworkOptimizer && git pull && ./scripts/install-macos-native.sh
```

**Proxmox**:
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Ozark-Connect/NetworkOptimizer/main/scripts/proxmox/install.sh)"
```

For other platforms (Synology, QNAP, Unraid, native Linux), see the [Deployment Guide](https://github.com/Ozark-Connect/NetworkOptimizer/blob/main/docker/DEPLOYMENT.md).

