# Modbus SCADA Simulation: Discovery, Exploitation, and Hardening

## Project Overview
A hands-on OT/ICS security lab demonstrating Modbus/TCP discovery, packet inspection, unauthenticated process manipulation, honeypot deployment, and firewall-based network segmentation.

## Architecture
Ubuntu Host
  |
  +-- Docker Network: scadanet
       |
       +-- OpenPLC: 172.30.0.10
       +-- Pump Simulator: 172.30.0.20
       +-- Conpot Honeypot: 172.30.0.30
       +-- Engineering Workstation: 172.30.0.50

Firewall policy:
- Allow engineering workstation to TCP 502.
- Block other clients from TCP 502.

## Technologies
- Ubuntu Linux
- Docker
- OpenPLC
- Python and PyModbus
- Nmap
- TShark
- Metasploit Framework
- Conpot
- iptables

## Lab Tasks
1. Environment setup and Docker networking.
2. OpenPLC deployment.
3. Python Modbus simulator development.
4. Modbus service discovery.
5. Modbus packet capture and analysis.
6. Metasploit Modbus read/write testing.
7. Conpot ICS honeypot deployment.
8. Firewall hardening and access-control validation.

## Validation Results
- 10 validation checks passed.
- 0 validation checks failed.
- 2 limitations documented.

### Firewall Results
- Unauthorized client: TCP 502 filtered.
- Authorized engineering client: TCP 502 open.
- Firewall ACCEPT and DROP rules verified.
- Firewall packet counters confirmed traffic matching both rules.

### Documented Limitations
- Nmap identified the Modbus service but did not independently enumerate unit ID 1. Python Modbus client verification confirmed unit ID 1.
- Conpot service startup was verified, but scanner interaction was not independently confirmed in its logs.

## Evidence
See the evidence directory for:
- Modbus packet capture.
- Nmap discovery results.
- Metasploit read/write outputs.
- Conpot startup log.
- Firewall scan results and rules.
- Final validation report.

## Security Lessons
- Modbus/TCP does not provide built-in authentication or encryption.
- Reachable clients can read and modify process values.
- Packet capture exposes Modbus communication.
- Honeypots can support OT threat detection.
- Network segmentation limits unauthorized access.

## Responsible Use
This project is for education and authorized security testing in an isolated lab environment only.
