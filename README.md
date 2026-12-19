<img src="./assets/animated-profile-banner.gif" width="100%" alt="the-patch-dev · Linux, cybersecurity and open source">

<img src="./assets/terminal-split.gif" width="100%" alt="Split terminal showing skills and current projects. Text version below.">

<details>
<summary>Read the terminal text</summary>

**Profile** — Linux and networking, cybersecurity, Python, Bash, SQL, and packet analysis.

**Projects** — Mihari for security monitoring and NVIDIA Preflight for Fedora Silverblue diagnostics.

</details>

## `~/mihari`

<p align="center"><a href="https://mihari.dev/" title="Explore Mihari"><img src="./assets/mihari.png" width="84%" alt="Mihari SIEM"></a></p>

**Five failed logins in one second. One alert.**

I’m building a SIEM that reads logs offline. My favourite test? Replay the same log and check the alarm only fires once.

[Engineering notes ↗](https://mihari.dev/engineering/)　 [Try a simulation ↗](https://mihari.dev/simulations/)

## `~/silverblue-nvidia-preflight`

**Five NVIDIA modules. One check before I reboot.**

While setting up Secure Boot on Fedora Silverblue, I found that my NVIDIA module had no signer listed. I wrote a read-only Python tool to catch that before the next reboot.

`nvcheck` checks Secure Boot and key enrolment, then compares the kernel release, driver version, and signing metadata for all five modules in the default deployment.

[View the script and tests ↗](https://github.com/the-patch-dev/silverblue-nvidia-preflight)

<details>
<summary>Sample nvcheck result</summary>

```text
$ nvcheck
==== NVIDIA UPDATE PREFLIGHT ====
SecureBoot enabled
/etc/pki/akmods/certs/public_key.der is already enrolled

Target deployment: 45.20261219.0
Currently booted: False
Target kernel: 7.3.9-300.fc45.x86_64
NVIDIA version: 620.85.02

[PASS] nvidia
[PASS] nvidia-drm
[PASS] nvidia-modeset
[PASS] nvidia-uvm
[PASS] nvidia-peermem

==== PREFLIGHT PASSED ====
Metadata checks passed. Kernel acceptance remains untested.
```

If a check fails, the script stops and reports the reason. For example, a driver version mismatch produces this final message.

```text
==== PREFLIGHT FAILED ====
nvidia-drm: driver version mismatch
```

</details>

## `~/upstream`

**The cursor froze. The audio kept playing.**

[Bazzite #6629](https://github.com/ublue-os/bazzite/issues/6629) · I reported intermittent desktop hitches on Plasma Wayland and shared a Python probe that captures kernel stacks when KWin is slow to respond.

[NVIDIA #1361](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1361#issuecomment-7864110471) · I shared my RTX 3060 observations in an existing driver discussion. I couldn’t establish whether the desktop hitches and the suspend issue shared a cause.

## `~/toolbox`

**Security & networking**

<p>
<a href="https://www.wireshark.org/" title="Wireshark — Inspect packets" rel="noreferrer"><img src="./assets/Wireshark.svg" height="26" alt="Wireshark"></a>
<a href="https://www.tcpdump.org/" title="tcpdump — Capture traffic in a terminal" rel="noreferrer"><img src="./assets/tcpdump.svg" height="26" alt="tcpdump"></a>
<a href="https://www.netfilter.org/projects/iptables/" title="iptables — Test firewall rules" rel="noreferrer"><img src="./assets/iptables.svg" height="26" alt="iptables"></a>
<a href="https://www.wireguard.com/" title="WireGuard — VPN tunnels" rel="noreferrer"><img src="./assets/WireGuard.svg" height="26" alt="WireGuard"></a>
<a href="https://openwrt.org/" title="OpenWrt — Router firmware" rel="noreferrer"><img src="./assets/OpenWrt.svg" height="26" alt="OpenWrt"></a>
</p>

**Operating systems**

<p>
<a href="https://www.kali.org/" title="Kali Linux — Security labs" rel="noreferrer"><img src="./assets/Kali_Linux.svg" height="26" alt="Kali Linux"></a>
<a href="https://archlinux.org/" title="Arch Linux — Manual Linux installation" rel="noreferrer"><img src="./assets/ArchLinux.svg" height="26" alt="Arch Linux"></a>
<a href="https://www.debian.org/" title="Debian — Raspberry Pi lab" rel="noreferrer"><img src="./assets/Debian.svg" height="26" alt="Debian"></a>
<a href="https://fedoraproject.org/" title="Fedora — Silverblue" rel="noreferrer"><img src="./assets/Fedora.svg" height="26" alt="Fedora"></a>
<a href="https://linuxmint.com/" title="Linux Mint — Laptop environment" rel="noreferrer"><img src="./assets/Linux_Mint.svg" height="26" alt="Linux Mint"></a>
<a href="https://bazzite.gg/" title="Bazzite — Desktop investigations" rel="noreferrer"><img src="./assets/Bazzite.svg" height="26" alt="Bazzite"></a>
</p>

**Languages & scripting**

<p>
<a href="https://www.python.org/" title="Python — Data analysis" rel="noreferrer"><img src="./assets/Python-icon.svg" height="46" alt="Python"></a>
<a href="https://www.gnu.org/software/bash/" title="Bash — Shell scripting" rel="noreferrer"><img src="./assets/Bash-icon.svg" height="46" alt="Bash"></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/HTML/" title="HTML — Page structure" rel="noreferrer"><img src="./assets/HTML-icon.svg" height="46" alt="HTML"></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS/" title="CSS — Responsive layouts" rel="noreferrer"><img src="./assets/CSS-icon.svg" height="46" alt="CSS"></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/" title="JavaScript — Browser simulations" rel="noreferrer"><img src="./assets/JavaScript-icon.svg" height="46" alt="JavaScript"></a>
<a href="https://sqlite.org/" title="SQLite — Local storage" rel="noreferrer"><img src="./assets/SQLite-icon.svg" height="46" alt="SQLite"></a>
</p>

**Currently learning**

<p>
<a href="https://rust-lang.org/" title="Rust — Mihari Core" rel="noreferrer"><img src="./assets/Rust-icon.svg" height="46" alt="Rust"></a>
<a href="https://go.dev/" title="Go — Comparing detection behaviour" rel="noreferrer"><img src="./assets/Go-icon.svg" height="46" alt="Go"></a>
</p>

**Infrastructure**

<p>
<a href="https://www.cloudflare.com/" title="Cloudflare — Website delivery" rel="noreferrer"><img src="./assets/Cloudflare-icon.svg" height="46" alt="Cloudflare"></a>
<a href="https://www.docker.com/" title="Docker — Containers" rel="noreferrer"><img src="./assets/Docker-icon.svg" height="46" alt="Docker"></a>
<a href="https://www.raspberrypi.com/" title="Raspberry Pi — ARM home lab" rel="noreferrer"><img src="./assets/RaspberryPi-icon.svg" height="46" alt="Raspberry Pi"></a>
<a href="https://nginx.org/" title="NGINX — Web server" rel="noreferrer"><img src="./assets/NGINX-icon.svg" height="46" alt="NGINX"></a>
</p>

**Developer tools**

<p>
<a href="https://git-scm.com/" title="Git — Version control" rel="noreferrer"><img src="./assets/Git-icon.svg" height="46" alt="Git"></a>
<a href="https://github.com/" title="GitHub — Repositories" rel="noreferrer"><img src="./assets/GitHub-icon.svg" height="46" alt="GitHub"></a>
<a href="https://github.com/features/actions/" title="GitHub Actions — Automated tests" rel="noreferrer"><img src="./assets/GitHubActions-icon.svg" height="46" alt="GitHub Actions"></a>
<a href="https://code.visualstudio.com/" title="VS Code — Code editing" rel="noreferrer"><img src="./assets/VSCode-icon.svg" height="46" alt="VS Code"></a>
<a href="https://www.vim.org/" title="Vim — Terminal editing" rel="noreferrer"><img src="./assets/Vim-icon.svg" height="46" alt="Vim"></a>
</p>

<details>
<summary>Show all technology descriptions</summary>

- **Wireshark** — Inspect packets
- **tcpdump** — Capture traffic in a terminal
- **iptables** — Test firewall rules
- **WireGuard** — VPN tunnels
- **OpenWrt** — Router firmware
- **Kali Linux** — Security labs
- **Arch Linux** — Manual Linux installation
- **Debian** — Raspberry Pi lab
- **Fedora** — Silverblue
- **Linux Mint** — Laptop environment
- **Bazzite** — Desktop investigations
- **Python** — Data analysis
- **Bash** — Shell scripting
- **HTML** — Page structure
- **CSS** — Responsive layouts
- **JavaScript** — Browser simulations
- **SQLite** — Local storage
- **Rust** — Mihari Core
- **Go** — Comparing detection behaviour
- **Cloudflare** — Website delivery
- **Docker** — Containers
- **Raspberry Pi** — ARM home lab
- **NGINX** — Web server
- **Git** — Version control
- **GitHub** — Repositories
- **GitHub Actions** — Automated tests
- **VS Code** — Code editing
- **Vim** — Terminal editing

</details>

## `~/activity`

<a href="https://github.com/the-patch-dev?tab=overview#js-contribution-activity" title="View contribution history"><img src="./assets/activity.gif" width="100%" alt="117 contributions across 9 active days, 22 November to 19 December 2026"></a>
