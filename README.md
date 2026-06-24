# NATS Cluster Template

Three-node NATS cluster for PUDA. Each folder maps to one physical machine.

```
machine1/   ← nats1  +  NATS UI (port 31311)
machine2/   ← nats2
machine3/   ← nats3
```

## Setup

On each machine, copy the matching folder, create a `.env` from `.env.example`, and fill in the Tailscale IPs:

```bash
cp .env.example .env
```

| Variable   | machine1 | machine2 | machine3 |
|------------|----------|----------|----------|
| `HOST_IP`  | this machine's Tailscale IP | this machine's Tailscale IP | this machine's Tailscale IP |
| `NATS1_HOST` | — | machine1 IP | machine1 IP |
| `NATS2_HOST` | machine2 IP | — | machine2 IP |
| `NATS3_HOST` | machine3 IP | machine3 IP | — |

Then start the node:

```bash
docker compose up -d
```

## Ports

| Port | Purpose |
|------|---------|
| `4222` | NATS client connections |
| `6222` | Cluster (route) traffic — must be reachable between machines |
| `8222` | HTTP monitoring |
| `1883` | MQTT |
| `31311` | NATS UI (machine1 only) |

## PUDA client URLs

```
nats://<machine1-ip>:4222
nats://<machine2-ip>:4222
nats://<machine3-ip>:4222
```

## NATS UI

```
http://<machine1-ip>:31311
```
