# Skills

这里收集可复用的 Codex skills。每个 skill 直接放在仓库根目录，包含自己的 `SKILL.md`；后续会继续添加。

| Skill | 用途 |
| --- | --- |
| [openclash-subconverter-extended](openclash-subconverter-extended/SKILL.md) | 在 OpenWrt/Kwrt 上安装、升级、调优和排查 OpenClash、Mihomo、SubConverter-Extended 与 AdGuard Home（含旁路由调优、Fake-IP/DNS 防泄露、多 Provider 流量分级与 TLS/403 排障）。 |
| [home-wifi-network-diagnostics](home-wifi-network-diagnostics/SKILL.md) | 针对家庭 Wi-Fi、局域网多级 NAT 与 Bufferbloat 进行严格串行基准测速、透明代理避坑诊断及路由器无线信道/160 MHz 调优。 |

## 在 Codex 中使用

```sh
git clone https://github.com/Lyears/skills.git
mkdir -p "$HOME/.agents/skills"
ln -s "$(pwd)/skills/openclash-subconverter-extended" \
  "$HOME/.agents/skills/openclash-subconverter-extended"
```

用户级 skill 统一保存在 `~/.agents/skills/`。若本机已有 `~/.agents/link-skills.sh`，运行该脚本可统一链接到 Codex、Claude 和 Grok 的技能目录；其他环境可按客户端要求创建对应软链接。重新加载客户端技能后，即可按名称使用 `openclash-subconverter-extended`。仓库中的参考案例包含特定版本和架构的操作记录；在其他设备上执行前，应先按 skill 检查固件、包管理器和上游发布版本。

本仓库不包含上游 APK/IPK 安装包或私人订阅链接。SubConverter-Extended、OpenClash 和 luci-app-run 属于各自维护者，遵循各自的许可证。本仓库原创的 skill 文档与辅助脚本采用 [MIT License](LICENSE)。
