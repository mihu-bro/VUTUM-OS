<div align="center">

# 🌌 V U T U M — O S

### *Fast by default. Minimal by design. Built for pure `x86_64` performance.*

<br />

<p>
  <img src="https://shields.io" alt="Arch Linux Base" />
  <img src="https://shields.io" alt="linux-cachyos Kernel" />
  <img src="https://shields.io" alt="Hyprland" />
  <img src="https://shields.io" alt="end-4 Dots" />
</p>

<p>
  <img src="https://shields.io" alt="zram-generator" />
  <img src="https://shields.io" alt="x86_64" />
  <img src="https://shields.io" alt="Rolling Release" />
  <img src="https://shields.io" alt="License" />
</p>

<br />

**[✨ Overview](#-overview)** • **[🧩 System Stack](#-system-stack)** • **[🚀 Highlights](#-key-highlights)** • **[🛠️ Get Started](#️-getting-started)** • **[🤝 Credits](#-credits--upstream-projects)**

</div>

---

## ✨ Overview

**VUTUM-OS** is a custom **`x86_64`** Linux distribution built on **Arch Linux**, engineered for raw responsiveness and effortless Wayland aesthetics. By combining the performance-tuned **`linux-cachyos`** kernel with **Hyprland** and **`end-4` dotfiles**, it delivers a fluid, modern desktop right out of the box—backed by **`zram-generator`** for ultra-fast compressed RAM management.

> [!TIP]
> **Built for Speed & Style:** No bloated desktop environments, no hours of manual ricing—just boot into a tuned CachyOS-kernel Arch system with a polished Hyprland workflow.

---

## 🧩 System Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| 🏛️ **Base** | `Arch Linux` | Pure rolling-release foundation with `pacman` & AUR |
| ⚡ **Kernel** | `linux-cachyos` | Low-latency scheduler & high-throughput optimizations |
| 🪟 **Compositor** | `Hyprland` | Dynamic tiling Wayland compositor with smooth animations |
| 🎨 **Desktop UI** | `end-4 dots` | Cohesive shell, widgets, bar, and modern keybindings |
| 🧠 **Memory** | `zram-generator` | Compressed in-RAM swap for snappy multitasking |
| 🖥️ **Architecture** | `x86_64` | Optimized for modern 64-bit desktops & laptops |

---

## 🚀 Key Highlights

- ⚡ **CachyOS-Powered Kernel** — Ships with `linux-cachyos` for lower latency, snappier UI responsiveness, and stronger multi-core scheduling under heavy loads.
- 🎨 **Aesthetic Wayland GUI** — Pre-configured **Hyprland** + **`end-4` dots** give you glassmorphic panels, smooth transitions, and a clean workflow from first boot.
- 🧠 **Zero-Friction Memory (`zram`)** — **`zram-generator`** compresses swap directly in RAM, reducing disk I/O and keeping heavy multitasking smooth.
- 📦 **Pure Arch Freedom** — Full access to the official Arch repositories and the AUR, keeping your system minimal, transparent, and always up to date.

---

## 📸 Preview

<div align="center">

> *Upload a screenshot to `assets/desktop.png` in your repo and replace the placeholder below:*

```text
[ 🌌 VUTUM-OS — Hyprland + end-4 Desktop Preview ]
```

</div>

---

## 🛠️ Getting Started

1. **Download the ISO**
   Grab the latest `VUTUM-OS` `x86_64` image from the [Releases](https://github.com) page.

2. **Flash to a USB Drive**
   ```bash
   sudo dd bs=4M if=vutum-os-x86_64.iso of=/dev/sdX status=progress oflag=sync
   ```
   > [!NOTE]
   > Replace `/dev/sdX` with your actual USB drive path (check with `lsblk`).

3. **Boot & Install**
   Boot from the USB drive in **UEFI** mode and follow the setup steps.

4. **Clone the Repository**
   ```bash
   git clone https://github.com
   cd VUTUM-OS
   ```

---

## 🤝 Credits & Upstream Projects

VUTUM-OS is made possible by these awesome open-source projects:

- **[Arch Linux](https://archlinux.org/)** — Rolling-release base distribution
- **[CachyOS](https://cachyos.org/)** — `linux-cachyos` performance kernel
- **[Hyprland](https://hyprland.org/)** — Dynamic tiling Wayland compositor
- **[end-4 / dots-hyprland](https://github.com/end-4/dots-hyprland)** — Desktop shell & dotfiles
- **[systemd / zram-generator](https://github.com/systemd/zram-generator)** — Compressed RAM swap generator

---

<div align="center">

<sub>Crafted with ❤️ for the Linux community • <strong>VUTUM-OS</strong></sub>

</div>
