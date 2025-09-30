# MCP-Langgraph

Lightweight Python microservice prototype for rapid service orchestration and API-driven workflow prototyping.

> Minimal example project that demonstrates small "microservices" (math, weather) with a client and a main entrypoint for experimentation and testing. Files in this repo include `client.py`, `main.py`, `mathserver.py`, and `weather.py`. :contentReference[oaicite:1]{index=1}

## Table of contents
- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development notes](#development-notes)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview
MCP-Langgraph is a compact repo to prototype microservice-style components and how they can be orchestrated locally. It includes simple services (a math service and a weather stub), a client to call those services, and a `main.py` entrypoint to run experiments or glue components together. This is useful for learning service composition, inter-process communication, and building small API-driven examples. :contentReference[oaicite:2]{index=2}

## Features
- Small, easy-to-read Python scripts to demonstrate service behavior.
- Example math service for performing basic computations.
- Example weather service (stub) for prototyping external API-like behavior.
- A simple client and a `main.py` runner to show orchestration patterns.
- Minimal dependency surface (see `requirements.txt` / `pyproject.toml`). :contentReference[oaicite:3]{index=3}

## Requirements
- Python 3.8+ recommended.
- (Optional) virtual environment (venv / conda).
- Install dependencies listed in `requirements.txt` or via `pyproject.toml`. :contentReference[oaicite:4]{index=4}

## Installation
```bash
# clone the repo
git clone https://github.com/shailovesingh/MCP-Langgraph.git
cd MCP-Langgraph

# create + activate virtual env (example)
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# install dependencies (if any)
pip install -r requirements.txt
