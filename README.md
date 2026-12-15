# GL.iNet Slate 7 Pro (GL-BE10000): Remote Tailscale Exit Node + Dynamic Multi-VPN + AdGuard Home (Behind WISP / Double NAT)

A complete guide to securely accessing your home LAN from anywhere in the world **and** routing remote internet traffic (IPv4 + IPv6) through your GL.iNet router's **dynamic VPN Dashboard policies** and **local AdGuard Home**—all on a single router running in **WISP mode** (no port forwarding, no touching the upstream router).

> **Tested on:** GL.iNet Slate 7 Pro (`GL-BE10000`), Firmware **`v4.8.8`** (OpenWrt `iptables` / `fw3`).
>
> **Note for Firmware `v4.11+`:** Newer firmware adds a native UI toggle for Tailscale Exit Node (making Step 2 unnecessary), and future builds migrating from `iptables` (`fw3`) to `nftables` (`fw4`) will require translating Step 6 to `nft` syntax.

---

## Architecture Overview

```text
Remote Device (4G/5G or Public Wi-Fi)
       │
       ▼  Encrypted Tailscale WireGuard Tunnel (Direct P2P / DERP Relay)
GL.iNet Slate 7 Pro (tailscale0)
       ├──► Home LAN Devices (192.168.8.x)
       ├──► DNS (port 53) ──► dns_dispatcher ──► AdGuard Home (DoH) ──► Active VPN Tunnel
       └──► Internet (IPv4 & IPv6) ──► GL.iNet ROUTE_POLICY ──► Active VPN Tunnel(s) (wgclient+ / ovpnclient+)
```

**What this setup achieves:**
- Works behind **WISP mode**, **double NAT**, and **ISP CGNAT** with zero port forwarding.
- Automatically follows **any VPN server, country, protocol (WireGuard or OpenVPN), or multi-tunnel policy** configured in GL.iNet's VPN Dashboard—no hardcoded table numbers or ports.
- Routes both **IPv4 and IPv6** through your VPN tunnels with **zero ISP leaks**.
- Uses your router's **AdGuard Home** with encrypted **DNS-over-HTTPS (DoH)**.
- Survives **router reboots**, **firewall reloads**, and **VPN server switches** automatically.

---

## Step 1: Configure Tailscale on the Router (GL.iNet Web UI)

1. Open the GL.iNet Admin Panel (`http://192.168.8.1`) → **Applications → Tailscale**.
2. Enable **Tailscale** and bind/sign into your Tailscale account.
3. Turn **Allow Remote Access LAN** **ON** *(grants access to all devices on `192.168.8.0/24`)*.
4. **Allow Remote Access WAN:**
   - **Recommended: OFF** — Keeps the upstream WISP router's network completely isolated and prevents traffic from falling back to your home ISP if you manually disable all VPN tunnels.
   - **Optional: ON** — Enable only if you also want remote access to direct IP addresses on the upstream router's subnet. *(Active VPN tunnels will still route all internet traffic through your VPNs via `ROUTE_POLICY`, and active tunnels with `blackhole` routes still block leaks if a server drops—however, manually disabling all VPNs will fall back to your home ISP if WAN forwarding is open.)*

---

## Step 2: Enable Tailscale Exit Node Mode (SSH)

*(Skip this step on firmware `v4.11+` and use the native Exit Node toggle in the GL.iNet UI instead.)*

1. SSH into the router from a device on its LAN:
   ```sh
   ssh root@192.168.8.1
   ```
2. Back up the Tailscale startup script and add `--advertise-exit-node`:
   ```sh
   cp /usr/bin/gl_tailscale /usr/bin/gl_tailscale.bak
   sed -i 's/tailscale up/tailscale up --advertise-exit-node/' /usr/bin/gl_tailscale
   grep "tailscale up" /usr/bin/gl_tailscale
   ```
3. Restart Tailscale:
   ```sh
   /etc/init.d/tailscale restart
   ```

---

## Step 3: Approve Routes & Configure DNS in the Tailscale Admin Console

### 3A. Machines Tab (`https://login.tailscale.com/admin/machines`)
1. Locate your router (`gl-be10000`) → click **`...`** → **Edit route settings**.
2. Approve:
   - Your router's LAN subnet (default `192.168.8.0/24`)
   - **Use as exit node**
   - *(Leave any Guest Wi-Fi or upstream WAN subnet unchecked unless you specifically want remote access to it.)*
3. Click **`...`** again → **Disable key expiry** *(prevents the router from signing out automatically after 180 days)*.
4. Note your router's **Tailscale IPv4 address** (e.g., `100.x.y.z`).

### 3B. DNS Tab (`https://login.tailscale.com/admin/dns`)
1. Under **Nameservers**, click **Add nameserver → Custom**.
2. Enter your router's **Tailscale IPv4 address** (`100.x.y.z`) and click **Save**.
3. Click **`...`** next to that nameserver → **Edit** → enable **`Use with exit node`** → **Save**.
4. Toggle **`Override DNS servers`** **ON**.
   *(The GL.iNet router itself ignores Tailscale global DNS overrides, so this only applies to your remote devices while Tailscale is connected and will not break router VPN policies.)*

---

## Step 4: Configure AdGuard Home & Router DNS

1. **GL.iNet Web UI (`http://192.168.8.1`):**
   - **Applications → AdGuard Home:** Ensure **AdGuard Home Handle Client Requests** is **ON**.
   - **Network → DNS:** Keep **Override DNS Settings of All Clients** **OFF** *(so multi-tunnel VPN policies continue working properly)*.
2. **AdGuard Home UI (`http://192.168.8.1:3000` → Settings → DNS settings):**
   - Set **Upstream DNS servers** to encrypted **DNS-over-HTTPS (DoH)** resolvers (global anycast resolvers automatically exit from whichever VPN country is active):
     ```text
     https://dns.quad9.net/dns-query
     https://security.cloudflare-dns.com/dns-query
     ```
     *(Using both ensures resilience if you connect to a VPN country where one provider is unavailable, e.g., Quad9 in France or Cloudflare in Belgium.)*
   - Under **Bootstrap DNS servers**, keep Quad9's bootstrap IPs and add Cloudflare's (`1.1.1.1` and `2606:4700:4700::1111`) so both DoH hostnames can always bootstrap.
   - Click **Test upstreams** → **Apply**.
3. **LuCI (`System → Advanced Settings` → `Network → DHCP and DNS` → `Filter` tab):**
   - **Uncheck `Local service only`** → click **Save & Apply**.
   - *(Required so the router accepts DNS queries arriving from Tailscale's `100.64.0.0/10` range.)*

---

## Step 5: Verify the `tailscale0` Firewall Zone in LuCI

Open **LuCI → Network → Firewall → Zones** and confirm the **`tailscale0`** row matches:
- **Input:** `accept` *(allows remote access to router admin UI & DNS)*
- **Output:** `accept`
- **Forward:** `reject` *(default-deny safety net for unlisted zones; explicit destinations on the left override it)*
- **Masquerading:** unchecked
- **Allow forward to destination zones:** `lan` *(plus `wan` only if you intentionally enabled `Allow Remote Access WAN` in Step 1)*

*(You do **not** need to list `wgclient1`/`wgclient2` here—Step 6 handles all WireGuard and OpenVPN tunnels dynamically via wildcards.)*

---

## Step 6: Hook `tailscale0` Into GL.iNet's Dynamic VPN Engine (Survives Reboots & Server Switches)

Because LuCI's Custom Rules (`/etc/firewall.user`) execute early at boot—before WISP and VPN tunnels create `ROUTE_POLICY` and `dns_dispatcher`—we use a small helper script + hotplug hook so the rules automatically apply after **every boot**, **firewall reload**, and **VPN server switch**.

### 6A. Create the Helper Script (SSH)
```sh
cat << 'EOF' > /usr/bin/tailscale-vpn-rules.sh
#!/bin/sh
# Wait up to 60s for GL.iNet's dynamic VPN and DNS chains to initialize
i=0
while [ $i -lt 30 ]; do
    iptables -t mangle -L ROUTE_POLICY >/dev/null 2>&1 && \
    ip6tables -t mangle -L ROUTE_POLICY >/dev/null 2>&1 && \
    iptables -t nat -L dns_dispatcher >/dev/null 2>&1 && break
    i=$((i + 1))
    sleep 2
done

# 1. Send Tailscale IPv4 & IPv6 traffic through GL.iNet's dynamic ROUTE_POLICY
iptables -t mangle -C PREROUTING -i tailscale0 -j ROUTE_POLICY 2>/dev/null || iptables -t mangle -A PREROUTING -i tailscale0 -j ROUTE_POLICY
ip6tables -t mangle -C PREROUTING -i tailscale0 -j ROUTE_POLICY 2>/dev/null || ip6tables -t mangle -A PREROUTING -i tailscale0 -j ROUTE_POLICY

# 2. Send Tailscale DNS through GL.iNet's dynamic dns_dispatcher (AdGuard Home + active VPN DNS)
iptables -t nat -C prerouting_tailscale0_rule -p udp --dport 53 -j dns_dispatcher 2>/dev/null || iptables -t nat -A prerouting_tailscale0_rule -p udp --dport 53 -j dns_dispatcher
iptables -t nat -C prerouting_tailscale0_rule -p tcp --dport 53 -j dns_dispatcher 2>/dev/null || iptables -t nat -A prerouting_tailscale0_rule -p tcp --dport 53 -j dns_dispatcher

# 3. Allow Tailscale forwarding out ANY WireGuard or OpenVPN client tunnel (wildcard)
iptables -C forwarding_tailscale0_rule -o wgclient+ -j ACCEPT 2>/dev/null || iptables -A forwarding_tailscale0_rule -o wgclient+ -j ACCEPT
iptables -C forwarding_tailscale0_rule -o ovpnclient+ -j ACCEPT 2>/dev/null || iptables -A forwarding_tailscale0_rule -o ovpnclient+ -j ACCEPT
ip6tables -C forwarding_tailscale0_rule -o wgclient+ -j ACCEPT 2>/dev/null || ip6tables -A forwarding_tailscale0_rule -o wgclient+ -j ACCEPT
ip6tables -C forwarding_tailscale0_rule -o ovpnclient+ -j ACCEPT 2>/dev/null || ip6tables -A forwarding_tailscale0_rule -o ovpnclient+ -j ACCEPT
EOF
chmod +x /usr/bin/tailscale-vpn-rules.sh
```

### 6B. Add the Interface Hotplug Hook (SSH)
Re-applies rules automatically 5 seconds after any VPN, WISP, or Tailscale interface comes up:
```sh
cat << 'EOF' > /etc/hotplug.d/iface/99-tailscale-vpn
#!/bin/sh
[ "$ACTION" = "ifup" ] || exit 0
case "$INTERFACE" in
    wgclient*|ovpnclient*|tailscale*|wan*|wwan*)
        (sleep 5; /usr/bin/tailscale-vpn-rules.sh) >/dev/null 2>&1 </dev/null &
        ;;
esac
EOF
chmod +x /etc/hotplug.d/iface/99-tailscale-vpn
```

### 6C. Trigger From LuCI Custom Rules
1. Open **LuCI → Network → Firewall → Custom Rules**.
2. Add this single line (runs in the background so it never delays firewall startup):
   ```sh
   /usr/bin/tailscale-vpn-rules.sh >/dev/null 2>&1 </dev/null &
   ```
3. Click **Restart Firewall** / **Save**.

### 6D. *(Optional)* Preserve Scripts Across Minor Firmware Updates
To keep your custom scripts during minor `4.8.x` upgrades with "Keep Settings":
```sh
grep -q "/usr/bin/tailscale-vpn-rules.sh" /etc/sysupgrade.conf || echo "/usr/bin/tailscale-vpn-rules.sh" >> /etc/sysupgrade.conf
grep -q "/etc/hotplug.d/iface/99-tailscale-vpn" /etc/sysupgrade.conf || echo "/etc/hotplug.d/iface/99-tailscale-vpn" >> /etc/sysupgrade.conf
```
*(Do **not** add `/usr/bin/gl_tailscale` to `sysupgrade.conf` so major upgrades like `v4.11` aren't overwritten with an old script.)*

---

## Step 7: Client Setup & Auto-Switch on Home Wi-Fi

On your phone/laptop in the **Tailscale** app:
1. Ensure **Use Tailscale DNS** is **ON**.
2. Select your router (`gl-be10000`) as your **Exit Node** once (Tailscale remembers this choice on future reconnects).

### iOS / iPadOS / macOS (Built-In)
1. Tailscale app → **Settings → VPN On Demand** → toggle **ON**.
2. **Cellular:** `Always connect`.
3. **Wi-Fi:** `Connect except on...` → add `<HOME_WIFI_SSID>`.

### Android (Using MacroDroid)
1. **Required Android permissions:**
   - Set **Battery usage = Unrestricted** for both **Tailscale** and **MacroDroid**.
   - Set **MacroDroid Location permission = Allow all the time** + **Use precise location = ON**, and keep the system **Location (GPS) toggle ON** *(required by Android to read Wi-Fi SSIDs)*.
   - In **Android Settings → Network & internet → VPN → Tailscale**, keep **Always-on VPN = OFF** *(otherwise Android blocks MacroDroid from disconnecting it)*.
2. **Macro 1 — Disconnect at Home:**
   - **Trigger:** *Connectivity → Wi-Fi State Change → Connected to network* → `<HOME_WIFI_SSID>`
   - **Action:** *Send Intent*:
     - **Target:** `Broadcast`
     - **Action:** `com.tailscale.ipn.DISCONNECT_VPN`
     - **Package:** `com.tailscale.ipn`
     - **Class:** `com.tailscale.ipn.IPNReceiver`
3. **Macro 2 — Connect Away From Home:**
   - **Triggers (add both):**
     1. *Connectivity → Wi-Fi State Change → Disconnected from network* → `<HOME_WIFI_SSID>`
     2. *Connectivity → Wi-Fi State Change → Wi-Fi Disabled*
   - **Action:** *Send Intent* (same as above, with **Action:** `com.tailscale.ipn.CONNECT_VPN`).

*(Android 15/16 tip: If `Broadcast` + `IPNReceiver` doesn't fire while the screen is locked, change **Target** to `Activity` and **Class** to `com.tailscale.ipn.AutomationActivity`.)*

---

## Verification Checklist

1. **Reboot the Slate 7 Pro** and wait ~60 seconds for WISP + VPN + Tailscale to reconnect.
2. On your phone, turn **Wi-Fi OFF** (mobile 4G/5G) and confirm Tailscale connects to the Exit Node.
3. Verify **Home LAN access:** Open `http://192.168.8.1` (and another local device IP).
4. Verify **IPv4, IPv6 & DNS:** Open `https://ipleak.net` — IPv4, IPv6, and DNS should all match your active VPN server (zero ISP leak).
5. Verify **AdGuard Home:** Open `http://192.168.8.1:3000` → **Query Log** and confirm remote queries are appearing and filtering ads.
6. Verify **Server Switching:** Switch VPN servers/countries in the GL.iNet VPN Dashboard and refresh `ipleak.net` — Tailscale should follow automatically.
7. Verify **P2P Direct vs. Relay & Active Rules (SSH):**
   ```sh
   tailscale status
   iptables -t mangle -S PREROUTING | grep tailscale0
   ip6tables -t mangle -S PREROUTING | grep tailscale0
   iptables -t nat -S prerouting_tailscale0_rule
   iptables -S forwarding_tailscale0_rule
   ```

---

## Troubleshooting & Notes

- **`# Health check: Tailscale can't reach the configured DNS servers` in `tailscale status`:** Harmless cosmetic bug in Tailscale `< v1.96.2` when `--accept-dns=false` is used on routers—ignore as long as browsing and `ipleak.net` work cleanly.
- **DNS shows the wrong VPN tunnel country (Multi-Tunnel):** Check **GL.iNet VPN Dashboard** to see if a secondary tunnel has a **Router / Process policy** (`TUNNEL*_LOCAL_POLICY`) assigned to it.
- **`ipleak.net` shows `0 DNS servers` while normal sites load:** AdGuard Home's default DNS rate limit (`20/sec`) can throttle `ipleak.net`'s burst test—verify with `https://dnsleaktest.com` or raise the rate limit in AdGuard Home DNS settings.

---

## Quick Reset / Uninstall

```sh
cp -p /rom/usr/bin/gl_tailscale /usr/bin/gl_tailscale
rm -f /usr/bin/tailscale-vpn-rules.sh /etc/hotplug.d/iface/99-tailscale-vpn
```
Then clear the single line from **LuCI → Network → Firewall → Custom Rules** and reboot the router.
