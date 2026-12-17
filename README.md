<div align="center">

# Bowyn Rosch · `deathraymind`

**Linux systems & security engineer. My entire fleet (servers, VMs, desktop, laptop) is one NixOS flake.**

[![NixOS](https://img.shields.io/badge/NixOS-26.05-5277C3?style=flat-square&logo=nixos&logoColor=white)](https://nixos.org)
[![Homelab](https://img.shields.io/badge/homelab-4--node%20Incus%20cluster-2ea44f?style=flat-square&logo=linuxcontainers&logoColor=white)](#-erebos--the-homelab)
[![Security+](https://img.shields.io/badge/CompTIA-Security%2B-C8202F?style=flat-square)](#)
[![PenTest+](https://img.shields.io/badge/CompTIA-PenTest%2B-C8202F?style=flat-square)](#)
[![CySA+](https://img.shields.io/badge/CompTIA-CySA%2B-C8202F?style=flat-square)](#)
[![Email](https://img.shields.io/badge/email-deathraymind%40gmail.com-555?style=flat-square&logo=gmail&logoColor=white)](mailto:deathraymind@gmail.com)

</div>

```nix
{
  name      = "Bowyn Rosch";
  based     = "Okinawa, Japan";
  role      = [ "systems engineer" "red teamer" "hardware tinkerer" ];

  education = {
    bs = "Cybersecurity & Information Assurance (WGU)";
    ms = "Cybersecurity (WGU)";
  };

  certs = [
    "Security+" "Network+" "A+" "PenTest+" "CySA+"
    "Data+" "Project+" "ITIL Foundation"
  ];

  studying  = [ "CCNP" "offensive tooling" ];
  philosophy = "if it isn't declarative, it doesn't exist";
}
```

---

## 🏗️ erebos — the homelab

> 4 years of reproducible infrastructure, serving ~10 real users across Japan and Europe.

**erebos** is a single Nix flake monorepo that builds *every* machine I own, from rack servers to my daily-driver desktop. Change a line, `deploy-rs`, done. If a deploy breaks a host, it rolls back on its own.

```mermaid
flowchart LR
    subgraph flake["erebos flake · nixos-26.05"]
        desk["ErebOS desktop<br/>niri + noctalia + stylix"]
        lap["EliteBook laptop"]
        mods["shared modules<br/>sops-nix secrets"]
    end

    subgraph cluster["Incus cluster · ZFS"]
        n1["Dell T420"]
        n2["node2"]
        c1["Cisco UCS C220 M4"]
        c2["Cisco UCS C220 M4"]
    end

    flake -->|deploy-rs| cluster
    cluster --> svc["Nextcloud · Vaultwarden · Home Assistant<br/>Teleport · Grafana · Pelican game servers"]
    cluster -->|sanoid / syncoid| repl[("ZFS replication")]
    cluster -->|restic| r2[("Cloudflare R2 offsite")]
```

**Highlights**

- 🖥️ **Bare metal → declarative hypervisor.** Moved off Proxmox, wrote my own NixOS/QEMU hypervisor modules (live migration, evacuate-on-shutdown), then moved again to an **Incus cluster** once it grew past three nodes
- 💾 **Backups I've actually restored from.** ZFS `raidz2` + sanoid/syncoid replication between nodes, plus encrypted restic pushes to Cloudflare R2 offsite
- 🔐 **Secrets & access.** sops-nix + age everywhere, a self-hosted Teleport access plane, no root SSH
- 🌐 **Networking.** 10GbE node interconnect, CoreDNS serving `home.arpa`, OpenWrt, Aruba Instant APs, and a Cisco Catalyst 3850 stack set aside as a CCNP lab
- 📈 **Observability.** Grafana / InfluxDB / Telegraf with SNMPv3 polling, all provisioned as code
- 🧪 **Security lab.** SIEM/IDS experiments (Wazuh, Suricata) on isolated VMs

---

## 🔧 Hardware & IoT

I like owning the whole stack, from the PCB up to the dashboard.

| | Project | Stack |
|---|---|---|
| 🟩 | **Custom PCBs.** An ESP32 IR-blaster carrier board and a PCB business card | KiCad · PCBWay |
| ❄️ | **Smart AC remote.** Captured IR codes with a Flipper Zero and replayed them from my own board | ESP32-C6 · ESPHome · Home Assistant |
| 🌡️ | **Sensor cluster.** Barometer, temperature, gas and humidity on one node | ESP32-C3 · ESPHome |
| 🖨️ | **3D printing.** Neptune 4 running Klipper, wired into Home Assistant | Klipper · Moonraker · Fluidd |
| ⌨️ | **Corne split keyboard.** Writing my own config for a keyboard-driven desktop | QMK/ZMK · niri |
| 🏠 | **Home Assistant.** Kiosk panel, voice control, PC control, LCARS theme | HA · Docker on NixOS |

---

## 🧰 Toolbox

![NixOS](https://img.shields.io/badge/-NixOS-5277C3?style=flat-square&logo=nixos&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![ZFS](https://img.shields.io/badge/-ZFS-2A667F?style=flat-square&logo=openzfs&logoColor=white)
![Incus](https://img.shields.io/badge/-Incus-E95420?style=flat-square&logo=linuxcontainers&logoColor=white)
![QEMU](https://img.shields.io/badge/-QEMU%2FKVM-FF6600?style=flat-square&logo=qemu&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/-Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Grafana](https://img.shields.io/badge/-Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Cisco](https://img.shields.io/badge/-Cisco%20IOS--XE-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Home Assistant](https://img.shields.io/badge/-Home%20Assistant-41BDF5?style=flat-square&logo=homeassistant&logoColor=white)
![ESPHome](https://img.shields.io/badge/-ESPHome-000000?style=flat-square&logo=esphome&logoColor=white)
![KiCad](https://img.shields.io/badge/-KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

---

<div align="center">

**Open to cybersecurity, Linux infrastructure and red team roles.** Happy to talk NixOS anytime.

📫 [deathraymind@gmail.com](mailto:deathraymind@gmail.com)

</div>
