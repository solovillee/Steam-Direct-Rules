# Steam-Direct-Rules

Steam 游戏下载直连规则。只直连下载 CDN，商店、社区和登录域名不在此规则内，继续按客户端原有规则处理。

## 文件

- `steam-direct.yaml`：Mihomo / Sparkle 的 rule-provider 规则集（classical）。
- `steam-direct.list`：Loon / Surge 等客户端可用的远程规则列表，策略在客户端里选择 `DIRECT`。
- `sparkle-override.yaml`：Sparkle YAML 覆写示例，远程引用本仓库的 `steam-direct.yaml`。

## Sparkle 用法

在 Sparkle 的「覆写」中新建 YAML 覆写，内容使用 `sparkle-override.yaml`，再把该覆写关联到当前订阅。保持出站模式为「规则」。已开始的下载需要暂停后继续，旧连接不会自动切换。

远程规则集地址：

```text
https://raw.githubusercontent.com/solovillee/Steam-Direct-Rules/main/steam-direct.yaml
```

## Loon 用法

添加远程规则并把策略选为 `DIRECT`：

```text
https://raw.githubusercontent.com/solovillee/Steam-Direct-Rules/main/steam-direct.list
```

## 规则范围

```text
DOMAIN-SUFFIX,steamcontent.com
DOMAIN-SUFFIX,steamserver.net
```

不要把 `steampowered.com`、`steamcommunity.com` 加入直连，否则商店和社区也会直连。
