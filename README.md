# One-round MiLONE

Research code and selected experiment records for distributed Nash equilibrium seeking.
This project adapts the MiLONE reference implementation with a one-round neighbor exchange,
peer-coordinate momentum, and a local curvature cap on the own-action step.

## Results

- [Higher-condition stress test](milone_stress_frontier_results/summary.json) compares the capped and uncapped single-round algorithms. The capped variant passed all 256 paired settings.
- [Cross-graph results](milone_graph_transfer_results/summary.json) cover six-player rings, paths and grids. [Independent path tuning](milone_path_adjustment_results/summary.json) records the effect of changing the disagreement gain.
- [Lyapunov derivation](milone_stress_frontier_results/sector_proof.tex) and [numerical checks](milone_stress_frontier_results/sector_certificate_summary.json) describe per-instance certificates.
- [IPC latency](milone_ipc_results/ipc_latency.png) and [TCP loopback results](milone_tcp_results/summary.json) report real local process communication for the earlier versions. TCP used one host.

## Run

Use Python 3.11+ with CPU PyTorch.

```sh
python -m pip install -r requirements.txt
python milone_graph_transfer.py check
python milone_sector_certificate.py probe
```

Experiment scripts use fixed seeds and local result directories. To reproduce a full sweep, run in a fresh work copy and move its existing result directory aside first. For the graph transfer example, run `python milone_graph_transfer.py run`.

The reference subsection bundles the source, selected checkpoint and baseline settings needed by these scripts. Its original README describes the complete upstream verification package. See the included license.
