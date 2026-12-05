# TTL experiment: how routers count down a packet's life

Date: 2026-12-05 · Tools: Windows 11 Command Prompt (ipconfig, ping, tracert)

## Goal
I wanted to see how TTL (time to live) works and how routers lower it.

## Setup
My PC is 192.168.1.197. My router (the default gateway) is 192.168.1.1. I ran every test from the Windows Command Prompt on my own PC.

![ipconfig](TTL-pics/ttl-ipconfig.png)

## Tests

### 1. My own PC: `ping 127.0.0.1`

![ping localhost](TTL-pics/ttl-ping-localhost.png)

127.0.0.1 always points back to my own PC, so no router touches the packet. The TTL is 128, so Windows starts packets at 128.

### 2. My router: `ping 192.168.1.1`

![ping router](TTL-pics/ttl-ping-router%20.png)

The TTL is 64 and the reply took under 1 ms. The router is directly connected, so no router lowered the number. This shows that my router starts packets at 64.

### 3. A website: `ping google.com`

![ping google](TTL-pics/ttl-ping-google.png)

The TTL is 115 and the reply took about 64 ms. The reply probably started at 128, so it lost 13 on its way back to me.

### 4. The path: `tracert google.com`

![tracert](TTL-pics/ttl-tracert.png)

The trace shows 8 hops. Hop 1 is my router (192.168.1.1). Hop 2 is probably my internet provider's modem. Hops 3 to 6 use private addresses inside my provider's network. Hops 7 and 8 are Google. The delay jumps from about 25 ms to 64 ms between hops 6 and 7, where my provider hands the traffic to Google.

### 5. Making the packet die: `ping -i 3 google.com`

![ping with TTL 3](TTL-pics/ttl-ping-ttl3.png)

The `-i 3` option sets the TTL to 3. The reply said "TTL expired in transit" and came from 10.188.192.89. That address is hop 3 in my tracert, so the packet died at the third router, as expected.

## Summary

| Test | Command | What I saw | What it means |
| --- | --- | --- | --- |
| My PC | ping 127.0.0.1 | TTL = 128 | Windows starts packets at 128 |
| My router | ping 192.168.1.1 | TTL = 64, under 1 ms | The router is directly connected and starts packets at 64 |
| A website | ping google.com | TTL = 115, about 64 ms | The reply probably started at 128 and lost 13 on its way back |
| The path | tracert google.com | 8 hops | The packet passes 7 routers before reaching Google |
| TTL limit | ping -i 3 google.com | TTL expired in transit from 10.188.192.89 | The packet died at the third router, which is also hop 3 in tracert |

## What I noticed
- tracert showed 8 hops, but the ping reply lost 13 TTL points. A reply can take a different path back, and some devices do not show up in tracert.
- The biggest delay jump is where my provider hands traffic to Google.

## What I learned
- Each router lowers TTL by 1. When it reaches 0, the router drops the packet.
- tracert sends packets with TTL 1, 2, 3 and so on. Each router that drops one reports itself, which builds the list of hops.
- Windows starts at 128. Linux, macOS and my router start at 64.

## Next time
I will repeat the ping from my Ubuntu VM and compare its TTL (64) with Windows (128).
