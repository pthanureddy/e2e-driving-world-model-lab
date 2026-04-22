# E2E Driving World Model Lab

Starter PyTorch repo for experimenting with end-to-end driving models that combine a BEV encoder, waypoint policy head, latent world model, and lightweight closed-loop evaluation.

## Implemented now
- Synthetic BEV sequence dataset
- CNN + Transformer encoder
- Waypoint prediction head
- Latent transition model
- Training and evaluation entry points
- Basic tests and CI

## Still needed before this becomes a finished flagship project
- Public dataset adapter (for example nuScenes mini)
- Result figures and benchmark tables
- Ablations and experiment tracking
- Better visualization and README polish
