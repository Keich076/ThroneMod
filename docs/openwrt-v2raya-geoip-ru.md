# OpenWRT + v2RayA: GeoIP (Russia) setup guide

This repository itself does not store the GeoIP database files; it only references remotely hosted rule assets (for example, `.srs` rule downloads in config generation). For OpenWRT + v2RayA, the practical and stable approach is to use `geoip.dat` and route with `geoip:ru`.

## Exact download URLs for Russia-capable GeoIP databases

All URLs below provide a `geoip.dat` file that contains the `RU` country range used by `geoip:ru` rules in Xray/V2Ray:

1. `https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat`
2. `https://github.com/v2fly/geoip/releases/latest/download/geoip.dat`

Optional mirror (same format, useful when GitHub is slow):

3. `https://cdn.jsdelivr.net/gh/Loyalsoldier/v2ray-rules-dat@release/geoip.dat`

## Working OpenWRT solution (v2RayA + Xray)

### 1) Install and place `geoip.dat`

```sh
opkg update
opkg install curl ca-bundle coreutils-nohup
mkdir -p /usr/share/v2ray
curl -fL "https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat" -o /usr/share/v2ray/geoip.dat
chmod 0644 /usr/share/v2ray/geoip.dat
```

> v2RayA/Xray on OpenWRT typically resolves `geoip:xx` from `/usr/share/v2ray/geoip.dat`.

### 2) Add a route rule in v2RayA (direct RU)

In your routing JSON (or custom rule block), add `geoip:ru` to direct traffic:

```json
{
  "type": "field",
  "ip": [
    "geoip:private",
    "geoip:ru"
  ],
  "outboundTag": "direct"
}
```

And keep your default/final rule to proxy as needed.

### 3) Auto-update script (recommended)

Create `/usr/bin/update-geoip-dat.sh`:

```sh
#!/bin/sh
set -eu
URL="https://github.com/Loyalsoldier/v2ray-rules-dat/releases/latest/download/geoip.dat"
DST="/usr/share/v2ray/geoip.dat"
TMP="${DST}.tmp"

curl -fL "$URL" -o "$TMP"
[ -s "$TMP" ]
mv "$TMP" "$DST"
chmod 0644 "$DST"

# restart services so new DB is loaded
/etc/init.d/v2raya restart || true
/etc/init.d/xray restart || true
```

Then:

```sh
chmod +x /usr/bin/update-geoip-dat.sh
/usr/bin/update-geoip-dat.sh
```

### 4) Add cron update (weekly)

```sh
grep -q 'update-geoip-dat.sh' /etc/crontabs/root || echo '17 5 * * 1 /usr/bin/update-geoip-dat.sh' >> /etc/crontabs/root
/etc/init.d/cron restart
```

## Notes

- If you run out of storage on OpenWRT, keep only one `geoip.dat` and remove temporary files after update.
- If your v2RayA build stores data in a different path, keep a symlink to `/usr/share/v2ray/geoip.dat`.
- If GitHub access is restricted from your WAN, use the jsDelivr mirror URL above in the updater script.
