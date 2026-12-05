# Volatility Waves × Monte Carlo Paths

![Python](https://img.shields.io/badge/python-3.8%2B-blue) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

A stochastic-volatility simulation with two animated panels side by side. One is an evolving 3D volatility surface with clustered shocks. The other shows 30 Monte Carlo price paths whose drift and dispersion react to those shocks.

## What it shows

- **Volatility surface** that evolves over time, with clustered shock events that ripple across it
- **30 Monte Carlo price paths** whose slopes change as volatility spikes
- Rotating 3D camera, 400+ frame animation

## Quick start

```bash
git clone https://github.com/kartikeykhanna/volatility-waves-monte-carlo.git
cd volatility-waves-monte-carlo
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Project structure

| File | Role |
|---|---|
| `stochastic_model.py` | Volatility surface and shock generation |
| `monte_carlo.py` | Monte Carlo price-path simulation |
| `surface_renderer.py` | Matplotlib 3D rendering and animation |
| `main.py` | Entry point |

## Tech stack

Python · NumPy · Matplotlib

## License

[MIT](LICENSE)
