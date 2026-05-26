# Wechat Draft Proxy - 微信公众号草稿箱工具（代理版）

通过固定 IP 的代理服务器中转微信 API 调用，客户端不需要加入微信 IP 白名单。

## 架构

```
Claude 客户端（任意 IP）
    ↓ POST /api/draft（API Key 鉴权）
代理服务器（固定 IP，已加入微信白名单）
    ↓ 调用微信 API
微信服务器
```

## 客户端配置

只需两个环境变量，无需微信凭据：

```bash
export WECHAT_PROXY_URL="https://your-proxy-server.com"
export WECHAT_PROXY_API_KEY="your_api_key"
```

## 使用方式

### 发布已排版的 HTML

```bash
python3 ~/.claude/skills/wechat-draft-proxy/scripts/create_draft.py \
  --title "文章标题" \
  --file styled_article.html \
  --html
```

### 带封面图（本地文件）

```bash
python3 ~/.claude/skills/wechat-draft-proxy/scripts/create_draft.py \
  --title "文章标题" \
  --file styled_article.html \
  --html \
  --cover-path cover.jpg
```

### 带封面图（URL）

```bash
python3 ~/.claude/skills/wechat-draft-proxy/scripts/create_draft.py \
  --title "文章标题" \
  --file styled_article.html \
  --html \
  --cover-url "https://example.com/cover.jpg"
```

### 推荐工作流（配合 wechat-styler）

```bash
# 第一步：排版
python3 ~/.claude/skills/wechat-styler/scripts/style_html.py \
  --file article.md --theme sspai --output styled.html

# 第二步：发布（自动提取 <body> 内容）
python3 ~/.claude/skills/wechat-draft-proxy/scripts/create_draft.py \
  --title "文章标题" \
  --file styled.html \
  --html
```

## 参数说明

| 参数 | 必填 | 说明 |
|------|------|------|
| `--server` | 是 | 代理服务器地址（或 `WECHAT_PROXY_URL` 环境变量） |
| `--api-key` | 是 | API Key（或 `WECHAT_PROXY_API_KEY` 环境变量） |
| `--title` | 是 | 文章标题 |
| `--file` | 是* | 文章文件路径（与 `--content` 二选一） |
| `--content` | 是* | 直接传入文章内容字符串 |
| `--html` | 否 | 内容已是 HTML，跳过 Markdown 转换 |
| `--cover-path` | 否 | 封面图本地路径 |
| `--cover-url` | 否 | 封面图远程 URL |
| `--content-source-url` | 否 | 原文链接 |

## 服务端部署

服务端代码位于 `/workspace/wechat-proxy-server/`，参见其 README。
