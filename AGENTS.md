# 项目约定（给后续维护者 / AI 助手）

本文件记录本仓库的运行与部署约定，改动前请先阅读。

## 仓库与线上

- 仓库：`https://github.com/vanneswong/smart-doc-scanner-website`（public）
- 公网站点：`https://smartscanner.zynotes.cn/`
- 在线应用（另一域）：`https://scanner.zynotes.cn/`

## ⚠️ 部署方式：公网服务器需要手动更新

**重要**：公网站点由**另一台服务器**（Ubuntu + `nginx/1.18.0`）提供，与本机不是同一份文件。

- 本机（开发机）nginx 版本 `1.26.3`，站点配置 `/etc/nginx/sites-available/smart-doc-scanner-website`，
  监听 **10032**，root 指向 `/srv/Projects/smart-doc-scanner-website`，仅用于本地预览。
- 公网服务器**不会自动同步本仓库**：没有 CI、没有 webhook、没有定时 `git pull`、也没有 syncthing 同步。
- 因此 `git push` 之后，线上依然是旧版本，**需要由站点所有者手动把文件更新到公网服务器**（再由其 nginx 提供访问）。

### 修改后的标准流程

1. 本地改文件，`http://127.0.0.1:10032/<page>` 预览确认；
2. `git commit` + `git push origin main`（必要时打 tag，如站点版本 `v0.4.x`）；
3. 通知所有者手动部署到公网服务器；
4. 部署后做「线上一致性校验」（见下），确认线上内容 = 仓库内容；
5. 需要时用 `./scripts/indexnow.sh` 提交索引，加速 Bing / Yandex 重新抓取。

### 线上一致性校验

```bash
# 逐文件对比线上与仓库（SAME 表示一致）
for f in index.html features.html pipeline.html deploy.html api.html notes.html news.html \
         style.css app.js sitemap.xml robots.txt llms.txt articles/mobile-doc-to-scanner.html; do
  a=$(curl -s "https://smartscanner.zynotes.cn/$f" | md5sum | cut -d' ' -f1)
  b=$(md5sum "$f" | cut -d' ' -f1)
  printf "%-40s %s\n" "$f" "$([ "$a" = "$b" ] && echo SAME || echo DIFF)"
done
```

> 注意：若刚好在部署过程中检查，可能出现短暂 DIFF，稍后重试即可。

## 不要改动的文件

以下文件是搜索引擎 / IndexNow 的验证文件，**内容与文件名都不能修改，也不要删除**：

| 文件 | 用途 |
| --- | --- |
| `BingSiteAuth.xml` | Bing 站长验证 |
| `baidu_verify_codeva-aqKh5za3Bz.html` | 百度站长验证 |
| `googlebcdc810726f36f88.html` | Google 站长验证 |
| `42d1883b2d654e86a37a660bbf8964bc.txt` | IndexNow 密钥（文件名即密钥，内容同名） |

## 页面结构

| 文件 | 内容 |
| --- | --- |
| `index.html` | 首页（Hero、能力速览、技术栈） |
| `features.html` | 17 项核心功能 + 纸张尺寸表 |
| `pipeline.html` | 处理管线、两层估计去阴影、白底扫描原理、技术栈 |
| `deploy.html` | Docker / Compose 部署、环境变量、在线部署横幅 |
| `api.html` | HTTP API 端点 |
| `notes.html` | 说明与限制 |
| `news.html` | 新闻 / 文章列表（头条卡片 + 延伸阅读） |
| `articles/<slug>.html` | 文章页（由 `articles/src/<slug>.md` 生成） |
| `404.html` | 自定义 404（`noindex`） |

导航与页脚导航顺序：首页 · 功能 · 处理管线 · 部署 · API · 说明 · **新闻**。

## SEO 约定

- 每个页面必须有独立 `title`、`meta description`、`canonical`；
- `meta description` 长度控制在 **150–160 字**（Bing 站长建议，过短会被报告）；
- `og:description`、`twitter:description`、JSON-LD `description` 与 `meta description` **保持完全一致**；
- 结构化数据：首页 `WebSite` + `SoftwareApplication`，子页 `WebPage` + `BreadcrumbList`，
  新闻列表 `CollectionPage` + `ItemList`，文章 `Article` + `BreadcrumbList`；
- 站点地图 `sitemap.xml` 与 `llms.txt` 在新增页面时同步更新，并更新 `lastmod`。

## 文章写作与生成

```bash
# 1. 写 Markdown（含 front matter）到 articles/src/<slug>.md，配图放 articles/images/
# 2. 生成站点风格文章页
python3 scripts/build_article.py
# 3. news.html 复制一个 <article class="news-feature"> 区块
# 4. sitemap.xml、llms.txt 各加一条
# 5. ./scripts/indexnow.sh 提交索引
```

文章页模板已内置：全站导航/页脚、文章 hero、右侧粘性目录、阅读进度条、配图题注、相关阅读、百度统计。

## 统计与脚本

- 全站页面（含生成的文章页模板）均已注入百度统计 `hm.js?dd2719ba4c3975b36cbf6042f6fdc3d3`（位于 `</body>` 前）。
- `scripts/indexnow.sh`：IndexNow 批量/单条提交，详见 `scripts/README.md`。
- `scripts/build_article.py`：Markdown → 文章页。
