# 🔒 翻墙技术指南

> 全面解析翻墙技术与代理工具，从入门到精通 | V2Ray / Clash / Trojan / WireGuard

[![GitHub stars](https://img.shields.io/github/stars/clashhub-net/proxy-tech-guide)](https://github.com/clashhub-net/proxy-tech-guide/stargazers)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

---

## 📚 目录

- [协议对比](#协议对比)
- [客户端推荐](#客户端推荐)
- [自建教程](#自建教程)
- [规则配置](#规则配置)
- [疑难解答](#疑难解答)

---

## 协议对比

> 翻墙协议 代理协议 VS 传统VPN

| 协议 | 隐蔽性 | 速度 | 易用性 | 推荐度 |
|------|--------|------|--------|--------|
| **VLESS+Reality** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Trojan** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Vmess** | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **WireGuard** | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |

> **推荐**：目前最推荐 **VLESS+Reality** 和 **Trojan** 协议，抗封锁能力强。
> 
> 相关工具：[规则集订阅](https://clashhub.net/rules) | [导航站](https://nav.clashvip.net)

---

## 客户端推荐

### 全平台客户端

| 客户端 | 平台 | 支持协议 | 推荐度 |
|--------|------|----------|--------|
| [Clash for Windows](https://clash-for-windows.net) | Windows | SS/SSR/V2Ray/Trojan | ⭐⭐⭐⭐⭐ |
| [ClashX](https://clash-for-windows.net) | Mac | SS/SSR/V2Ray/Trojan | ⭐⭐⭐⭐⭐ |
| [Clash for Android](https://clash-for-windows.net) | Android | SS/SSR/V2Ray/Trojan | ⭐⭐⭐⭐ |
| [Shadowrocket](https://nav.clashvip.net) | iOS | SS/V2Ray/Trojan | ⭐⭐⭐⭐⭐ |
| [Stash](https://nav.clashvip.net) | iOS | Clash | ⭐⭐⭐⭐ |

### 快速下载

- **Windows**: [Clash for Windows 下载](https://clash-for-windows.net)
- **Mac**: [ClashX Pro 下载](https://clash-for-windows.net)
- **Android**: [Clash for Android](https://clash-for-windows.net)
- **iOS**: [App Store 搜索 Shadowrocket](https://nav.clashvip.net)

---

## 自建教程

### VPS 推荐

> 翻墙服务器购买 VPS 推荐 搬瓦工 HostHatch

| 推荐商家 | 特点 | 价格 | 推荐度 |
|----------|------|------|--------|
| 搬瓦工 | 稳定、快速、支持支付宝 | $49.99/年 | ⭐⭐⭐⭐⭐ |
| HostHatch | 大硬盘、高性价比 | $29/年 | ⭐⭐⭐⭐ |
| DMIT | CN2 GIA 线路 | $69.9/年 | ⭐⭐⭐⭐ |

> 购买 VPS 后，推荐使用 [ClashHub 规则集](https://clashhub.net/rules) 进行配置

### Xray VLESS+Reality 搭建

**1. 安装 Xray**

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mack-a/v2ray-agent/master/install.sh)
```

**2. 选择安装选项**
- 安装类型：`2`
- 安装协议：`3` (VLESS+Reality)

**3. 配置 Reality**
```json
{
  "inbounds": [{
    "port": 443,
    "protocol": "vless",
    "settings": {
      "clients": [{"id": "your-uuid"}],
      "flow": "xtls-rprx-vision"
    },
    "streamSettings": {
      "network": "tcp",
      "security": "reality",
      "realitySettings": {
        "show": false,
        "dest": "www.microsoft.com:443",
        "xver": 0
      }
    }
  }]
}
```

**4. 获取订阅链接**
安装完成后会自动生成订阅地址，导入 [Clash for Windows](https://clash-for-windows.net) 使用。

### Trojan-Go 搭建

```bash
# 安装 Trojan-Go
wget -N https://raw.githubusercontent.com/trojan-gfw/trojan-go/master/install.sh && bash install.sh
```

### WireGuard 搭建

```bash
# 安装 WireGuard
apt update && apt install wireguard -y

# 生成密钥对
wg genkey | tee privatekey | wg pubkey > publickey
```

---

## 规则配置

### Clash 规则推荐

**订阅地址**：[ClashHub 规则集](https://clashhub.net/rules)

**推荐规则集**：
- `GEOIP,CN` - 国内外分流
- `DOMAIN-SUFFIX,google.com` - Google 全站
- `DOMAIN-SUFFIX,tiktok.com` - TikTok 解锁
- `DOMAIN-KEYWORD,ads` - 广告拦截

**完整规则配置示例**：

```yaml
proxy-groups:
  - name: "🚀 节点选择"
    type: select
    proxies:
      - 🇭🇰 香港节点
      - 🇯🇵 日本节点
      - 🇺🇸 美国节点
      - 🔀 自动选择

rules:
  - GEOIP,CN,DIRECT
  - DOMAIN-SUFFIX,google.com,🚀 节点选择
  - DOMAIN-SUFFIX,youtube.com,🚀 节点选择
  - DOMAIN-SUFFIX,tiktok.com,🚀 节点选择
  - DOMAIN-KEYWORD,google,🚀 节点选择
  - MATCH,🚀 节点选择
```

### 广告拦截规则

```yaml
# 广告拦截规则
- DOMAIN-KEYWORD,analytics,REJECT
- DOMAIN-KEYWORD,tracking,REJECT
- DOMAIN-SUFFIX,doubleclick.net,REJECT
- DOMAIN-SUFFIX,googlesyndication.com,REJECT
```

> 更多规则：[导航站规则页](https://nav.clashvip.net)

---

## 疑难解答

### Q: 节点延迟高、速度慢？

**解决方案**：
1. 换用更近的节点（香港/日本优先）
2. 开启 BBR 加速：
```bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p
```

2. 查看 [论坛](https://bbs.clashhub.net) 获取优质节点推荐

### Q: V2Ray/Trojan 连接不稳定？

**解决方案**：
1. 使用 **VLESS+Reality** 或 **Trojan** 协议
2. 开启 TLS 1.3：
```json
{
  "tlsSettings": {
    "minVersion": "1.3"
  }
}
```

### Q: iOS 无法使用？

**解决方案**：
1. 使用 **Shadowrocket** 或 **Stash**
2. 导入订阅链接：[Clash for Windows 订阅转换](https://nav.clashvip.net)

### Q: 如何检测节点质量？

1. [节点测速](https://nav.clashvip.net) - 在线测速工具
2. [Clash 延迟测试](https://clash-for-windows.net) - 内置测试功能
3. 查看 [论坛用户反馈](https://bbs.clashhub.net)

---

## 🔗 推荐资源

| 资源 | 链接 | 说明 |
|------|------|------|
| Clash 客户端 | [clash-for-windows.net](https://clash-for-windows.net) | 全平台下载 |
| 规则订阅 | [clashhub.net/rules](https://clashhub.net/rules) | 自动更新 |
| 资源导航 | [nav.clashvip.net](https://nav.clashvip.net) | 一站式导航 |
| 技术论坛 | [bbs.clashhub.net](https://bbs.clashhub.net) | 交流讨论 |
| 机场服务 | [clashvip.net](https://clashvip.net) | 稳定节点 |

---

## 📜 免责声明

本仓库仅供技术学习交流使用。请遵守当地法律法规。

---

**© 2024 [ClashHub](https://clashhub.net) | [GitHub](https://github.com/clashhub-net)**
