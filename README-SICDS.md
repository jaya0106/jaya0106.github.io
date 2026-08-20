# SICDS — Swarm Intelligence Cyber Defence System

A multi-agent simulation that applies swarm intelligence to network anomaly detection — built as a final-year capstone project.

## Overview

SICDS models a swarm of lightweight agents that patrol simulated network traffic the way real swarms (ant colonies, bird flocks, bee colonies) coordinate to sense and respond to their environment. Instead of relying on a single centralized classifier, individual agents share local signals with their neighbors, and threat patterns emerge from the collective behavior of the swarm — the same principle that lets decentralized biological systems detect danger faster than any single member could alone.

The system was tested against both real and synthetic network traffic and reached **70–80% threat detection accuracy** across varied network conditions.

## How it works

1. **Traffic ingestion** — real and synthetic network traffic data is fed into the simulation as the environment the swarm operates in.
2. **Multi-agent simulation engine** — each agent moves through the traffic space, evaluating local conditions and communicating with nearby agents, mimicking collective swarm behavior.
3. **Nature-inspired anomaly detection algorithms** — agents apply swarm-based heuristics (rather than a single fixed rule set) to flag deviations from normal traffic patterns.
4. **Real-time flagging** — anomalies detected by the swarm are surfaced as potential threats for further review.

## Tech stack

- **Python** — core simulation and modeling
- **Multi-agent simulation** — custom engine for agent behavior and coordination
- **Nature-inspired / swarm intelligence algorithms** — anomaly detection logic

## Results

| Metric | Value |
|---|---|
| Threat detection accuracy | 70–80% |
| Test conditions | Real + synthetic network traffic, varied network conditions |
| Team size | 4 |

## My role

I co-designed the swarm-based anomaly detection model and contributed to overall system architecture and intelligent agent design, working alongside a team of 4 to deliver the end-to-end prototype.

## Status

Academic capstone project, completed 2024–2025. Built for research and demonstration purposes rather than production deployment.

---

*Part of my final-year Computer Science degree at Iqra University, Karachi.*
