# BKDashboard-MOD

[BKDashboard](https://github.com/QsSama-W/BKDashboard) 的官方插件仓库。

在面板「插件 → 从仓库安装」里填入索引地址即可：

```
https://raw.githubusercontent.com/QsSama-W/BKDashboard-MOD/main/index.json
```

## 插件

| 标识 | 版本 | 作用 |
| --- | --- | --- |
| frp | 1.0.0 | frp 内网穿透：frpc 多连接 / frps 单实例的安装、启停、配置与日志 |
| cftun | 1.0.0 | Cloudflare 账号隧道：安装 cloudflared、隧道与 ingress、DNS 绑定、启停 |
| argo | 1.0.0 | Cloudflare 快速隧道：免账号把本地服务临时暴露到公网（trycloudflare.com） |
| warp | 1.1.0 | 给纯 IPv6 主机套一个 WARP 的 IPv4 出口，只允许接管一个协议栈 |
| singbox | 1.0.0 | sing-box 状态、入站、分享链接、交互式安装与服务启停 |

## 安装方式

**仓库安装（推荐）**：面板「插件」页 → 仓库地址填上面的索引 → 「读取仓库」→ 逐条点「安装」。

**手动安装**：把 `packages/` 里的 zip 下载下来，在面板「插件 → 上传安装」里选它；或者解压后把 `.py` 放到 `/opt/bkdashboard/modules/`、`ui/<标识>.html` 放到 `/opt/bkdashboard/modules/ui/`，然后执行 `bk restart`。

## 仓库结构

```
index.json          插件索引（面板读取）
packages/
  frp-1.0.0.zip     每个包内是 <标识>.py + ui/<标识>.html
  cftun-1.0.0.zip
  argo-1.0.0.zip
  warp-1.1.0.zip
  singbox-1.0.0.zip
```

## 索引格式

```json
{
  "modules": [
    {
      "name": "frp",
      "version": "1.0.0",
      "desc": "说明文字",
      "url": "https://raw.githubusercontent.com/QsSama-W/BKDashboard-MOD/main/packages/frp-1.0.0.zip",
      "sha256": "包文件的 sha256",
      "size": 11949
    }
  ]
}
```

面板只接受 `https` 地址，**没有 `sha256` 的条目会被拒绝安装**。

## 安全提醒

插件以 root 身份在面板进程里运行，没有沙箱。只安装你信任来源的插件。

---

## License

MIT
