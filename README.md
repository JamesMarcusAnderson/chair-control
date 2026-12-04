# Chair Control

Chair Control is an original owner tool for power wheelchairs (power mobility devices). It runs entirely in a phone or computer browser — nothing to install — and helps the person who rides the chair:

- read what the chair is saying, in plain English, as its parts talk to each other
- translate fault codes for R-net, VR2 / VSI, and LiNX chairs from the manufacturers' published tables
- see the chair's drive and seating settings, back them up before anything changes, and restore them in one tap

It starts with a **practice chair**: a virtual R-net chair inside the page. Every button works and nothing real can break. Learn the whole tool on it first.

Live on BareBoard: https://www.bareboard.org/pmd-control.html

## The safety rule for real hardware

**On a real chair, version 1 is read-only.** It listens and reads — messages, fault codes, and settings — and it never writes to a real chair.

Why: the reading path is proven from captured sessions, but the writing path has not yet been proven on a live power module on the bench. This tool does not guess at writes to a machine a person's body depends on. The full changing flow — unlock, automatic backup, range-checked change, one-tap restore — works today on the practice chair, and moves to real chairs only when the bench proof lands.

Two more rules that have no exceptions:

- **Backup before write.** Unlocking first saves a backup of every setting. If the backup cannot be made, writes stay locked.
- **Isolated adapters only.** The chair's bus cable carries 24-volt battery power on the same plug as the data wires. Only a galvanically isolated CAN adapter (rated 2500 volts or better) may ever connect a phone or computer to a chair.

Before any step that touches a plug, cable, motor, brake, actuator, or battery terminal: put the chair on level ground, switch it OFF, disconnect the main battery harness or trip the main circuit breaker, and do not work while seated in the chair.

## Try the simulator

1. Open `index.html` in Chrome (Android or desktop) — or serve this folder with any static file server.
2. Leave **Practice chair (recommended first)** selected and press **Connect**.
3. Watch the bus monitor, open **Fault codes** and inject a practice fault, then open **Settings**, unlock (a backup is saved automatically), change a value, and restore it.

No cables, no chair, and no risk are needed for the practice chair.

## Connecting to a real R-net chair (reading only)

1. Park the chair on level ground, switch it off, and do not sit in it.
2. Plug an **isolated** USB-to-CAN adapter (for example the isolated CANable model, which speaks SLCAN) into the chair's round 4-pin bus cable.
3. Plug the adapter into your phone or computer with this page open in Chrome.
4. Pick **My real R-net chair**, pick the USB cable connection, press **Connect**, and choose the adapter from the browser's list.
5. Switch the chair on. Its messages appear under "What the chair is saying."

Works in Chrome on Android and on computers (Chrome / Edge). An iPhone cannot do this in a browser — Apple does not let web pages use USB accessories the way this needs.

VR2 / VSI and LiNX chairs use the fault-code translator in version 1: count the flashing bars or red flashes, enter the count, and get the plain-English meaning and the first check.

## How it is built

Three layers, strictly separated: a transport moves raw CAN frames, a driver per chair platform decodes them, and the page renders plain English. The simulator speaks the same frame model as the real R-net driver, so practice mode exercises the production code path. See `DESIGN.md` for the architecture, the frame model and its honest limits, and the full safety model.

Fault tables and parameter ranges come from BareBoard's published research, compiled from the manufacturers' own public manuals (R-net Technical Manual SK77981-14, PP1A Guide SK73747, R-net On-Board Programming SK78571, PG Drives VR2 documentation, and Dynamic Controls LiNX manuals). If a code is not in the published table, the tool says so instead of inventing a meaning.

## Files

- `index.html` — the standalone page (no BareBoard site chrome, no external assets)
- `pmd-control.js` — transports, drivers, fault tables, and the app
- `style.css` — self-contained styles (base variables plus the app styles)
- `DESIGN.md` — architecture, frame model, safety model, and roadmap
- `LICENSE` — MIT

## Provenance

Original software by James Marcus Anderson, first published as part of [BareBoard](https://www.bareboard.org/) — free education, forever. It is not a copy of any dealer tool (R-net PC Programmer, LiNX Access, Curtis 1313/1314 software) and contains no manufacturer code. It is not affiliated with Curtiss-Wright / PG Drives, Dynamic Controls, or Curtis Instruments; those names identify the chair systems the tool talks to.
