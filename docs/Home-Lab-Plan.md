# MGH Home Lab: private access plan

**Project 02 · Planning only**

## What I want to be able to do

From a trusted travel device, open the files I left at MGH. When I need more than files, open a separate low-latency view of the MGH workstation. The storage route should stay available when the workstation is off. “Any device” means an authorized device with a compatible VPN client, not any public browser.

## How the pieces fit

| Job | Path | What must be on at MGH |
| --- | --- | --- |
| Browse or copy NAS files | Travel device → private tunnel → Pi 4 → NAS | Router, Pi 4, NAS |
| Use the workstation desktop | Moonlight → private tunnel → Sunshine on workstation | Router, workstation and its capture session; Pi 4 only if routing to the workstation through it |
| Run a headless render and drop the output | Authorized workstation process → dedicated NAS share | Workstation and NAS; no desktop stream needed |

The Pi 4 is a gateway, not the machine drawing the desktop. Sunshine captures and encodes on the workstation; Moonlight decodes and sends input on the travel device. Installing the VPN client on both streaming endpoints lets their encrypted traffic go directly when possible. Keep the Pi route for the NAS, or use it for the workstation if there is a reason not to run the client on that machine. Prefer wired Ethernet at MGH. The Pi 5s are not dependencies.

## Connectivity decision

### Pilot: Tailscale

Install the client on the Pi 4 and a trusted travel device. Reserve the NAS address in the home router and advertise just that one host (an IPv4 /32), not the whole home subnet. Approve the route, replace the default broad policy with explicit access rules, and allow only the NAS service the travel device needs. Add the workstation separately for streaming. Don't turn on an exit node for this use: travel internet traffic should continue to go out locally. A direct path is preferable for video; a relay can preserve connectivity at a performance cost. Measure both before counting on the stream.

The core Tailscale client is open source (BSD-3-Clause), while its hosted coordination service is proprietary. A free Personal plan exists; check its current eligibility and limits if the lab later becomes a studio deployment. [Open source](https://tailscale.com/opensource) · [Plans](https://tailscale.com/docs/account/manage-plans/free-plans-discounts) · [Subnet routing](https://tailscale.com/docs/features/subnet-routers) · [Device visibility and policies](https://tailscale.com/docs/concepts/device-visibility) · [Direct and relayed paths](https://tailscale.com/docs/reference/device-connectivity)

### Alternative: self-hosted WireGuard

Run WireGuard on the Pi 4 and manage a separate key pair for each client. Scope the client routes and Pi firewall to the intended destination and service. A typical IPv4 home setup needs a public endpoint, a single forwarded UDP VPN port to the Pi, and dynamic DNS if the IP changes. Carrier-grade NAT can prevent this arrangement; verify reachability before choosing it. Do not forward the NAS, SMB, workstation remote desktop, or Sunshine ports publicly. WireGuard is free and open source; its Linux kernel code is GPLv2 and other components have their own licenses. [WireGuard](https://www.wireguard.com/) · [Quick Start](https://www.wireguard.com/quickstart/)

## Remote workstation: Sunshine and Moonlight

Moonlight is a free, open-source streaming client with an iPhone/iPad build. Sunshine is the freely available GPL-3.0 host. Turn on the **Desktop** entry on the workstation and pair Moonlight locally using the host’s PIN flow. Use the host’s private VPN name or address from outside MGH rather than relying on LAN discovery. Leave UPnP off and keep Sunshine’s administration local. Do not expose the web UI as part of making streaming work.

Test an active desktop first at a modest bitrate and 1080p. Then test the real states separately: Windows locked, display asleep, laptop lid closed under its normal power policy, and reboot before sign-in. Lock or sleep may change capture behavior; this plan does not promise that a locked desktop will stream or unlock, and it does not rely on automatic sign-in or disabling the lock. Use a file transfer for original-quality renders, not a recording of the desktop stream.

[Moonlight](https://moonlight-stream.org/) · [iPhone/iPad source](https://github.com/moonlight-stream/moonlight-ios) · [Moonlight setup](https://github.com/moonlight-stream/moonlight-docs/wiki/Setup-Guide) · [Sunshine](https://github.com/LizardByte/Sunshine)

## Access and recovery

- Use MFA for the VPN account, separate NAS credentials, and a limited share for everyday work. If automated render delivery is added, give it its own account limited to the **Renders** share.
- Confirm an unapproved device cannot reach the NAS and the ordinary travel account cannot reach the NAS admin interface or unrelated devices. Remove lost devices or revoke their keys promptly.
- Keep the Pi and NAS patched and supported; test service recovery after a planned reboot. Keep an independent copy of important files. Remote access is not a backup.
- Record model, software versions, and test results here. Keep real addresses, hostnames, keys, recovery codes, and PINs in private operational records outside Git.

## First acceptance run

1. While still at MGH, connect from cellular or a separate Wi-Fi network. Open a known file on the NAS with the Acer off, then copy a representative render and check its size or checksum.
2. Verify that a permitted device can reach only the intended service and an unapproved device is blocked. Confirm there are no public NAS or streaming port forwards.
3. With the workstation awake, pair and stream the desktop. Record latency, dropped frames, and whether the VPN was direct or relayed. Compare with a file transfer; MGH upload capacity limits both.
4. Test lock, display sleep, and a planned restart independently. Record what still works, what needs a person at MGH, and how to recover. Do not count an untested mode as supported.
5. Keep the one reliable workflow as the travel baseline. Defer remote wake, a wider home route, or self-hosted coordination until there's a concrete need.

## Tracking

Keep launch scope to three statuses: **To Do**, **In Progress**, **Done**. Use repository issues, not draft cards. Keep the board empty until the first implementation item is ready. Add a separate **Tested and Verified** stage only after we have repeatable checks worth tracking separately.

