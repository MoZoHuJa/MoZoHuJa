<p align="center">
  <img src="https://raw.githubusercontent.com/MoZoHuJa/MoZoHuJa/main/assets/scargen-cult-github-banner.svg" alt="ScaRgeN CuLT — Adaptive Intelligence Fabric · Obsidian Lattice" width="100%" />
</p>

<h1 align="center">ScaRgeN CuLT</h1>
<p align="center">
  <strong>Adaptive Intelligence Fabric · Obsidian Lattice</strong><br/>
  Budujem ekosystém lokálnej, suverénnej inteligencie: <strong>ScarLiXoS</strong> ako systémový základ,
  <strong>ScarliHQ</strong> ako riadiacu vrstvu a <strong>ScarliNote</strong> ako osobnú pamäť.<br/>
  <sub>Building a local-first, sovereign intelligence stack — my own hardware, my own models, my own memory.</sub>
</p>

<p align="center">
  <a href="https://github.com/MoZoHuJa/OS"><img alt="ScarLiXoS" src="https://img.shields.io/badge/ScarLiXoS-self--hosted_AI_home_cloud-B87333?style=flat-square" /></a>
  <a href="https://github.com/MoZoHuJa/OS/releases/tag/v21.5-alpha"><img alt="Latest release" src="https://img.shields.io/badge/release-v21.5--alpha-D4A574?style=flat-square" /></a>
  <img alt="Development" src="https://img.shields.io/badge/development-v21_in_progress-A8C5D4?style=flat-square" />
  <a href="https://github.com/MoZoHuJa/OS/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/MoZoHuJa/OS/actions/workflows/ci.yml/badge.svg" /></a>
  <a href="https://github.com/MoZoHuJa/OS/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-E8E4DF?style=flat-square" /></a>
</p>

<p align="center">
  <sub>SCARGEN CULT · SCARLIXOS · SCARLIHQ · SCARLINOTE · COMPUTE / AGENT / MEMORY FABRIC</sub>
</p>

---

## 👋 Who I am

I'm **Scarlix** — I build **ScarLiXoS**, a self-hosted AI home cloud: a Linux-based system
where inference, agents and memory run on hardware I control, behind explicit approval gates
instead of silent automation.

## 🧠 ScarLiXoS

**[MoZoHuJa/OS](https://github.com/MoZoHuJa/OS)** — the main project. Today it is an
installation overlay/bootstrap over Arch-based Linux, centred on **ScarliHQ**, a Go control
plane (dashboard, REST, WebSocket, MCP) that never touches the Docker socket directly —
a separate host bridge holds that privilege boundary. An own Arch ISO now **boots in QEMU
in CI** (BIOS/syslinux path, into the multi-user target); ScarLiXoS is still **not a
finished distribution** — installation, UEFI boot and real hardware are not proven yet.

What's inside, as of December 2026:

- **Own OpenAI-compatible gateway** in ScarliHQ (`/v1`, opt-in) — per-profile keys, budgets,
  content-free audit, no silent cloud fallback. Ollama and LiteLLM were removed.
- **Inference 2+1** — T1: SGLang (vLLM as a profile) · T2: BeeLlama / llama.cpp ·
  T3: InferSSD, experimental and refused in production routing.
- **Verified model manifests** — a model is served only with a declared source, licence and
  sha256-verified files. Unverified is not served.
- **Memory + ScarliNote** (opt-in) — Markdown vault as the source of truth, provenance on
  every record, sensitive writes wait for approval, per-profile isolation, right to forget.
- **Hive** (opt-in) — an agent registry over my own Agent Kernel: scoped tokens, closed
  capabilities, approval-gated delegation. No agent gets the admin token.
- **Compute lifecycle** — admission, reservation and governor-confirmed release joined
  end-to-end in code, with host inventory read from the host, not from a container.
- **Own Arch ISO** (archiso + Calamares) — builds in CI and boots in QEMU (BIOS/syslinux,
  multi-user target, first-run hardware detection). Release plumbing in code: detached GPG
  signing (key pending), update manifest/channel, Btrfs rollback tool, CycloneDX SBOM.
- **Security posture** — loopback bind by default, auth rate-limiting, opt-in everything,
  fail-closed when a dependency is missing.

### 📍 Status — proof over promise

| Phase | State |
|---|---|
| v21.0 — foundations & security | ✅ closed in code, green CI |
| v21.1 — own Arch ISO (archiso + Calamares) | 🟢 ISO builds and boots in QEMU in CI (BIOS/syslinux); signing/update/rollback/SBOM in code — install, UEFI and HW not yet proven |
| v21.2 — own gateway, inference 2+1 | ✅ closed in code except digest pins/benchmarks |
| v21.3 — Memory, Hive, ScarliNote | ✅ closed in code, all opt-in |
| v21.4 — Compute Fabric + iroh | ✅ closed in code; two-real-host proof open |
| v21.5 — deploy, catalogue, desktop, gaming | ✅ closed in code; HW session proof open |
| v21.6 — media & voice | ✅ closed in code; real engines/GPU proof open |
| v21.7 — Family RC | 🟢 slices A–C closed in code; slice D (HW proof & dogfooding) open |
| v21.5-alpha — first public alpha ISO | 🧪 pre-release, unsigned, ISO split into parts; testers welcome, HW acceptance still open |

Honest limits: **hardware acceptance is still open** — booting in QEMU is not the same as
proven on real hardware, and neither is merged-and-green in CI. UEFI/GRUB boot, Calamares
installation, LUKS, dual-boot and the rollback drill are not proven yet either, and ISO
signing waits for a real release key. I label it that way until it is proven.

> There is no stable ISO yet, but there is a first public alpha:
> **[v21.5-alpha](https://github.com/MoZoHuJa/OS/releases/tag/v21.5-alpha)** — an unsigned
> pre-release for testers (ISO split into two parts, with checksums, SBOM and notices).
> Expect a system under active construction, not a finished product; hardware acceptance
> is still open.

## 🛠️ Also on the bench

- **[ScarLiX Studio](https://github.com/MoZoHuJa/ScarLiX-Studio)** — a desktop
  customization platform for Linux/Wayland (Tauri 2 + Svelte 5 + Rust, SUDP project
  format, adapter SDK), public under MIT. niri + Noctalia first, Hyprland Lua
  generator as a second session.
- **ScarLiXoS GeN-0** — research and design for an own inference engine and PI agent
  layer on top of ScarLiXoS; not implemented yet.
- **XoXmiX** — a music production and recording studio/OS; the Genesis edition for my
  daughter is planned on NixOS + niri with an own Rust shell.
- **[arch-miix320](https://github.com/MoZoHuJa/arch-miix320)** — Arch Linux tuning for a
  small convertible.

## 🧰 Stack

`Go` · `Arch Linux / archiso` · `Btrfs` · `Calamares` · `Docker (host-bridge boundary)` ·
`SGLang` · `llama.cpp / BeeLlama` · `Qdrant / qmd (interfaces)` · `MCP` · `REST / WebSocket`

## 🌱 Principles

- **Local first** — models, memory and agents belong on my hardware.
- **Opt-in and fail-closed** — new surfaces stay off until deliberately enabled.
- **Approval before action** — sensitive writes and cross-profile delegation wait for a human.
- **Proof over promise** — CI-green, hardware-proven and planned are three different labels.

---

<p align="center">
  <sub>Banner design matches the ScarliHQ dashboard. Source: <a href="https://github.com/MoZoHuJa/OS/blob/main/docs/profile-banner.html">docs/profile-banner.html</a>.</sub>
</p>
