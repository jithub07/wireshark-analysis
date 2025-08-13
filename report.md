# Wireshark Capture Report – Task 5

**Date:** August 13, 2025  
**Interface:** Wi-Fi  
**Duration:** Around 1 minute

## Protocols seen in capture
- **DNS** – name lookups for websites.
- **TCP** – standard connection handshakes.
- **TLS** – encrypted HTTPS traffic.
- *(Also saw ICMP from the ping test.)*

## Filters used in Wireshark
- `dns`
- `tcp`
- `tls`
- `icmp`

## Example packets
- DNS query from my system to 8.8.8.8 asking for a domain.
- TCP handshake between my system and a remote server on port 443.
- TLS ClientHello to a website (HTTPS connection).

## How the capture was done
1. Started Wireshark on Wi-Fi interface.
2. Browsed a few normal websites.
3. Ran `ping -n 4 8.8.8.8` in Command Prompt.
4. Stopped capture after about a minute.
5. Saved it as `capture.pcapng`.