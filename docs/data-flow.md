# Detection data flow

How a drone detection travels from a sensor to the central pipeline. The
diagram in [`architecture.png`](architecture.png) (source:
[`architecture.mmd`](architecture.mmd)) shows the node topology; this document
walks the path in prose.

## The one-line version

```
sensor → detector → DetectionEmitter → sink(s) → transport → RabbitMQ → consumers
                                         │
                                         ├─ RabbitMQSink ─ AMQP ─────────────┐
                                         ├─ LoRaSink ─ Meshtastic mesh ─ gateway ─ AMQP ─┤
                                         └─ StdoutSink ─ local console        │
                                                                      central exchange
```

Every detector produces the same object — a `DetectionEvent` — and hands it to a
`DetectionEmitter`. The emitter fans it out to the sinks the node is configured
for. What differs between nodes is **only configuration**, never detector code.

## 1. Detectors produce a `DetectionEvent`

Each sensor module turns raw signal into a normalized
`DetectionEvent` (`drone_tools/drone_lora.py`): detector type, timestamp,
optional drone_id / lat / lon / altitude / operator_id / rssi.

- **Wi-Fi Remote ID** (`drone_wifi_remote_id.py`) — parses ASTM F3411 beacon
  frames; combines a Basic ID + Location/Vector from one beacon into a single
  event.
- **BLE Remote ID** (`drone_ble_remote_id.py`) — one ASTM F3411 message per
  advertisement.
- **Audio** (`drone_audio_detection.py`, `drone_audio_monitor.py`) — rotor-noise
  band analysis.
- **RF** (`drone_rf_detection.py`, `drone_rtl_power_detection.py`) — control-link
  energy without Remote ID.
- **Vision** (`drone_description.py`) — `VISION` events from image classification.

Continuous detectors (Wi-Fi, BLE, audio monitor) emit per detection; one-shot
detectors (audio file, RF, RTL) emit once if a drone is found.

Every detector accepts `--emit-config PATH`. Without it, detections only print.
With it, they are also emitted (see `add_emit_args` / `open_emitter`).

## 2. The emitter fans out to sinks

`DetectionEmitter` (`detection_emit.py`) is the decoupling point: a detector
calls `emitter.emit(event)` and never knows where the event goes. The emitter:

1. **(optional) dedups** — `[emit] dedup_interval = 30` suppresses repeat
   detections of the same drone within a window (`DetectionThrottle`), so
   overlapping sensors or multiple sinks don't double-report.
2. **(optional) enriches** — `[emit] classify = true` runs a `drone_db`-backed
   enricher that fills in `manufacturer`/`model` from the Remote ID serial (see
   [the reference DB](#reference-db)) before fan-out.
3. **fans out** — hands the event to each configured sink. **Per-sink failures
   are isolated**: a dead broker or an unplugged radio never stops the other
   sinks or the detector.

Topology is pure config (`[emit] sinks = ...`, see `emit.ini.example`):

| Node role | `sinks =` | Extras |
|---|---|---|
| Connected node | `rabbitmq` | `.[amqp]` |
| Off-grid node | `lora` | `.[lora]` |
| Hybrid / field node | `rabbitmq, lora` | `.[amqp,lora]` |
| Local debugging | `stdout` | — |

`validate_config` checks the INI structure before construction and returns
human-readable errors.

## 3. Sinks carry the event to a transport

- **`RabbitMQSink`** publishes directly to the central broker over AMQP. It runs
  aio-pika on a background loop so its `emit()` is synchronous and non-blocking
  for sync detectors, and `close()` drains pending events so one-shot emits
  aren't lost. It publishes through the shared `drone_tools/amqp.py`
  (`AmqpPublisher`) — the same client the LoRa gateway uses.
- **`LoRaSink`** broadcasts the event over the Meshtastic mesh (`MeshLink`),
  bit-packed to fit Meshtastic's ~237-byte payload, on a private port so it
  stays off the text channel. For off-grid nodes with no network.
- **`StdoutSink`** prints locally.

## 4. Off-grid path: the LoRa → RabbitMQ gateway

An off-grid node's `LoRaSink` broadcast is picked up by any node running the
gateway, `lora_to_queue.py` (`drone-lora-to-queue`). The gateway:

1. receives detection events off the Meshtastic mesh (`MeshLink`),
2. republishes each to the **same** central RabbitMQ exchange as connected
   nodes, with routing key `cddf.detection.{detector}` and link metadata
   (rssi/snr/hops) under a `lora` key.

So a detection made where there is no network still reaches the central pipeline
as soon as *any* node in the mesh has connectivity. The gateway retries the
broker and radio with backoff and reconnects a dropped radio (see
`[lora] reconnect_*` in `lora-to-queue.ini.example`).

The gateway reuses the kismet-queuer INI format, so one node can run both and
point them at one shared config file.

## 5. Central exchange and routing keys

Everything lands on one RabbitMQ topic exchange. Two routing-key namespaces keep
producers separable so consumers opt in explicitly:

- `cddf.detection.{detector}` — drone detections (emit layer + LoRa gateway).
- `kismet.{message_type}.{device_type}` — raw Kismet device/alert stream
  (`kismet-queuer`, a separate daemon; see
  [ADR 001](adr-001-amqp-client-duplication.md) for why it keeps its own AMQP
  client).

The message envelope is shared: `format_detection_message` / `routing_key` /
`event_to_dict` live in `detection_emit.py` and are imported by the gateway so
both emit an identical body (`source`, `hostname`, `timestamp`, `event`, …).

## <a name="reference-db"></a>Reference DB enrichment

The optional classify step matches a Remote ID serial to a catalog row in the
SQLite drone DB (`drone_db.py`, `drone-db` CLI; seed with `drone-db seed`):

1. **CTA-2063-A manufacturer code** — a compliant serial begins with a
   four-character assigned code, matched against the `manufacturer_code` column.
2. **Name embedding** — some serials embed the model/manufacturer name.

The matched make/model is attached to the event as local-only fields; they are
*not* put on the LoRa wire (bandwidth), only used for direct publishes and by
the gateway on the receiving side.

## Where to look in the code

| Concern | Module |
|---|---|
| Event shape / codec | `drone_tools/drone_lora.py` (`DetectionEvent`, `encode_event`) |
| Fan-out, sinks, config | `drone_tools/detection_emit.py` |
| Shared AMQP client | `drone_tools/amqp.py` |
| LoRa radio link | `drone_tools/drone_lora.py` (`MeshLink`) |
| Off-grid gateway | `drone_tools/lora_to_queue.py` |
| Reference DB / classify | `drone_tools/drone_db.py` |
| Raw Kismet stream | `kismet-queuer/src/kismet_to_queue.py` |
