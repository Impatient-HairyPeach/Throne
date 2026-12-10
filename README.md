> **⚠️ 自用分支说明 / Personal Fork Notice**
>
> 本仓库为个人自用 Fork（基于上游 [throneproj/Throne](https://github.com/throneproj/Throne) `dev` 分支），仅用于个人日常使用与云端构建，不对外提供技术支持。
>
> **相比上游新增改动：**
> 1. **允许路由规则出站直接选择 `Auto` / `Balancer`（`autoselector`）**：
>    - 解除路由编辑器下拉列表、路由校验及 `throne://route/...` 导入器对 `autoselector` 的限制；
>    - 配置生成器支持多个 `auto-selector` 独立成员前缀（避免 tag 冲突）并自动联动内置 Xray。
> 2. **Auto Selector 新增 `Most stable (Least Load)` 稳态策略**：
>    - 自动启用真实连接被动评分（`passive` + 60 分钟站点记忆）、至少 `500ms` 切换容差、单节点粘性（禁用轮换防 IP 跳动）以及切换不中断现有连接（`interrupt_exist_connections: false`）。
>
> **下载 / Download：**
> - **Releases 下载**：[GitHub Releases](https://github.com/Impatient-HairyPeach/Throne/releases)
> - **最新云端构建产物（Artifacts）**：[GitHub Actions · Throne build matrix](https://github.com/Impatient-HairyPeach/Throne/actions/workflows/build.yml)
>
> 配套安卓自用分支：[ThroneForAndroid](https://github.com/Impatient-HairyPeach/ThroneForAndroid)（[Android 下载](https://github.com/Impatient-HairyPeach/ThroneForAndroid/releases) / [Actions 构建](https://github.com/Impatient-HairyPeach/ThroneForAndroid/actions/workflows/preview.yml)）

---

<div align="center">

<img src="res/public/Throne.png" width="128" alt="Throne logo">

# Throne

**Cross-platform Qt desktop proxy client, powered by [sing-box](https://github.com/SagerNet/sing-box)**

[![Release](https://img.shields.io/github/v/release/throneproj/Throne?style=flat-square&label=release&color=2F80ED)](https://github.com/throneproj/Throne/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/throneproj/Throne/total?style=flat-square&logo=github&label=downloads)](https://github.com/throneproj/Throne/releases)
[![Stars](https://img.shields.io/github/stars/throneproj/Throne?style=flat-square&logo=github&label=stars)](https://github.com/throneproj/Throne/stargazers)
[![License](https://img.shields.io/github/license/throneproj/Throne?style=flat-square&color=6E7781)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-@ThroneProj-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/ThroneProj)
[![Sponsor](https://img.shields.io/badge/Sponsor-Throne-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white)](#supporting-throne)

</div>

Throne manages proxy profiles and subscriptions, routes traffic with rule-based routing profiles, and works either as a system proxy or in Tun mode. It also runs headless, as a service or in a container, controlled with [thronectl](https://github.com/throneproj/Throne-api): see [Headless Throne](https://throneproj.github.io/headless/).

<p align="center">
  <img width="1002" height="788" alt="image" src="https://github.com/user-attachments/assets/60205ed1-94d4-421d-a4f7-c1abe4b03d91" />
</p>

## Installation

Portable ZIPs and installers for every platform are on [GitHub Releases](https://github.com/throneproj/Throne/releases). The [installation guide](https://throneproj.github.io/get_started/installation/) covers the rest, including the Linux install script, the APT and RPM repositories, the AUR and the other package managers.

### macOS
Apple platforms have a very strict security policy and since Throne does not have a signed certificate, you will have to remove the quarantine using `xattr -d com.apple.quarantine /path/to/throne.app`. Move `Throne.app` to `/Applications` before the first launch — the built-in privilege escalation opens `Terminal` to make the core setuid-root, and that step can fail while the app is still inside `~/Downloads`.

The Homebrew cask (macOS 14.4 or newer, Apple Silicon and Intel) does both for you; update with `brew upgrade --cask throne`.
```bash
brew install --cask throneproj/tap/throne
```

## Supported protocols

- SOCKS
- HTTP(S)
- Shadowsocks
- Trojan
- VMess
- VLESS
- TUIC
- Hysteria
- Hysteria2
- AnyTLS
- Mieru
- Snell
- NaïveProxy
- TrustTunnel
- ShadowTLS
- WireGuard
- AmneziaWG
- MASQUE
- SSH
- DNSTT / VayDNS
- MasterDNS
- Xray VLESS (XHTTP/XDRIVE)
- OpenVPN/OpenConnect
- Custom Outbound (Both sing-box and Xray)
- Custom Config (Both sing-box and Xray)
- Chaining outbounds
- Extra Core

## Subscription Formats

Various formats are supported, including share links, various JSON representation of sing-box configs, and v2rayN link format as well as limited support for Shadowsocks and Clash formats.

Deep links are also supported, read the [documentation](https://throneproj.github.io/advanced/deeplinks/) for more information.

## Supporting Throne

If Throne is useful to you, you can support its development through [GitHub Sponsors](https://github.com/sponsors/Mahdi-zarei) or with a crypto donation to one of these addresses:

| Coin | Network | Address |
|:--|:--|:--|
| **USDT** · **TRX** | TRON (TRC20) | `THR2gbWMaTZh8ACk3VYAAyNRVffvdTRikj` |
| **USDT** · **USDC** | BNB Smart Chain (BEP20) · Ethereum (ERC20) | `0x7c2dF1867f5AaEE807a835fB3c55E4de4507888A` |
| **XMR** | Monero | `4AYwwN8qMQCSUb3XfwzfrLNPMHfDme6U7CmNtQY4idCF8GtHHLG68VA3iZK867ypuKFr8J7CjXiJ96eFUA2T6aLVRUbgY3A` |

## Credits

- [SagerNet/sing-box](https://github.com/SagerNet/sing-box)
- [XTLS/Xray-core](https://github.com/xtls/xray-core)
- [Qv2ray](https://github.com/Qv2ray/Qv2ray)
- [Qt](https://www.qt.io/)
- [simple-protobuf](https://github.com/tonda-kriz/simple-protobuf)
- [fkYAML](https://github.com/fktn-k/fkYAML)
- [quirc](https://github.com/dlbeer/quirc)
- [srombauts/sqlitecpp](https://github.com/srombauts/sqlitecpp)
- Service logos: [Simple Icons](https://github.com/simple-icons/simple-icons), [theSVG](https://github.com/glincker/thesvg) and [selfh.st/icons](https://github.com/selfhst/icons) (CC BY 4.0)
