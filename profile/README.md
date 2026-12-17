<div align="center">

<img src="assets/header.svg" width="100%" alt="Terminal typing out: Bowyn Rosch, linux systems & security, deploying the erebos NixOS flake"/>

[![NixOS](https://img.shields.io/badge/NixOS-26.05-83a598?style=for-the-badge&logo=nixos&logoColor=ebdbb2&labelColor=282828)](https://nixos.org)
[![Homelab](https://img.shields.io/badge/homelab-4%20node%20incus-b8bb26?style=for-the-badge&logo=linuxcontainers&logoColor=ebdbb2&labelColor=282828)](#)
[![Red Team](https://img.shields.io/badge/red%20team-learning%20offense-fb4934?style=for-the-badge&logo=hackthebox&logoColor=ebdbb2&labelColor=282828)](#)
[![Email](https://img.shields.io/badge/say%20hi-email-fabd2f?style=for-the-badge&logo=gmail&logoColor=ebdbb2&labelColor=282828)](mailto:deathraymind@gmail.com)

</div>

<img src="assets/divider.svg" width="100%"/>

<img src="assets/title-about.svg" width="100%" alt="about me"/>

```nix
{
  name       = "Bowyn Rosch";
  based      = "Okinawa, Japan";
  role       = [ "systems engineer" "red teamer" "hardware tinkerer" ];

  education  = {
    bs = "Cybersecurity & Information Assurance (WGU)";
    ms = "Cybersecurity (WGU)";
  };

  certs      = [ "Security+" "Network+" "A+" "PenTest+" "CySA+"
                 "Data+" "Project+" "ITIL Foundation" ];

  studying   = [ "CCNP" "offensive tooling" ];
  philosophy = "if it isn't declarative, it doesn't exist";
}
```

<img src="assets/title-homelab.svg" width="100%" alt="erebos, the homelab"/>

> 4 years of reproducible infrastructure, serving ~10 real users across Japan and Europe.

**erebos** is one Nix flake monorepo that builds *every* machine I own, from rack servers to my daily-driver desktop. Change a line, `deploy`, done. If a deploy breaks a host, it rolls back on its own.

<div align="center">
<img src="assets/erebos.svg" width="100%" alt="Animated topology: the erebos flake deploys via deploy-rs to a four-node Incus cluster, which serves Nextcloud, Vaultwarden, Home Assistant, Teleport, Grafana and Pelican, with ZFS replication and restic backups to Cloudflare R2"/>
</div>

- 🖥️ **Bare metal → declarative hypervisor.** Moved off Proxmox, wrote my own NixOS/QEMU hypervisor modules (live migration, evacuate-on-shutdown), then moved again to an **Incus cluster** once it grew past three nodes
- 💾 **Backups I've actually restored from.** ZFS `raidz2` + sanoid/syncoid replication between nodes, plus encrypted restic pushes to Cloudflare R2 offsite
- 🔐 **Secrets & access.** sops-nix + age everywhere, a self-hosted Teleport access plane, no root SSH
- 🌐 **Networking.** 10GbE node interconnect, CoreDNS serving `home.arpa`, OpenWrt, Aruba Instant APs, and a Cisco Catalyst 3850 stack set aside as a CCNP lab
- 📈 **Observability.** Grafana / InfluxDB / Telegraf with SNMPv3 polling, all provisioned as code
- 🧪 **Security lab.** SIEM/IDS experiments (Wazuh, Suricata) on isolated VMs

<details>
<summary><b>🔍 Full flake breakdown (click to expand)</b></summary>
<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{ 'background':'#282828','primaryColor':'#3c3836','primaryTextColor':'#ebdbb2', 'primaryBorderColor':'#83a598','lineColor':'#fe8019','secondaryColor':'#32302f', 'tertiaryColor':'#282828','clusterBkg':'#32302f','clusterBorder':'#665c54', 'fontFamily':'monospace'}}}%%
flowchart TB
    flake{{"❄ flake.nix<br/>nixpkgs 26.05 · home-manager"}}:::nix

    subgraph ws["🖥 workstations"]
        desk["ErebOS<br/>niri · noctalia v5 · stylix"]
        lap["EliteBook<br/>TLP power tuning"]
    end

    subgraph mods["📦 modules/"]
        qn["qemu-node.nix"]
        lm["qemu-live-migrate"]
        ev["qemu-evacuate-on-shutdown"]
        bk["vm-restic-backup"]
        sec["sops-nix · age"]
    end

    subgraph cl["🟩 incus cluster"]
        n1["DellT420"]
        n2["node2"]
        c1["cm220-1"]
        c2["cm220-2"]
    end

    subgraph net["🌐 network"]
        dns["CoreDNS · home.arpa"]
        wrt["OpenWrt"]
        ap["Aruba Instant ×3"]
        cat["Catalyst 3850 stack<br/>CCNP lab bench"]:::lab
    end

    subgraph obs["📈 observability"]
        tg["Telegraf · SNMPv3"] --> ix["InfluxDB 2"] --> gf["Grafana"]
    end

    flake --> ws & mods
    mods -->|deploy-rs · magic rollback| cl
    n1 <-.->|sanoid / syncoid| n2
    c1 <-.-> c2
    cl -->|restic| r2[("☁ Cloudflare R2")]:::off
    ap -.->|SNMP| tg
    cl -.-> tg
    wrt --> dns

    classDef nix fill:#83a598,stroke:#ebdbb2,color:#282828,font-weight:bold
    classDef lab fill:#3c3836,stroke:#fb4934,stroke-dasharray:5 4
    classDef off fill:#3c3836,stroke:#fabd2f,color:#fabd2f
```

</details>

<img src="assets/title-hardware.svg" width="100%" alt="hardware and iot"/>

I like owning the whole stack, from the PCB up to the dashboard.

| | Project | Stack |
|---|---|---|
| 🟩 | **Custom PCBs.** An ESP32 IR-blaster carrier board and a PCB business card | KiCad · PCBWay |
| ❄️ | **Smart AC remote.** Captured IR codes with a Flipper Zero and replayed them from my own board | ESP32-C6 · ESPHome · Home Assistant |
| 🌡️ | **Sensor cluster.** Barometer, temperature, gas and humidity on one node | ESP32-C3 · ESPHome |
| 🖨️ | **3D printing.** Neptune 4 running Klipper, wired into Home Assistant | Klipper · Moonraker · Fluidd |
| ⌨️ | **Corne split keyboard.** Writing my own config for a keyboard-driven desktop | QMK/ZMK · niri |
| 🏠 | **Home Assistant.** Kiosk panel, voice control, PC control, LCARS theme | HA · Docker on NixOS |

<img src="assets/title-toolbox.svg" width="100%" alt="toolbox"/>

<div align="center">

![NixOS](https://img.shields.io/badge/-NixOS-282828?style=for-the-badge&logo=nixos&logoColor=83a598)
![Linux](https://img.shields.io/badge/-Linux-282828?style=for-the-badge&logo=linux&logoColor=fabd2f)
![Bash](https://img.shields.io/badge/-Bash-282828?style=for-the-badge&logo=gnubash&logoColor=b8bb26)
![Python](https://img.shields.io/badge/-Python-282828?style=for-the-badge&logo=python&logoColor=83a598)
![C](https://img.shields.io/badge/-C-282828?style=for-the-badge&logo=c&logoColor=ebdbb2)
![Java](https://img.shields.io/badge/-Java-282828?style=for-the-badge&logo=openjdk&logoColor=fe8019)
![ZFS](https://img.shields.io/badge/-ZFS-282828?style=for-the-badge&logo=openzfs&logoColor=8ec07c)
![Incus](https://img.shields.io/badge/-Incus-282828?style=for-the-badge&logo=linuxcontainers&logoColor=fe8019)
![QEMU](https://img.shields.io/badge/-QEMU%2FKVM-282828?style=for-the-badge&logo=qemu&logoColor=fe8019)
![Docker](https://img.shields.io/badge/-Docker-282828?style=for-the-badge&logo=docker&logoColor=83a598)
![Ansible](https://img.shields.io/badge/-Ansible-282828?style=for-the-badge&logo=ansible&logoColor=fb4934)
![Grafana](https://img.shields.io/badge/-Grafana-282828?style=for-the-badge&logo=grafana&logoColor=fe8019)
![Cisco](https://img.shields.io/badge/-Cisco-282828?style=for-the-badge&logo=cisco&logoColor=83a598)
![Home Assistant](https://img.shields.io/badge/-Home%20Assistant-282828?style=for-the-badge&logo=homeassistant&logoColor=83a598)
![ESPHome](https://img.shields.io/badge/-ESPHome-282828?style=for-the-badge&logo=esphome&logoColor=ebdbb2)
![KiCad](https://img.shields.io/badge/-KiCad-282828?style=for-the-badge&logo=kicad&logoColor=d3869b)

</div>

<img src="assets/divider.svg" width="100%"/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Deathraymind/Deathraymind/output/snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/Deathraymind/Deathraymind/output/snake.svg" alt="snake eating my contribution graph"/>
</picture>

**Open to cybersecurity, Linux infrastructure and red team roles.** Happy to talk NixOS anytime.

📫 [deathraymind@gmail.com](mailto:deathraymind@gmail.com)

</div>
