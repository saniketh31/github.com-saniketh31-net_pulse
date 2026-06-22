# github.com-saniketh31-net_pulse

# Net_pulse

Real-time network topology visualizer with latency and packet loss monitoring across nodes.

## What it does

- Maps live connections between network nodes
- Tracks latency and packet loss per link in real time
- Flags degraded or unreachable nodes visually
- Displays live topology graph with color-coded health indicators (green / yellow / red)
- Auto-refreshes every few seconds — no manual refresh needed

## Tech Stack

| Layer | Tools |
|---|---|
| Network probing | `scapy`, `ping3` |
| Backend | Python |
| Dashboard | Streamlit |
| Visualization | `networkx`, `matplotlib` / `pyvis` |

## Project Structure

```
net_pulse/
├── app.py              # Streamlit dashboard entry point
├── probe.py            # Ping and traceroute logic (scapy / ping3)
├── graph.py            # Network graph construction and health scoring
├── config.py           # Node list and thresholds (latency, loss %)
└── requirements.txt
```

## Setup

```bash
git clone https://github.com/saniketh31/net_pulse
cd net_pulse
pip install -r requirements.txt
streamlit run app.py
```

> Requires root/admin privileges for raw socket access (scapy).

## How it works

1. `config.py` defines the list of nodes to monitor (IPs or hostnames)
2. `probe.py` pings each node periodically and records latency + packet loss
3. `graph.py` builds a `networkx` graph and assigns health scores to edges
4. `app.py` renders the live topology on a Streamlit dashboard, refreshing every N seconds

## Health thresholds (configurable)

| Status | Latency | Packet Loss |
|---|---|---|
| Healthy | < 50ms | < 2% |
| Degraded | 50–150ms | 2–10% |
| Critical | > 150ms | > 10% |

## Demo

> *(Add screenshot or screen recording here once built)*

## Future scope

- Alert system (email / webhook) on node failure
- Historical latency graphs per node
- Support for SNMP-based monitoring
