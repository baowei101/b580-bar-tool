# b580-bar-tool

[English](README.md) | **简体中文**

不改 BIOS，把 Intel Arc B580 的 PCIe BAR2 窗口从 512MB 扩到 16GB。

**为什么绕开固件**：BIOS 里确实有 BAR 大小选项（出厂 256MB），但这台机器能正常起来的最大值只有
512MB；再往上调就卡 POST —— 无显示输出、无 IPMI，只能到现场断电、清 CMOS。所以本项目在系统起来
之后改写 ReBAR Control，再让内核重新分配上游桥窗口。

**为什么能成**：`xe` 驱动自带的 `pci_resize_resource()` 只在**现有桥窗口内**找空间，开机与演练
两次实测都报 `no space` / `-ENOSPC`；本项目"先写 Control、再全量 re-enumeration"走的是
`pbus_reassign_bridge_resources`，它会重排并扩大桥窗口。实测三级跳：

| 阶段 | 根端口窗口 | BAR2 |
|---|---|---|
| 初始（BIOS 已设到能起来的 512MB） | 520MB | 512MB |
| `apply --size 10` 探针（1GB，必须扩窗才成） | 1032MB | 1024MB |
| `apply --size 14`（16GB） | 16392MB | **16384MB** |

## 用法

```bash
sudo ./b580-bar-tool.sh status     # 只读：寄存器与窗口现状
sudo ./b580-bar-tool.sh gpu        # 只读：列出全部显示设备身份（多卡必跑）
sudo ./b580-bar-tool.sh check      # 只读：逐条验证 apply 的前置条件
sudo ./b580-bar-tool.sh plan       # dry-run：打印完整执行计划
sudo ./b580-bar-tool.sh rehearse   # 演练：只做 remove+rescan，不写 Control
sudo ./b580-bar-tool.sh apply      # 真正执行（需输入 YES 确认）
sudo ./b580-bar-tool.sh rollback   # 把 Control 恢复到 apply 前记录的值
```

`--size <N>` 指定目标幂次（默认取本卡支持上限 14 = 16GB）；`--yes` 跳过交互确认；
`--gpu <BDF>` 手工指定设备。多卡环境先跑 `tools/gpu-topology.sh --plan`，它会直接给出每张卡
该执行的命令。

BAR2 是**运行时状态**：重启或断电后配置空间由 BIOS 重置，需重新 `apply`。脚本不写任何持久配置。

## ⚠️ 风险

- 扩 BAR 必须 `remove` 根端口再 rescan，少数芯片组不容忍重新枚举，**可能导致内核挂死**。
  本机 C610 实测演练 4 秒通过，但不保证你手上这块板子。
- 先跑 `rehearse`，并 `sudo ./tools/wd-enable.sh` 打开硬件看门狗（60 秒无响应即复位整机），
  避免挂死后要去机房断电。
- `rollback` 依赖 `/var/lib/b580-bar-tool.state`，**不是空操作**；想确认现状请用 `status`。

## 仓库内容

```
b580-bar-tool.sh   主脚本（单文件，无外部依赖）
tools/             拓扑探测、按锚点分组批量扩容、GPU 服务启停、硬件看门狗
bench/             基准脚本与实测报告
```

## 文档

长篇文档（环境实测、ReBAR 踩坑总表、独立评审归档、候选实现存档、免责声明与致谢）已移到
**私有仓库** `b580-bar-tool-docs`——它们对使用者不是必需品，公开也没必要。需要查阅请开 issue
或直接联系作者。

## 许可

MIT，见 [LICENSE](LICENSE)。
