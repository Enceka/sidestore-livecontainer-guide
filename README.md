# SideStore + LiveContainer：用 AmneziaWG 和 EMP 完成刷新

本文记录一次已安装 SideStore 与 LiveContainer 后的连通性排查：AmneziaWG 隧道显示已连接，但 SideStore 仍报告设备不可达。启用 SideStore 的 EMP for WireGuard 后，健康检查通过，手动刷新成功。它是针对这一组合的实测记录，不是所有版本通用的从零安装教程。

## 环境与前提

- 测试时使用的 SideStore 版本约为 0.6.4-20260714，AmneziaWG 为 3.14 (0)。不同版本的菜单和行为可能不同。
- SideStore 和 LiveContainer 已安装；从 LiveContainer 图标进入后可见 SideStore，My Apps 中已有 LiveContainer。
- 配对文件已加载，设备连接 Wi-Fi；AmneziaWG 中已有名为 SideStore 的配置。初始安装、配对和 VPN 前提请先参考官方文档，本文不重做这些步骤。
- 不要公开 Apple 账户信息、配对文件、VPN 私钥或完整配置。本文仅列出本次检查到的非密钥字段，不能替代适用于自己设备的配置。

## 本次配置的检查点

已有的 SideStore 配置中，接口地址为 `10.7.0.10/24`，peer 的 endpoint 为 `127.0.0.1:51820`，Allowed IP 为 `10.7.0.1/32`。其中 `127.0.0.1` 指向设备自身，不是远程服务器。我们没有修改这些值；请使用适合自己安装方式的配置，不要仅凭这几项手工拼接或复制密钥。

## 操作步骤

1. 连接 Wi-Fi，打开 AmneziaWG，启用已有的 SideStore 隧道。切换 VPN 可能影响设备当前使用的其他 VPN。
2. 打开 SideStore，在 Settings → Advanced Settings 中启用 **Enable EMP for wireguard**。该选项启用 SideStore 一侧与 WireGuard 配合的服务；菜单名称和可用性取决于版本。
3. 返回 Settings → Health Check，检查 Wi-Fi、VPN、设备可达性及配对文件状态。等待检查完成，不要只凭 VPN 图标或握手日志判断成功。
4. 进入 My Apps，点击 **Refresh All**。完成后检查 LiveContainer 的剩余天数与 Error Log，再回到 Health Check 验证状态。

## 本次结果与限制

- 启用隧道但 EMP 关闭时：VPN tunnel 显示 connected，peer `10.7.0.1` 被识别，但 TCP port poll failed，设备不可达。
- 启用 EMP 后：Wi-Fi、VPN、设备可达性和配对文件检查通过。手动 Refresh All 后，LiveContainer 显示 7 DAYS，Error Log 为 No Errors；DDI 显示 Mounted，Health Check 显示 System Healthy。
- 后台刷新开关已经开启，但无人值守自动刷新尚未验证。不要把一次手动成功当成自动刷新保证；到期前检查剩余天数，必要时连接 Wi-Fi、启用 SideStore 隧道和 EMP 后手动刷新。

## 排查思路

- **隧道未连接**：先确认 Wi-Fi、正确的 SideStore profile 与 VPN 状态，再看 Health Check 和 AmneziaWG 日志。不要仅因握手重试、接收字节为零就判断 loopback 配置无效。
- **隧道连接但设备不可达**：核对 SideStore 中 EMP for WireGuard 是否开启，以及实际 profile 与当前安装方式是否匹配；重新运行 Health Check。若版本没有该选项，参考对应版本的官方说明，不要盲目改地址或密钥。
- **配对文件未加载或失效**：按 SideStore 官方安装文档检查配对流程。配对文件是私有数据，不要贴到 issue 或仓库。
- **刷新失败或 DDI 未挂载**：查看 Error Log 和 Health Check，先解决报告的连通性或配对问题，再重试 Refresh All。本次 DDI 在刷新后变为 Mounted；这不是所有错误的通用修复。

## 参考资料

- [SideStore 安装前提](https://docs.sidestore.io/docs/installation/prerequisites)
- [SideStore 官方文档](https://docs.sidestore.io/)
- [LiveContainer 项目](https://github.com/LiveContainer/LiveContainer)
- [LocalDevVPN 项目](https://github.com/jkcoxson/LocalDevVPN)（SideStore 文档建议的设备端 VPN 方案；本文实测的是已有的 AmneziaWG 配置）
