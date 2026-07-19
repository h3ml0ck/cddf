# ADR 001: Two AMQP clients, on purpose

**Status:** Accepted

## Context

CDDF has three components that publish to the same RabbitMQ topic exchange:

- `drone_tools`' `RabbitMQSink` (`detection_emit.py`)
- the LoRa → RabbitMQ gateway (`lora_to_queue.py`)
- the standalone `kismet-queuer` app (`kismet-queuer/src/kismet_to_queue.py`)

The first two share a single AMQP client, `drone_tools/amqp.py` (`AmqpPublisher`,
`build_amqp_url`) — connect / declare-exchange / publish-with-reconnect live in
one place. The third, `kismet-queuer`, keeps its **own** copy of that logic even
though it looks nearly identical.

This duplication is deliberate. This ADR records why, so a future reader does
not "fix" it by force-sharing the code.

## Decision

Keep `kismet-queuer` decoupled from `drone_tools`. Do **not** make it import
`drone_tools/amqp.py`.

## Rationale

- **Independent deployability.** `kismet-queuer` ships and installs on its own —
  its own `requirements.txt`, its own systemd unit, its own Ansible role, run as
  a dedicated low-privilege `kismet-queuer` user. It is meant to run on nodes
  that do **not** have the `drone_tools` package (or its numpy/scapy/openai
  dependency tree) installed at all. Coupling it to `drone_tools` would drag that
  whole tree onto a box whose only job is bridging a WebSocket to a queue.
- **Different lifecycles.** The two publish loops have genuinely different shapes
  (Kismet's WebSocket reconnect/backoff state machine vs. the emitter's
  fire-and-forget sink). The overlap is the ~40 lines of AMQP boilerplate, not
  the surrounding logic.
- **Small, stable surface.** The duplicated code is a thin, rarely-changing
  wrapper over aio-pika. The cost of the copy is low and the blast radius of a
  shared change (touching a separately-deployed daemon) is not.

Within `drone_tools`, by contrast, `RabbitMQSink` and the LoRa gateway *are* in
the same package and installed together, so sharing `amqp.py` there is the right
call and is what we do.

## Consequences

- Bug fixes or behavior changes to AMQP publishing must be applied in **two**
  places when they affect both sides (e.g. the `${VAR}` credential expansion was
  added to both `drone_tools/amqp.py` and `kismet_to_queue.py`).
- To keep them from drifting, both copies deliberately mirror each other:
  same routing/log-safety conventions (log exception *type* only, never the URL),
  same "return False, don't raise" contract, same reconnect-on-publish behavior.
- If the shared boilerplate ever grows large or fast-moving, revisit this and
  consider extracting a tiny dependency-free package that both can depend on.
