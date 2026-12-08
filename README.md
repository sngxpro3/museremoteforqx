# museremoteforqx

Quantumult X 远程分流规则：Muse 专用。

## 规则内容

`Muse.list` 共 5 条规则，全部走 `Muse` 策略组：

| 域名 | 说明 |
| ---- | ---- |
| muse.ai | Muse 主站 / App |
| agent.meta.ai | Muse agent 后端 |
| api.meta.ai | Meta Model API |
| meta.ai | Meta AI（含上面两个子域名兜底） |
| dev.meta.ai | Model API 文档与控制台 |

## 在 Quantumult X 里使用

### 1. 先建一个 Muse 策略组

QX → 设置 → 配置文件 → 编辑配置文件，在 `[policy]` 里加一行（节点名字换成你自己的）：

```
[policy]
static=Muse, 节点A, 节点B
```

想自动测速选节点，用下面这行代替上面那行：

```
url-test=Muse, 节点A, 节点B, url=http://www.gstatic.com/generate_204, interval=600, tolerance=100, timeout=5
```

### 2. 添加远程过滤器

在配置文件的 `[filter_remote]` 里加这一行：

```
https://raw.githubusercontent.com/sngxpro3/museremoteforqx/main/Muse.list, tag=Muse, force-policy=Muse, update-interval=86400, enabled=true
```

也可以在 QX 里操作：设置 → 过滤器 → 添加远程过滤器，粘贴上面这个链接，策略偏好选 `Muse`。

### 3. 保存，QX 会自动拉取规则

每天自动更新一次（update-interval=86400），也可以在过滤器页面手动刷新。

## 完整最小配置示例

```
[policy]
static=Muse, 节点A, 节点B
static=Proxy, 节点A, 节点B

[filter_remote]
https://raw.githubusercontent.com/sngxpro3/museremoteforqx/main/Muse.list, tag=Muse, force-policy=Muse, update-interval=86400, enabled=true

[filter_local]
geoip, cn, direct
final, Proxy
```

## 注意

- 你原来的 4 个 AWG 节点是 WireGuard，Quantumult X 不支持，不能放进 Muse 组。请用 ss / vmess / trojan / vless 等 QX 支持的节点。
- 不想单独建 Muse 组：把上面链接里的 `force-policy=Muse` 改成 `force-policy=proxy`，Muse 流量就走你的通用代理组。
