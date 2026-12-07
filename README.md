<p align="center">
  <img src="assets/jeekcms-banner.svg" alt="JeekCMS · PHP + MySQL 内容管理系统" width="100%">
</p>

<p align="center">
  <strong>内容管理 · 自定义模型 · HTML 标签模板 · 多站点</strong>
</p>

<p align="center">
  <a href="https://jeekcms.cn">官方网站</a> ·
  <a href="https://jeekcms.cn/download/">下载安装包</a> ·
  <a href="https://jeekcms.cn/docs/">操作手册</a> ·
  <a href="https://jeekcms.cn/docs/template-tags/">模板标签</a>
</p>

# JeekCMS

JeekCMS 是一套基于 **PHP + MySQL** 的内容管理系统，适合搭建企业官网、产品展示站、资讯站和内容型网站。

编辑人员通过后台管理栏目、文章、产品、附件与互动信息；开发者使用 **JeekTemplate HTML 标签模板**制作前台，并通过自定义模型、字段、标签和过滤器扩展网站。

本仓库用于项目介绍与界面展示，CMS 安装包和在线手册由 [JeekCMS 官网](https://jeekcms.cn) 提供。当前提供开发预览版。

## 前台预览

以下为 JeekCMS 默认内容主题的实际运行界面，可通过 HTML 标签模板替换为自己的页面设计。

### 网站首页

栏目导航、焦点文章、内容列表与搜索，内容由后台发布并通过 JeekTemplate 输出。

![JeekCMS 前台首页：栏目导航、焦点文章与内容展示](assets/jeekcms-frontend-home-8e0fb5fe4116.jpg)

### 文章详情

展示文章标题、摘要、发布信息、封面与正文，并提供读者评论入口。

![JeekCMS 前台文章详情](assets/jeekcms-frontend-article-0554a752e693.jpg)

## 后台预览

### 内容管理

搜索、栏目和状态筛选、草稿与发布、批量处理、回收站集中在内容工作区。

![JeekCMS 内容管理后台：文章列表、筛选与批量操作](assets/jeekcms-content-9962564179f5.jpg)

### 栏目管理

管理网站栏目结构，为栏目绑定内容模型与模板，组织文章、产品和单页。

![JeekCMS 栏目管理后台](assets/jeekcms-categories-cbb44c01e508.jpg)

### 缓存管理

查看缓存数量、占用空间和过期情况，按首页、列表、详情、配置、栏目数据及模板编译分别清理。

![JeekCMS 缓存管理后台：分类清理与统计](assets/jeekcms-cache-d8393afa6d4b.jpg)

## 功能一览

| 模块 | 功能 |
| --- | --- |
| 内容与栏目 | 多级栏目、列表/单页/外链、草稿、发布、审核、预约发布、置顶、推荐、批量操作、回收站 |
| 模型与字段 | 自定义内容模型、13 种字段类型、字段校验、栏目绑定模型、模型 JSON 导入导出 |
| 附件与图片 | 附件库、图片/文件上传、图集、缩放、水印、附件引用保护 |
| 模板与套版 | JeekTemplate HTML 文件主题、布局与公共组件、循环、条件、过滤器、自定义标签扩展 |
| 运营内容 | 推荐位、内容标签、自定义内容块、广告素材、友情链接 |
| 表单与互动 | 自定义表单、留言、评论、审核、回复、提交记录与 CSV 导出 |
| 会员体系 | 注册登录、会员资料与扩展字段、会员组、积分、阅读权限、邮件激活与密码找回 |
| 管理权限 | 管理员、角色、模块权限、栏目范围授权、操作日志 |
| 多站点 | 站点切换、域名绑定、每站独立数据库及内容/配置/缓存 |
| 缓存管理 | 页面与数据缓存、模板编译缓存、分类清理、过期清理、缓存统计 |
| 网站设置 | 站点信息、公司信息、SEO 标题/关键词/描述、搜索、标签页、XML Sitemap |
| 系统维护 | 数据备份与恢复、表优化、SMTP 设置、验证码、登录及提交频率控制 |

后台采用 **Bootstrap** 组件，支持侧栏折叠、移动端抽屉导航和表格横向滚动。

## 使用 HTML 制作网站模板

先编写网站的 HTML、CSS 和 JavaScript，再使用 JeekTemplate 标签输出 CMS 内容。例如，在首页显示最新文章：

```html
<section class="news-list">
  {jeek:articles limit=6 as=post}
    <article>
      <h2><a href="{post.url}">{post.title}</a></h2>
      <time>{post.published_at|date:'Y-m-d'}</time>
      <p>{post.excerpt|truncate:80:'…'}</p>
    </article>
  {/jeek:articles}
</section>
```

模板支持导航、文章、推荐位、广告、内容块、表单、评论和分页等输出。自定义标签和过滤器通过独立扩展文件注册，无需修改模板解析器。

详细说明：[模板制作](https://jeekcms.cn/docs/theming/) · [标签与扩展接口](https://jeekcms.cn/docs/template-tags/)

## 下载与安装

1. 在 [下载中心](https://jeekcms.cn/download/) 选择源码包或 Windows 便携包。
2. 源码包解压到服务器，网站运行目录指向项目的 `public` 目录；Windows 便携包可双击 `start.cmd` 启动。
3. 首次访问网站，按安装向导检查环境、填写 MySQL 连接信息并创建管理员。
4. 安装完成后进入 `/admin`，配置栏目、模型和模板，开始发布内容。

| 环境 | 要求 |
| --- | --- |
| PHP | 8.2 及以上 |
| PHP 扩展 | PDO MySQL、DOM、fileinfo、GD、OpenSSL |
| 数据库 | MySQL 5.7 及以上 |
| 网站运行目录 | `public` |

Windows 便携包包含 PHP 运行环境，MySQL 需另行准备。管理员账号由安装时创建。

完整步骤见 [安装手册](https://jeekcms.cn/docs/getting-started/)。

## 实现说明

- JeekTemplate 使用独立标签语法；PHPCMS、PbootCMS 的模板、插件和数据库文件需要适配后使用。可查看 [功能对照说明](https://jeekcms.cn/docs/comparison/)。
- 缓存采用全局版本失效和按需重新生成，并提供分类清理入口；当前自动失效并非按单篇文章精确增量更新。
- 多站点采用每站独立数据库。数据库备份为 JeekCMS 数据快照，附件文件需单独备份。
- 邮件激活、密码找回和邮件通知需要配置可用的 SMTP 服务。

## 在线文档

- [快速开始与安装](https://jeekcms.cn/docs/getting-started/)
- [后台操作手册](https://jeekcms.cn/docs/admin/)
- [模板制作与套版](https://jeekcms.cn/docs/theming/)
- [模板标签与扩展开发](https://jeekcms.cn/docs/template-tags/)
- [产品功能](https://jeekcms.cn/features/)

截图中的内容为演示数据；演示封面图片来源及摄影者见 [资源说明](ASSETS.md)。
