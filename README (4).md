# VLSM Network Design

A Cisco Packet Tracer network that splits one address range into three differently
sized pieces, one for each department, so no addresses are wasted.

## What it does

One router connects three departments. Each department has its own switch and
computers, and each gets a network sized to fit how many computers it needs.

| Department | Network | Size (usable computers) |
| ---------- | ------------------- | ----------------------- |
| Admin      | 192.168.50.0/26     | 62                      |
| Sales      | 192.168.50.64/27    | 30                      |
| HR         | 192.168.50.96/28    | 14                      |

Giving each department a piece that matches its size is called **VLSM**
(Variable Length Subnet Masking). It is a common networking skill because it
saves address space instead of giving every department the same big block.

## Files

- `VLSM-Network.pkt` — the network itself, opened in Cisco Packet Tracer
- `network-diagram.png` — a picture of the setup, so you can see it without
  having Packet Tracer installed

## How to open the network

1. Install Cisco Packet Tracer (free from Cisco's Networking Academy site).
2. Download `VLSM-Network.pkt`.
3. Open it in Packet Tracer. Wait about 30 seconds for the link lights to settle
   so every connection shows green.
