# v0.2.5 — Unraid 7.4.1 / 6.18.64-Unraid

## English

Unraid 7.4.1 uses `6.18.64-Unraid`. Older releases have no matching kernel
package, so the plugin cannot provide the hwmon device after the OS upgrade.

This release adds a module built for `6.18.64-Unraid` using the running
Unraid kernel configuration. Separate 0.2.5 packages remain available for
`6.18.38-Unraid`, `6.18.54-Unraid`, and `6.18.58-Unraid`, each with its own
SHA-256 sidecar. The older modules are repackaged without recompilation.

EC/PWM behavior, DMI guards, experimental read-only profiles, the verified
boot-flash cache, and the local Plugins list icon are unchanged. The plugin
and package version is 0.2.5; the unchanged driver source still reports
MODULE_VERSION 0.2.0.

Validation: N5 / F8NAA / BIOS 1.04, Unraid 7.4.1 / `6.18.64-Unraid`;
normal module load, four temperature channels, three RPM inputs, four PWM
nodes, and recovery of the existing HDD/SSD FanCtrl Plus 2 bindings. Original
fan curves were preserved, and cached same-version installation was verified.
Installer regression cases cover offline cache, corrupt cache refresh,
missing package, invalid checksum, installation failure, wrong kernel, and
module-load failure for each of the four supported kernel names.

A full machine reboot and fresh installations of the older Unraid versions
were not repeated for this maintenance release. The PCIe header still has
no usable RPM feedback; zero RPM is expected.

## 中文

Unraid 7.4.1 使用 `6.18.64-Unraid`，旧发布缺少匹配包，系统升级后插件无法
提供 hwmon 设备。

v0.2.5 使用运行内核的原始配置构建新模块，同时分别提供
`6.18.38-Unraid`、`6.18.54-Unraid`、`6.18.58-Unraid` 的安装包与 SHA-256
文件。旧内核沿用已验证模块，仅更新插件与 WebGUI 包版本。

EC/PWM 行为、DMI 限制、实验机型只读模式、闪存校验缓存和插件列表本地图标
保持不变。插件/包版本为 0.2.5，驱动 MODULE_VERSION 仍为 0.2.0。

已在 N5 / F8NAA / BIOS 1.04 的 Unraid 7.4.1 验证模块加载、四路温度、三路
转速、四路 PWM 节点，以及原 HDD/SSD FanCtrl Plus 2 配置恢复。原风扇曲线
保留，闪存同版本重装已通过。四个内核名称分别执行七项安装器回归测试。

本次未重复整机重启或旧版系统全新安装测试。PCIe 风扇没有可用转速反馈，
显示零 RPM 为预期行为。
