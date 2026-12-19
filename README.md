# System Monitoring Agent

A Python-based monitoring agent that tracks system health on Linux and sends alerts when usage goes over set limits.

## Features
- Monitors CPU usage, RAM usage, disk usage and running processes
- Threshold-based alerts for identifying system issues
- Runs as a systemd service: starts automatically on boot and monitors continuously

## Requirements
- Linux (tested on [Ubuntu version])
- Python 3
- [Libraries used, e.g. psutil]

## Installation
1. Clone the repository:
   git clone https://github.com/sahaltp/system-monitoring-agent.git
2. Install dependencies:
   pip install [library name]
3. Set your thresholds in [config file or script name]

## Usage
Run manually:
   python3 [script name].py

Run as a service:
   sudo cp [service file name].service /etc/systemd/system/
   sudo systemctl daemon-reload
   sudo systemctl enable --now [service name]

## How alerts work
[One or two lines: for example, alerts are printed to the log / saved to a file / sent by email when a metric passes its threshold.]

## Author
Muhammed Sahal TP