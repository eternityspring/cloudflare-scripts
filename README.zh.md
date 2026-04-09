# cloudflare-scripts

个人 Cloudflare 工具脚本集合。

[English](./README.md)

## 目录

| 目录 | 说明 |
|------|------|
| [worker-proxy](./worker-proxy/) | Cloudflare Worker 代理，支持 CORS、token 鉴权、preset 预设 |

---

## worker-proxy

用 Cloudflare Worker 搭建私人爬虫代理，零成本，无需服务器，免费额度足够个人使用。

**特性：**
- 支持 GET / POST 两种调用方式
- 支持自定义请求头
- 支持 `platform` preset（内置 `wechat` 微信公众号场景）
- 支持 Bearer Token 鉴权（可选）
- 全局 CORS 放行

**调用示例：**

```
# 基本用法
GET https://proxy.yourdomain.com/?url=https://example.com

# 微信公众号文章
GET https://proxy.yourdomain.com/?url=https://mp.weixin.qq.com/s/xxxxxx&platform=wechat

# 带 token（query param）
GET https://proxy.yourdomain.com/?url=https://example.com&token=<your-token>

# 带 token（header）
Authorization: Bearer <your-token>
```

**环境变量：**

| 变量名 | 说明 |
|--------|------|
| `TOKEN` | 鉴权密钥，不配置则跳过校验，任何知道 URL 的人都可以使用该代理 |

**部署方式：**[Cloudflare Worker + 域名：零成本搭建私人爬虫代理池](https://mp.weixin.qq.com/s/)
