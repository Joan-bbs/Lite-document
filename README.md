# Lite 文档

![Lite](public/assets/lite-banner.svg)

本手册适用于 [Joan-bbs/Lite](https://github.com/Joan-bbs/Lite)。Lite-Plus 是独立项目，不属于本仓库的发行范围。

[安装主控](install/linux.md) · [安装 Agent](install/agent.md) · [主控下载](https://github.com/Joan-bbs/Lite/releases) · [主题下载](https://github.com/Joan-bbs/Lite-theme/releases)

## 自有化版本的网络设置

- 主控 2.4.1 默认通过本地 MMDB 判断地区。首次缺少数据库或点击更新时从 Joan-bbs/Lite 的 lite-assets 分支下载。升级后请检查“设置 → 通用”保留的历史配置。
- 外部 ASN 补查与自动汇率默认关闭。前者会向第三方查询未识别的路由 IP，后者每 6 小时获取参考汇率。
- 主题市场没有预设目录。可直接上传 ZIP、添加自选来源或继续使用内置主题。
- Agent 2.4.0.1 从主控的 /api/public/client-ip 获取当前地址。先升级主控。主控只有 IPv4 时，若还需上报 IPv6，可使用 --custom-ipv6 指定。反向代理须正确传递客户端地址，且不得缓存此接口。
- 默认沿用系统 DNS。对 --custom-dns 可通过 --fallback-dns 添加逗号分隔的备用解析器，不配置时没有公共备用列表。
- 主题使用系统字体。MJPEG 优先复用 data/font.ttf，缺少时从 lite-assets 获取附带 OFL 的霞鹜文楷包。

## 本地运行

```bash
pnpm install
pnpm docs:dev
```

## 构建

```bash
pnpm docs:build
```

构建产物位于 `.vitepress/dist`。

GitHub Pages 构建会根据当前 Pages 域名自动设置资源基础路径；仓库路径部署使用 `/Lite-document/`。

## 内容口径

- 当前内容按 Lite `2.3.10` 的当前构建、Lite-agent `2.3.10.1` 和 Lite-Theme `1.3.0` 编写。
- Plus 章节按 Lite-Plus `0.2.0`、Lite-Plus-agent `0.2.0.0` 的当前代码编写，覆盖独立部署、Lite 升级、节点管理、服务器防火墙与服务防护；共用主题为 Lite-Theme `1.3.0`。
- 与上游行为一致的功能会明确写明一致；仅兼容数据或接口的功能会注明兼容范围；Lite 差异会单独标注。
- 当前配套 Agent 使用独立的 [`Joan-bbs/Lite-agent`](https://github.com/Joan-bbs/Lite-agent) 仓库、`Lite-agent` 二进制和更新源。
- Agent 页面覆盖安装、状态、日志、更新、重启、卸载和凭据保留，不再只提供安装命令。
- MCP 代理页面覆盖客户端接入、服务器授权、访问期限、活动授权编辑、操作记录和撤销；Linux 安装页面同时覆盖 systemd 与 OpenWrt / iStoreOS procd。
- 定时任务页面覆盖四种计划、北京时间、身份确认、立即执行、节点输出和退出码，以及停用与恢复规则。
