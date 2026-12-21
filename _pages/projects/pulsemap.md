---
title: PulseMap
layout: project
permalink: /projects/pulsemap/
use_mermaid: true
order: 4
card_description: >
  Open a packet capture and see who talks to whom, when, how much, and what
  stands out. A native Windows app that looks for 46 kinds of finding, from
  scans and floods to beaconing, and hands the packets you pick to Wireshark.
header:
  overlay_image: /assets/images/pulsemap-graph.webp
  actions:
    - label: "<i class='fab fa-github'></i> Source on GitHub"
      url: "https://github.com/GamehunterKaan/PulseMap/"
    - label: "<i class='fas fa-download'></i> Download v1.0"
      url: "https://github.com/GamehunterKaan/PulseMap/releases"
excerpt: >
  A packet capture you can watch: endpoints as rings, conversations as edges with pulses moving along them, and whatever stands out ringed in red. A native Windows app for the first look at a capture.
---

Version 1.0 came out on 19 December 2026, for Windows 10 22H2 and Windows 11
on x64 and arm64. It's open source under the MIT licence.

<figure>
  <video controls playsinline preload="none" width="1920" height="1080" poster="/assets/images/pulsemap-film-poster.webp" aria-label="PulseMap film, 72 seconds, with music and no speech: one packet, a botnet capture, the hunt for the infected machine, and a backbone link with 33,876,455 packets">
    <source src="/assets/videos/pulsemap-film.mp4" type="video/mp4">
    <a href="/assets/videos/pulsemap-film.mp4">Watch the PulseMap film</a>
  </video>
  <figcaption>One packet, then 33,876,455 of them (72 seconds, with sound). The captures and the app are real; the 3D views were made for the film.</figcaption>
</figure>

## What it's for

Wireshark is the right tool for reading a capture packet by packet. It's a
poor one for seeing the shape of it: which hosts talk the most, which one
suddenly touches forty ports, when the burst started. PulseMap is for that
first look, and when you've found the part that matters, it hands those
packets to Wireshark.

It reads pcap and pcapng files, works offline, needs nothing else installed
and has no network listener. I made it for network engineers, security
analysts and anyone learning to read traffic.

## A first look at a capture

Open a capture with Ctrl+O, from right-click → Open with, or by naming it on
the command line. PulseMap indexes it in the background and the panes fill in
as it goes; the bar shows the progress and a Cancel, which keeps what was
already indexed. When indexing ends, PulseMap looks through the capture for
what stands out, and the Findings pane fills.

From there the usual first moves are a click on the strongest finding, which
selects the endpoint or conversation it's about and moves the playhead to when
it started, and a scroll on the Timeline to zoom the window in on that
stretch. Every other pane follows.

PulseMap decodes Ethernet, IPv4, IPv6, TCP, UDP and ICMP. Its endpoints are IP
addresses: frames without IP, such as ARP and LLDP, are counted but not drawn,
though ARP and IPv6 neighbour discovery feed the MAC address findings.
Malformed or truncated packets are counted by kind and skipped, never fatal.

## The panes

Every pane shows the same capture through the same **window** (the time range
shown), the same **filter** and the same **selection**. A click selects an
item, Ctrl+click adds or removes one, and Escape clears the selection.

- **Graph.** Endpoints as rings sized by their traffic, conversations as
  edges, and pulses moving along them as the playhead plays. Subnets are
  shaded and named; zoomed out, busy subnets fold into one node and unfold as
  you zoom in. The subjects of findings get a red ring.
- **Matrix.** The busiest endpoints against each other; each cell is what one
  sent the other.
- **Lanes.** The busiest conversations over time, one row each, on a linear,
  per-lane or log scale.
- **Timeline.** The window's activity and the playhead. Click or drag to seek,
  scroll to zoom the window, Shift+scroll to move it. The strip above shows the
  whole capture, and both mark each finding's time.
- **Flows.** Every flow in the window, sortable by any column, with each TCP
  flow's resent, zero-window and duplicate-ACK counts. Ctrl+C copies rows for
  a spreadsheet.
- **Details.** A summary of the selection, or of the capture and the window
  when nothing is selected. The endpoints, conversations and flows it lists
  can be selected too.
- **Findings.** What stands out in the capture, [below](#findings).

<figure>
  <img src="/assets/images/pulsemap-graph.webp" alt="The Graph pane with one busy host at the centre and its peers around it, labelled by subnet and the subjects of findings ringed in red; Findings and Details on the right, the Timeline below" loading="lazy">
  <figcaption>The Graph: who talks to whom, with findings ringed. Findings and Details are on the right, the Timeline and its window below.</figcaption>
</figure>

<figure>
  <img src="/assets/images/pulsemap-matrix.webp" alt="The Matrix pane in the light theme, a grid of the busiest endpoints with the selection's rows and columns marked" loading="lazy">
  <figcaption>The Matrix, in the light theme: rows send, columns receive, and the selection's rows and columns are marked.</figcaption>
</figure>

<figure>
  <img src="/assets/images/pulsemap-lanes.webp" alt="The Lanes pane, one row per busy conversation, with each direction's packets drawn on its own side of the row" loading="lazy">
  <figcaption>Lanes: each busy conversation's packets over time, each direction on its own side.</figcaption>
</figure>

Panes dock. Drag a tab onto another pane's edge or centre, close it with its
×, and bring it back with "Show … pane" from the command list; "Reset layout"
restores the default, and the layout is kept between runs. Times are offsets
from the first packet (`1:02.345`), and Details and hover text add the clock
time.

Dark and light themes follow the Windows setting. Protocol colours come from
the Okabe–Ito palette, which stays distinct under the common kinds of colour
blindness, and each protocol's pulses also have their own shape, so colour is
never the only cue.

## Findings

Once a capture is indexed, PulseMap looks through it for 46 kinds of finding
in 12 families:

| Family | For example |
|---|---|
| Scans | port scans, host and ping sweeps, slow scans, UDP scans, odd TCP flags |
| Connections | SYN floods, half-open, failed and reset-heavy connections, repeated short connections |
| Outliers | an endpoint talking to far more peers than the others |
| Spikes | a second far busier than usual, for the capture, a protocol, an endpoint or a conversation, or for broadcast or multicast |
| ICMP messages | ICMP bursts, many unreachable or time-exceeded messages, redirects, several routers advertising |
| Beaconing | connections to one service starting at evenly spaced times |
| Patterns | long-lived and most one-sided flows, amplification, heavy port-53 traffic, several DHCP servers |
| Headers | odd addresses, unusual IP protocols, small fragments, TTL changes |
| TCP health | resent or out-of-order segments, zero windows, duplicate ACKs |
| MAC addresses | a changed MAC, two MACs for one address, gratuitous announcements, address sweeps |
| Context | what to keep in mind when reading the rest: a gap in time, one direction only, out-of-order timestamps, packets captured twice |
| Watch rules | traffic matching a filter of your own |

Each finding has a strength (low, medium or high, shown as a three-step
meter), a subject (an endpoint, a conversation, a flow, a protocol or the
whole capture) and a summary in numbers, such as "reached 100 ports in 5s,
95 % unanswered or refused". Context findings get an "i" instead of a meter
and aren't marked on the Graph or the Timeline.

<figure>
  <video controls playsinline preload="none" width="720" height="1280" style="max-width: 20rem; margin-inline: auto" poster="/assets/images/pulsemap-hunt-poster.webp" aria-label="The hunt, 27 seconds, with music and no speech: 204 findings light up in a botnet capture, and the filter finding scan.slow leads to the infected machine, 147.32.84.165">
    <source src="/assets/videos/pulsemap-hunt.mp4" type="video/mp4">
    <a href="/assets/videos/pulsemap-hunt.mp4">Watch the hunt</a>
  </video>
  <figcaption>From 204 findings to one infected machine (27 seconds, with sound).</figcaption>
</figure>

A finding is a lead, not a verdict. A busy server, a backup, or a capture
taken on one side of a link can look unusual too. Each finding says what it
counted, so you can judge for yourself.

<figure>
  <img src="/assets/images/pulsemap-findings.webp" alt="The Findings pane listing a slow scan and several failed-connection findings with their strength meters and summaries, beside the Flows pane and above the Timeline with each finding's time marked" loading="lazy">
  <figcaption>Findings beside Flows. The Timeline below marks each finding's time across the whole capture.</figcaption>
</figure>

A click or Enter on a finding selects its subject and moves the playhead to
its start. Above the list there's a search (an address, a subnet such as
`10.0.0.0/24`, a kind or any word), a Strength menu, a Kinds checklist, and
"In window" and "Matching filter" toggles. Strength and Kinds also decide
which findings the Graph and the Timeline mark. "Filter to this finding"
turns a finding into a filter, such as `finding scan.port and host 10.0.0.5`.

**Detection settings** switches each kind on or off and changes its
thresholds: how many ports make a scan, within how many seconds, and so on.
Detection runs again a second after the last change, only what differs from
the defaults is saved, and "Reset all to defaults" undoes it all.

**Watch rules** turn a filter into findings. Every conversation a rule's
filter matches, with at least the number of packets you set, becomes a
finding of the strength you choose. Add one from Detection settings, or with
"Save filter as watch rule" while a filter is applied. You can have up to 32.

## Filters

Ctrl+F puts the caret in the filter field, and Enter applies the filter to
every pane. A mistake is underlined as you type, with the reason under the
field, and ↑ and ↓ recall this session's filters. The language is
PulseMap's own, in the style of tcpdump's:

```
tcp port 443
host 10.0.0.5 and not udp
src net 192.168.1.0/24 or dst host 2001:db8::1
icmp or (udp portrange 5000-5100)
finding scan
```

`host`, `net`, `port` and `portrange` each take an optional `src` or `dst`,
and `finding` matches the flows of any finding, one kind (`finding scan.port`)
or one family (`finding scan`). Addresses are IPv4 or IPv6 literals, never
names, so nothing is looked up. "Filter to selection" turns the selection into
a filter, and "Exclude from filter" adds `and not (…)` for it.

You don't need to remember any of that. The "?" at the end of the field, F1
while the field has the caret, or the "Filter cheat sheet" command opens a
summary of the whole language under the field.

<figure>
  <img src="/assets/images/pulsemap-cheat-sheet.webp" alt="The filter cheat sheet open under the filter field, listing host, net, port, portrange, protocol and finding words with a one-line meaning for each" loading="lazy">
  <figcaption>The filter cheat sheet, opened from the "?" at the end of the filter field.</figcaption>
</figure>

## Export and Open in Wireshark

- **Export shown packets** (or **Export selected packets** with a selection)
  writes the packets that are selected, match the filter and lie in the window
  to a new file, in the capture's own format.
- **Export without decryption secrets** does the same but leaves out a
  pcapng's decryption secrets. A plain export copies them, and the bar warns
  that it did.
- **Open in Wireshark** writes the same packets to a temporary file and opens
  it in Wireshark, if it's installed. PulseMap deletes the file when it exits
  after Wireshark has, or at its next start.

Exports wait for indexing to finish, so they never write too few packets, and
can be cancelled from the bar.

## Keyboard and commands

Every action is a command. Ctrl+Shift+P lists them all with their shortcuts,
and typing narrows the list. The main shortcuts:

| Key | Does |
|---|---|
| Ctrl+O | Open a capture |
| Ctrl+F | Edit the filter |
| Ctrl+Shift+F | Search the findings |
| Space | Play or pause |
| + and − | Speed up or slow down |
| Home, End | Move the playhead to the capture's start or end |
| F6, Shift+F6 | Move focus between panes |
| Ctrl+Tab | Switch tabs |
| Ctrl+=, Ctrl+−, Ctrl+0 | Zoom in, out, or fit, in the focused pane |
| Shift+F10 or the Menu key | Open the menu for the focused item |
| Ctrl+W | Close the focused pane |
| Escape | Clear the selection |

The arrow keys belong to the focused pane, and docking works from the keyboard
too, with commands such as "Move pane left" and "Grow pane".

<figure>
  <img src="/assets/images/pulsemap-commands.webp" alt="The command list open over the Graph, showing commands such as Open capture, Play or pause and Filter cheat sheet with their shortcuts" loading="lazy">
  <figcaption>The command list (Ctrl+Shift+P): every action, with its shortcut.</figcaption>
</figure>

PulseMap also takes a capture, a start time and a filter on the command line:

```
pulsemap [--at time] [--filter expr] [capture.pcap | capture.pcapng]
pulsemap --at 1:30 --filter "tcp and host 10.0.0.1" capture.pcapng
```

`--at` places the playhead once indexing reaches it, as an offset from the
first packet or an RFC 3339 time.

## How it works

<div class="mermaid">
flowchart LR
    A["pcap / pcapng file"] --> B["Engine: read and decode<br/>Ethernet, IPv4/6, TCP, UDP, ICMP"]
    B --> C["Index on disk<br/>cached per capture"]
    C --> D["Queries for the window,<br/>filter and selection"]
    D --> E["Panes<br/>drawn by Gio on the GPU"]
    C --> F["Detection<br/>after indexing ends"]
    F --> G["Findings<br/>cached with the index"]
    G --> E

    style A fill:#0e7490,stroke:#22d3ee,stroke-width:2px,color:#fff
    style C fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#fff
    style F fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#fff
</div>

PulseMap is one Go binary in two parts: an engine that reads captures, builds
the index and answers queries, and a UI that draws the panes. The UI only
talks to the engine through a written contract.

- **The index lives on disk, not in memory.** The engine reads the capture
  and writes a compact record of every packet to an index under
  `%LOCALAPPDATA%\PulseMap\index`, so the capture's size isn't limited by
  memory. The index is keyed by the file's path, size, modification time and a
  hash of its header, so a capture opened before opens at once, and a changed
  one gets a fresh index. The cache is capped at 10 GB, oldest first out.
- **Indexing runs in the background.** It has its own goroutines, and the
  window never waits on it: panes draw what has been indexed so far, and the
  rest fills in.
- **Detection works on the index.** It runs on your machine once indexing
  ends, and its findings are saved with the index, so a capture opened again
  shows them at once. Changing a threshold or a watch rule runs it again.
- **The window is native.** [Gio](https://gioui.org/) draws it on the GPU
  through Direct3D 11.
- **The only network call is opt-in.** At first launch a strip along the
  top asks whether to check for updates daily. If you agree, PulseMap asks
  GitHub at most once a day whether a newer release exists and says so; it
  never downloads anything. Say no and it makes no network calls at all.

The index holds addresses, ports and times from your captures, so it's as
sensitive as the captures themselves, and it never leaves your profile.
"Clear index cache" empties it.

Very large captures have limits in 1.0: the index takes up to about a million
endpoints, 1.5 million conversations and 3 million flows, and packets past
those are counted but not drawn.

Every push runs the tests on GitHub Actions on Windows x64 and arm64, with a
headless render check of each pane, and the engine's tests on Linux too. The
readers, decoders and filter parser are fuzzed.

## Install

Everything is on the
[releases page](https://github.com/GamehunterKaan/PulseMap/releases):

- **MSI**, for x64 or arm64. Installs for all users, adds `pulsemap` to the
  PATH and PulseMap to the Start menu, and adds it to right-click → Open with
  for `.pcap` and `.pcapng` files. It opens those files only where no other
  program does yet, so it won't take them from Wireshark; "Make PulseMap the
  default for captures" opens Windows' Default apps page if you want it to.
  It needs an administrator's approval.
- **Zip**, for x64 or arm64: `pulsemap.exe`, to run from anywhere without
  installing it or admin rights.
- **winget**: `winget install GamehunterKaan.PulseMap`.
- **From source**, with Go 1.27:
  `go install -tags noopengl github.com/GamehunterKaan/PulseMap/cmd/pulsemap@latest`
  with `CGO_ENABLED=0`.

PulseMap isn't code-signed yet, so SmartScreen and the installer's admin
prompt name an unknown publisher. `SHA256SUMS.txt` on the release page lists
every file's checksum, so you can check what you downloaded.

Settings and the layout are kept in `%APPDATA%\PulseMap`, the index cache and
logs in `%LOCALAPPDATA%\PulseMap`. Uninstalling removes the program and
leaves those.

## What's next

These aren't in 1.0; each is tracked as an issue in the
[After v1.0 milestone](https://github.com/GamehunterKaan/PulseMap/milestone/6):

- live capture through Npcap;
- reading a capture from stdin (`pulsemap -`);
- host names, from the capture and from opt-in DNS lookups, and locations
  (GeoIP) for public addresses;
- a protocol breakdown of the packets shown;
- Linux and macOS builds;
- code signing for the exe and the MSIs;
- room for larger captures than the 1.0 limits above.

The screenshots show the Neris botnet capture from the
[CTU-13 dataset](https://www.stratosphereips.org/datasets-ctu13) (Stratosphere
Laboratory, Czech Technical University in Prague). The videos show it too, along
with a backbone capture from the [MAWI archive](https://mawi.wide.ad.jp/mawi/)
(WIDE Project).
