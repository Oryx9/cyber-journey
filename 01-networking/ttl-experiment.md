# TTL experiment: how routers count down a packet's life

Date: 2026-12-05 · Tools: Windows 11 Command Prompt (ipconfig, ping, tracert)

## Goal
I wanted to see how TTL (time to live) works and how routers lower it.

## Setup
My PC is 192.168.1.197. My router (the default gateway) is 192.168.1.1.
![ipconfig](ttl-ipconfig.png)

## Results
| Test | Command | What I saw | What it means |
| --- | --- | --- | --- |
| My PC | ping 127.0.0.1 | TTL = 128 | Windows starts packets at 128 |
| My router | ping 192.168.1.1 | TTL = 64, under 1 ms | The router is directly connected, so no router lowered the TTL |
| A website | ping google.com | TTL = 115, about 64 ms | The reply probably started at 128 and lost 13 on its way back |
| The path | tracert google.com | 8 hops | The packet passes 7 routers before reaching Google |
| TTL limit | ping -i 3 google.com | TTL expired in transit from 10.188.192.89 | The packet died at the third router, which tracert also shows as hop 3 |

## What I noticed
- tracert showed 8 hops, but the reply to my ping lost 13 TTL points. The reply may take a different path back.
- The delay jumped from about 25 ms to 64 ms between hops 6 and 7, where my provider hands traffic to Google.

## What I learned
- Each router lowers TTL by 1. At 0 it drops the packet.
- tracert works by sending packets with TTL 1, 2, 3 and so on. Each router that drops one reports itself.
- I can estimate hops by taking the next standard start value (64, 128 or 255) and subtracting the TTL I see.

## Next time
I will repeat the ping from my Ubuntu VM and compare its TTL (64) with Windows (128).
