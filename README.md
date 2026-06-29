# config-sanitizer

A tiny Python script that scrubs a network config **before** you paste it into ChatGPT, Claude, or any other AI tool — so you don't leak real IPs, secrets, or keys into someone else's system.

I use AI a lot for config reviews and troubleshooting. The part that always made me nervous was pasting a real config in: production IPs, SNMP strings, passwords, sometimes a whole `-----BEGIN RSA PRIVATE KEY-----` block. This handles that.

No dependencies — just Python 3 (stdlib only).

## Usage

```bash
python3 sanitize_config.py router.cfg               # prints the sanitized config
python3 sanitize_config.py router.cfg -o clean.cfg --report
cat router.cfg | python3 sanitize_config.py         # or from stdin
```

## What it scrubs

- IPv4 / IPv6 addresses → RFC-5737 documentation ranges, kept consistent so the config still makes sense
- MAC addresses, email addresses
- hostnames and domain names
- passwords, enable/user secrets, `key-string`s
- SNMP communities (including on `snmp-server host` lines)
- RADIUS / TACACS / IPsec PSK / Wi-Fi PSK keys
- OSPF / BGP / NTP md5 digests, unix `$1$`/`$6$` hashes
- PEM / private-key / certificate blocks
- multi-vendor: Cisco, Juniper (`encrypted-password`), Palo Alto (`phash`), Fortinet (`passwd ENC`)

Subnet and wildcard masks are left alone, so the routing/ACL logic still reads correctly.

## Heads up

It's a fast heuristic, not a guarantee. **Always eyeball the output before you paste it anywhere**, and don't run it on the only copy of a secret. If you find a pattern it misses, open an issue or a PR — that's how it gets better.

## License

MIT. Do whatever you want with it.

---

I built this as part of a prompt pack I put together for network/security/automation engineers. The tool is free and always will be — if the prompts are useful too, they're at [labaccessnow.com](https://labaccessnow.com).
