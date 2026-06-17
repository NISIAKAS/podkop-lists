# Podkop Lists

Centralized domain and subnet lists for [Podkop](https://github.com/BlindMaster24/podkop-ng) on OpenWrt routers.

## Files

- `domains.txt` — domain suffixes for selective VPN routing
- `subnets.txt` — IPv4 addresses and CIDR ranges for selective VPN routing

## Usage with Podkop

Add these URLs to your router's Podkop configuration:

```
uci add_list podkop.main.remote_domain_lists='https://raw.githubusercontent.com/<username>/podkop-lists/main/domains.txt'
uci add_list podkop.main.remote_subnet_lists='https://raw.githubusercontent.com/<username>/podkop-lists/main/subnets.txt'
uci set podkop.settings.update_interval='1d'
uci commit podkop
/etc/init.d/podkop restart
```

Manual update:

```
/usr/bin/podkop list_update
```

## Format

Plain text, one entry per line. No comments in the list files.

### domains.txt

```
youtube.com
instagram.com
discord.com
```

### subnets.txt

```
8.8.8.8
66.33.60.0/24
76.76.21.0/24
```
