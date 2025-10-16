# Adaptive Fake AP - Professional Penetration Testing Framework

## Overview
A comprehensive framework for authorized wireless penetration testing that demonstrates adaptive fake AP attacks with real-time credential validation.

## Features
- Rogue AP deployment with hostapd
- Real-time credential validation
- Professional logging and monitoring
- Web-based captive portal
- Automated reporting
- Scope-compliant testing

## Authorization Requirements
- Written permission from network owner
- Defined testing scope and timeframe
- Professional ethics compliance

## Quick Start
```bash
# Clone and setup
git clone <repository>
cd adaptive_fake_ap

# Install dependencies
sudo apt update
sudo apt install hostapd dnsmasq aircrack-ng python3 python3-pip
pip3 install -r requirements.txt

# Configure target
edit config/target_environment.json

# Deploy assessment
sudo ./scripts/deploy_assessment.sh