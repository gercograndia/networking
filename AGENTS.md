# Networking

The networking consists of:
- An [opnsense](https://docs.opnsense.org) router;
- A set of [Ubiquiti Unifi](https://help.ui.com/hc/en-us/) access points;
- A [unifi self hosted controller](https://help.ui.com/hc/en-us/articles/360012282453-Self-Hosting-a-UniFi-Network-Server) running on a proxmox virtual machine.
- A set of Netgear GS108Ev3 8-Port Gigabit Ethernet Smart Managed Plus Switches

Addresses:
- OpnSense: 192.168.1.1 (or https://router.grandia.me)
- Unifi controller: 192.168.1.230:11443 (or https://unifi.grandia.me:11443). Note this is a self-signed certificate!
- Netgear switches: 192.168.1.2 and 192.168.1.3

## Critical rules:
- AI can READ OpnSense config but never write!
- If we make a plan, always assume there is a human that does the changes. AI will do the verification and guide and recommend.
