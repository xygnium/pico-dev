# temp-sense Operator's Manual

> **Planned change:** the attic Pico will push its data to logserv the way
> esp32-dev/ambient does, replacing the pull model described here. Until that
> is built, this document describes current behavior. See ../attic/BG-FARS.md,
> "Data offload (planned)".

A Pico W reads up to 20 DS18B20 probes on a shared 1-Wire bus at a fixed
interval (5s today — see "Sample rate & retention"), timestamps each
reading against a battery-backed DS3231 RTC, and logs to a ring buffer on
the SD card. `collector.py` pulls pending readings off the device over UDP
and stores them in a SQLite database — normally running continuously
inside the `temp-collector` Podman container
(`~/containers/temp-collector/`), not invoked by hand or by cron. See
that project's own `README.md`, `RECOVERY.md`, and `ACCEPTANCE.md` for
container-level operations (backup, disaster recovery, what's been
verified) not repeated here.

All device commands below are sent with `udp_client.py`, run from this
directory (`~/repos/pico-dev/temp-sense`):
```
./udp_client.py table               # send one command, print the reply
./udp_client.py                     # no args: prompts for a command
./udp_client.py --host <ip> table   # if the Pico's address has changed
```
The default address (`192.168.1.120`) is hardcoded in `udp_client.py`,
`collector.py`, and `ice_bath_id.py` — see "No reply from the device"
under Troubleshooting if it changes.

## Normal operation

The collector runs continuously as the `temp-collector` container, polling
on its own schedule — currently every 30 minutes
(`~/containers/temp-collector/config/collector.conf`'s `interval_seconds`,
editable live, no restart needed). Day to day, there's nothing to invoke
by hand — see `~/containers/temp-collector/README.md`'s "Operating: the
short version" for `ctl.sh`/`podman logs` commands (not repeated here).

Readings land in `data/temp_sense.db` (SQLite): a `readings` table
(columns: `timestamp_epoch, label, timestamp_utc, temp_c, valid`) and a
`sensors` table (`id, romcode, label`). The wire's `sensor_id` is only a
transport shorthand — `collector.py` resolves it to the sensor's current
location label immediately, using the `sensors` table, so `readings` is
keyed by label rather than by an index that's meaningful only within one
pull. `valid` is `1` for a real CRC-checked reading and `0` when that
sensor didn't respond or failed its CRC that cycle (the row is still
written, with `temp_c` meaningless) — a sensor going quiet shows up as a
run of `valid=0` rows rather than silently disappearing from the log.

Quick manual query:
```
python3 -c "
import sqlite3
conn = sqlite3.connect('/home/mike/containers/temp-collector/data/temp_sense.db')
print(conn.execute('select * from readings order by timestamp_epoch desc limit 10').fetchall())
"
```

A single failed poll cycle (device unreachable, or a packet failed CRC
past the device's configured retry budget) is logged and skipped, not
fatal to the running container — the device only advances its watermark
on a confirmed final ACK, and rows are deduped by the `readings` table's
own `(timestamp_epoch, label)` primary key, so nothing is lost or
duplicated by the next cycle retrying.

**Running `collector.py` by hand** still works as a one-shot pull, for
local testing or a one-off check outside the container:
```
./collector.py --db-path <path-to-a.db>
```
Exit status `0` on a complete pull, `1` if it gave up partway — same
retry-is-always-safe guarantee as above. This is the same code the
container runs, so it's a reasonable way to test the wire protocol
against a firmware change without touching the container at all.

**A manual pull consumes the readings it fetches.** The device advances
its watermark once the pull is ACKed, so anything pulled into a test
database will never be offered to the container again — those readings
are missing from `temp_sense.db` for good. Point a manual pull at the
live database (`~/containers/temp-collector/data/temp_sense.db`) unless
losing that window of data is acceptable. A fresh test database also
needs its own sensor table first (see "Reading sensor locations" below).

A pull refuses to run if the `sensors` table is empty — see "Reading
sensor locations" below.

### Reading sensor locations

Fetches the device's current persistent sensor table (index, romcode,
label) into the `sensors` table and exits — it does not pull readings.
It's a full replace, not a merge (the device's table is the source of
truth). Run it once before the first pull, and again after adding a
sensor or relabeling one (see "Adding a new sensor" below); it's never
fetched automatically as part of a normal pull.

For the exact command (podman-exec vs. running `collector.py` directly on
the host, and the container-running caveats for each), see
`~/containers/temp-collector/README.md`'s "First-time setup / after
adding a sensor" section — not repeated here.

## Sample rate & retention

`config sample <ms>` sets how often every sensor is read (default 5000ms,
bounds 1000–3600000ms). It's a runtime command, but the sampling loop only
reads it once, before it starts — so **a change takes effect on the next
reboot, not live**. Set it, then send `reboot` (or power-cycle/reflash) to apply it.
`config get`'s `sample_interval_ms=...` reports the *stored* value (updated
immediately by `config sample`) — not necessarily what the currently-running
loop is actually doing, which stays at whatever it read at its last boot
until you reboot again. There's no in-band way to query the live cadence;
watch the timestamp spacing between reads if you need to confirm it.

The SD ring holds a fixed 2,097,152 records total, shared across all active
sensors — one sampling round ("set") uses `N_sensors` of them. So retention
before the ring wraps (oldest unconfirmed data starts getting overwritten)
is:

```
retention = 2,097,152 / N_sensors × sample_interval
```

| N_sensors | 5s interval | 30s interval | 60s interval |
|---|---|---|---|
| 3 (today) | ~40 days | ~243 days | ~486 days |
| 20 (planned production ceiling) | ~6 days | ~36 days | ~73 days |

Wraparound isn't signalled in-protocol (see the protocol doc's note on
this), so it's on the operator to keep the collector *container* running
often enough relative to whatever retention the chosen interval/sensor-count
combo gives. In practice, with the container polling every 30 minutes,
there's a comfortable margin at any interval/sensor-count combination in
this table — this matters most if the container itself is ever expected
to be down for an extended stretch (not just a single missed poll), e.g.
during a host migration or an extended remote deployment between site
visits.

## Adding a new sensor

A sensor's index in the persistent table is stable across reboots — it
only changes on an explicit registration, never as a side effect of which
probes happen to answer a boot's bus scan. Add sensors **one at a time**,
and test each before adding the next:

1. **Stop the collector** (`cd ~/containers/temp-collector && ./ctl.sh
   stop`) for the duration of this process — the sensor roster is in flux
   and pulled data shouldn't be trusted until it's done.
2. Physically connect **one** new probe to the 1-Wire bus.
3. Reboot the Pico (power-cycle, or reflash) so the boot-time scan finds
   it. The device auto-registers any new romcode at the next free table
   index with the placeholder label `unlabeled` and logs how many new
   sensors it found.
4. Check `table` to find the new probe's index and confirm it shows up as
   `unlabeled`.
5. Name it: `label <index> <location string>` (e.g. `label 3 attic` or
   `label 3 outdoor north wall` — multi-word strings are fine).
6. Verify: `table` again, confirm the new location string is there, and
   let a few sample cycles pass to sanity-check the reading looks
   reasonable (`read`, or `sd` for ring status).
7. Repeat from step 2 for the next probe, if any.
8. Once all additions are done, refresh the sensor table with the
   finished roster (see "Reading sensor locations" above — use the
   host-run form, since the collector is still stopped and `podman exec`
   needs it running), then **restart the collector** (`./ctl.sh start`).

## Full reset (wiping the logger)

There is no in-place removal of a single bad sensor, and no partial-wipe
command — `format` always erases everything on the SD card together (the
ring, `config.dat`, and `labels.dat` alike, since it's a full card
reformat, not a per-file delete). So a full reset is the only reset there
is; use this procedure whenever you need one, for example:

- **A sensor has gone bad** and needs to drop off the roster (no in-place
  removal exists — this is the only way to retire one).
- **Starting the logger over from scratch** — a new deployment, a card
  swap, or discarding accumulated history entirely.

Steps:

1. **Stop the collector** (`cd ~/containers/temp-collector && ./ctl.sh
   stop`).
2. `format` (see the command reference below). Any unconfirmed readings
   are lost; that's accepted as part of a full reset.
3. Reattach only the probes that should be on the new roster (all of them,
   for a fresh start; only the good ones, if retiring a bad sensor), then
   reboot so the boot-time scan registers them fresh (see "Adding a new
   sensor" above for naming each one).
4. Re-apply any non-default settings — `format` erased `config.dat`, so
   the retry policy and sample interval are back to their defaults (check
   with `config get`; see "Sample rate & retention" for the reboot a
   `config sample` change needs). The RTC is not on the SD card and keeps
   its time.
5. Refresh the sensor table with the new roster (see "Reading sensor
   locations" above — host-run form, since the collector is stopped),
   then **restart the collector** (`./ctl.sh start`).

`format` only touches the device. Readings already collected stay in
`temp_sense.db`; to wipe those as well, see
`~/containers/temp-collector/README.md`'s "Resetting the database".

## Command reference

All of these are sent as `udp_client.py <command>` (see the intro above).

| `udp_client.py` command | Effect |
|---|---|
| `table` | The persistent sensor table: index, romcode, label for every registered probe (including one not currently on the bus — its readings show as invalid rather than disappearing). |
| `label <index> <string>` | Rename the probe at table index `<index>` (from `table`). Max 23 characters; spaces allowed. Only renames an existing entry — entries are auto-created at boot. |
| `config get` | Show the retry policy (`max_retries`, `retry_interval_ms`) that `collector.py` reads at session start, plus the *stored* `sample_interval_ms` — which may not be what the running loop uses until the next reboot (see "Sample rate & retention"). |
| `config set <max_retries> <retry_interval_ms>` | Update the retry policy. Bounds: retries 1–255, interval 100–600000ms. Defaults: 5 / 5000ms. |
| `config sample <ms>` | Set the sampling interval for the next reboot (see "Sample rate & retention" above — **not live**). Bounds: 1000–3600000ms. Default: 5000ms. |
| `settime YYYY-MM-DD HH:MM:SS D` | Set the RTC. `D` is day-of-week, 1=Monday. Send **UTC** — `udp_client.py settime` (no args) does this for you from your host clock. |
| `sd` | Ring buffer status: capacity, records stored, seq range, confirmed watermark, backlog. |
| `read` | Latest reading for each registered probe, one line per probe (by romcode, with its own timestamp — a probe that stopped reporting shows a stale time). Leads with a warning if the RTC isn't set. |
| `format` | **Destroys everything on the SD card** — the ring, `config.dat`, and `labels.dat` alike, since it's a full card reformat, not a per-file delete. Requires the exact confirmation token; `udp_client.py format` prompts before sending it. |
| `reboot` | Restart the device (e.g. to apply a `config sample` change). Nothing is destroyed — the ring/config/label tables are all on SD and survive untouched — so no confirmation token is needed. |

## Troubleshooting

- **"rtc: clock not set" at boot, or "warning: rtc not set" in `read`
  output** — every timestamp will be wrong until you run
  `./udp_client.py settime`.
- **No reply from the device** — check it's on the network, and that
  nothing else has the serial console (`fuser -v /dev/ttyACM0`) if you
  need to check the boot log. If its DHCP address has changed, `--host`
  fixes `udp_client.py` for one command, but the container has no
  `--host` setting: edit `HOST` in `collector.py` (bind-mounted into the
  container) and run `./ctl.sh restart`.
- **Reply is just `temp-sense ack: <your command>`** — the device didn't
  recognise the command (typo, or wrong arguments for a command it only
  matches exactly, like `sd` or `reboot`) and echoed it back instead of
  running it.
- **`collector.py` exits 1** (standalone/manual run) — just rerun it; see
  "Normal operation" above for why this is always safe. Inside the
  running container this happens automatically — a failed cycle is
  logged and retried next cycle, no operator action needed; check
  `podman logs temp-collector` if it keeps failing.
- **"sensors table is empty" / "sensor_id N not in the sensors table"** —
  see "Reading sensor locations" above; the device's roster has changed
  (or this is a fresh database) and the local copy needs refreshing.
- **Container-specific issues** (won't start, `podman logs` shows
  nothing despite new data appearing, backup/recovery) — see
  `~/containers/temp-collector/README.md`, `RECOVERY.md`, and
  `ACCEPTANCE.md`, which cover the container's own operational history
  and known gotchas rather than duplicating them here.
- **Ring backlog growing** — check `sd` status; if the collector has been
  down long enough to threaten wraparound (permanent data loss for the
  oldest unconfirmed records), get it running again soon — this protocol
  does not signal wraparound in-band.
- **CRC errors on reads, worse with more sensors/longer wire** — before
  suspecting the pull-up value, check the bus *topology*. Mixing a very
  short stub (e.g. a sensor 20mm from the logger) with long branches
  (e.g. others 6+ meters out) on the same trunk causes impedance-mismatch
  reflections at the near tap that corrupt the bus's fast edges for every
  sensor, not just the close one — confirmed on this hardware: removing
  the near sensors eliminated the CRC errors on the far ones, while
  pull-up changes (2.2K, then 1K) had not. Prefer a single consistent run
  length (avoid very short stubs on a bus that also has long branches)
  over further pull-up tuning if errors persist across a stronger pull-up.
