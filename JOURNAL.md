---
title: "Ethernet Switch"
github: "https://github.com/anandsathy/ethernetswitch/tree/main"
description: "I have noticed that managed ethernet switches are fairly simple compared to their price. I want to learn how to build one (and if it's good enough, distribute it!)."
created_at: "2026-12-02"
total_time: "6h 18m"
---

# December 2, 2026: Set Goals and Target Specs
<!-- fabricate:entry 4450 -->

## 16-Port 2.5G PoE+ Managed Switch

## Goal

I want to build a managed 16-port 2.5GBASE-T PoE+ switch with 2 SFP+ uplinks that can be daisy-chained together. I want it to fit into a 10" rack so that other homelabbers with limited space and budget can use it and mount it easily. I'd also like (if possible) to emulate Ubiquiti's Etherlighting. I think it's a really cool and useful feature, and it will be fun to try to design myself.

## Target Specs

| Item | Target |
|---|---|
| **Audience** | Homelabbers with limited space and budget |
| **Form Factor** | 1U, 10-inch rack |
| **Copper Ports** | 16 × 10M/100M/1G/2.5GBASE-T, RJ45, 2×8 stacked |
| **Uplinks** | ~~2 × SFP+ (10G)~~ 4 × SFP+ (10G) |
| **PoE** | 802.3at PoE+ on all 16 ports (30 W per port at the PSE) |
| **PoE Budget** | 240 W total with per-port priority (not 16 × 30 W) |
| **Port Lighting** | Per-port RGB light into the plug (to signify VLANs, etc.) |
| **Management** | Managed switch: OpenWrt or maybe custom firmware/software |
| **Input** | External 54 V DC brick |
| **Goal** | Learning project first, then eventually a design other homelabbers can build or buy |

## Plan

1. Research parts and BOM
2. Design switch in KiCad
3. Build switch
4. Deploy switch
5. Improve and repeat

## Notes

- Chip: RTL9303?

![](https://fabricate.hackclub-assets.com/1910a414cc2b0bb6d100e5ae14fe8338027771f4d2fd83df68241b1438825688/image-png/image.png)
Above: a switch with the RealTek Chip I was looking at

**Total time spent: 6h 18m**
