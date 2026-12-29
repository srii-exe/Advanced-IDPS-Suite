# Advanced IDPS Suite

A Windows prototype I built for my final-year cybersecurity project to explore how network activity and Bluetooth observations can support incident investigation.

## What I worked on

I used Python to monitor network traffic and explored how an analyst could review suspicious activity alongside device information. The project also included a threat intelligence component.

## Repository guide

| File | Purpose |
| --- | --- |
| [main.py](main.py) | Starting point for reviewing the prototype |
| [bluetooth.py](bluetooth.py) | Bluetooth monitoring component |
| [main.spec](main.spec) | Build configuration for the Windows project |

This repository contains the project’s base code. The packaged Windows application is not included.

## Scope

This is an academic prototype. Detection accuracy and prevention coverage have not been benchmarked here. Treat packet captures as potentially sensitive and use only authorized lab data for evaluation.
