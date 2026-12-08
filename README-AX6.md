# OpenWRT-CI-AX6

Dedicated GitHub Actions build for **Redmi AX6 (qualcommax / ipq807x)**.

Based on [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI) (MIT).
Only the `redmi_ax6` and `redmi_ax6-stock` profiles are built; all other device
workflows have been removed. The current router uses the **stock layout**; pick
the `*stock*` image unless your bootloader/layout requires the non-stock image.

## Builds

- Workflow: `.github/workflows/AX6.yml`
- Trigger: after `Auto-Clean` (daily), or manual `workflow_dispatch`
- Reusable core: `.github/workflows/WRT-CORE.yml`
- Device config: `Config/IPQ807X-AX6.txt`
- Package config: `Config/GENERAL-AX6.txt` (selected by `WRT-CORE` when
  `WRT_CONFIG` contains `AX6`)
- Release artifact: one firmware release containing the AX6 images

The default build settings in `AX6.yml` are:

| Setting | Value |
|---|---|
| LAN IP | `192.168.10.1`（沿用原项目） |
| Hostname | `OWRT` |
| Wi-Fi SSID | `OWRT`（沿用原项目） |
| Wi-Fi password | 沿用原项目 QCA-ALL 默认（不在文档中展示） |
| Router login | `WRT_PW: 无`（沿用原项目，仅提示用） |
| Theme | `vantage` |

账号和密码沿用上游 QCA-ALL 的默认配置；如需改 LAN 地址或 Wi-Fi，
再编辑 `.github/workflows/AX6.yml`。

## Excluded packages

The following components from the live router cleanup are not selected:

- `sing-box`, `luci-app-homeproxy` (+ dashboard)
- `gecoosac`, `luci-app-gecoosac`
- `natmapt`, `luci-app-natmapt`, `stuntman-client`
- `samba4-server`, `samba4-libs`, `luci-app-samba4`, `kmod-fs-ksmbd`
- `relayd`, `luci-proto-relay`
- `wsdd2`
- `usbmuxd`, `usb-modeswitch`, `libimobiledevice`, `libusbmuxd`,
  `libimobiledevice-glue`, `usbutils`, `usbids`
- USB / SATA / NVMe kernel modules and storage tools:
  `kmod-usb*`, `kmod-ata-*`, `kmod-nvme`, `kmod-scsi-core`,
  `smartmontools`, `smartmontools-drivedb`, `parted`, `gdisk`, `cgdisk`,
  `sgdisk`, `sfdisk`, `cfdisk`, `fdisk`, `mmc-utils`, `nvme-cli`, `libnvme`
- `kmod-bonding`, `proto-bonding`
- `kmod-wireguard`
- `luci-app-diskmanager`, `luci-app-diskman`, `luci-app-mini-diskmanager`,
  `luci-app-partexp`
- `luci-app-wolultra` (超级网络唤醒) and `etherwake`
- `automount`

`radius` is an init script provided by `wpad-openssl`; it is not an independent
package. `packet_steering` and `modem` init scripts belong to `netifd` /
`base-files`; they are base-system scripts, not removable packages. They can be
disabled after flashing if needed.

## Kept for the current router

- `tailscale` + `luci-app-tailscale-community`
- `banip` + `luci-app-banip`
- `kmod-tun` (Tailscale)
- `luci-app-upnp` / `miniupnpd`
- `fullconenat-sonic`
- NSS / DSA / PHY / firewall / block-mount and other core target packages

## How to publish this as your own fork

1. On GitHub, fork `VIKINGYFY/OpenWRT-CI` to your account.
2. Clone the fork locally.
3. Copy the contents of this directory over the fork (or push this directory
   as a new repository).
4. Commit and push.
5. In the fork's **Actions** tab, enable workflows.
6. Scheduled workflows are disabled by default on forks; run `AX6` manually
   once, and make sure `Auto-Clean` is enabled if you want the daily chain.
7. Download the AX6 image from the release and flash the **stock layout** image
   for the current router.

## Validation

Before a full build, use the manual `AX6` workflow with `TEST: true` to generate
the config and inspect the uploaded config artifact. The build's generated
`.config` is included in the release upload as `Config-IPQ807X-AX6-*.txt`.

## License

MIT, following the upstream project. Keep the original copyright and license.
