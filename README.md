# 东阳贝特企业官网

这是一个基于现有公司资料整理的静态官网版本，适合直接部署到云平台或企业服务器，用作公司简介、产品介绍与搜索引擎收录入口。

## 已完成内容

- 首页公司简介、核心产品、资质荣誉、服务行业与合作咨询版块
- 独立产品页：皮带输送机、螺旋输送机、工业密封与橡胶件
- 独立页面：联系我们、隐私政策、404 页面
- 微信客户轻量版页面：`wechat.html`
- 基础 SEO：页面标题、描述、关键词、`robots.txt`、`sitemap.xml`
- 移动端适配与基础导航交互
- 使用现有 PPT 中的真实产品图片作为页面素材
- 已补充企业电话、邮箱、微信与详细地址

## 本地预览

在项目目录执行：

```bash
python3 -m http.server 8000
```

然后在浏览器打开 `http://localhost:8000`。

也可以直接双击运行 [start-local-server.command](/Users/887zhe/Documents/日照市东阳贝特机械技术有限公司/start-local-server.command)，
然后访问 `http://127.0.0.1:8000`。

## Render 发布

本项目已包含 [render.yaml](/Users/887zhe/Documents/日照市东阳贝特机械技术有限公司/render.yaml)，
适合直接作为 Render Static Site 的发布源。

- 服务类型：Static Site
- 发布目录：仓库根目录
- 微信分享页：`/wechat.html`
- 完整官网入口：`/index.html`

如果后续绑定正式域名，需要同步更新：

- `robots.txt`
- `sitemap.xml`

## 上线前建议补充

1. 将 `sitemap.xml` 和 `robots.txt` 中的 `https://www.example.com` 替换成正式域名
2. 将首页中的联系方式保持为最新版本，如电话、邮箱、微信与公司地址
3. 如希望在百度更容易收录，正式上线时优先使用已备案域名，并提交到百度搜索资源平台
4. 如希望在 Google / Bing 收录更快，可分别提交 `sitemap.xml`
5. 可以继续补充证书图片、客户案例、车间照片与更多产品型号参数页
