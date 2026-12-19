# tengshou

[tengshou.cn](https://tengshou.cn) 的官方站点，由 GitHub Pages 托管。

## 自定义域名 DNS 配置

在域名服务商处添加：

| 类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | zostcn.github.io |

> 域名生效后，仓库 Settings → Pages 中的 Custom domain 会自动校验通过并启用 HTTPS。
