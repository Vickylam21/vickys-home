# VICKY‘S HOME

可漫游的三维个人主页，静态 HTML / CSS / JavaScript 网站。

## 发布到 GitHub Pages

1. 将本目录全部文件上传到仓库 `main` 分支，确保 `index.html` 位于仓库根目录。
2. 在仓库 Settings → Pages → Build and deployment 中，将 Source 设为 GitHub Actions。
3. 在 Actions 中运行 Deploy static HTML to GitHub Pages，或提交一次更新触发部署。
4. 部署完成后，Pages 页面会显示访问地址。

也可使用分支发布：Pages → Deploy from a branch → main → /(root)。`.nojekyll` 已提供。

## 本地查看

在此目录运行 `python3 -m http.server 8080`，访问 http://localhost:8080。页面使用 ES Modules，请通过 HTTP 服务查看。

## 编辑内容

- `index.html`：首页文案与页面结构。
- `config.js`：电视介绍、项目案例、图片地址与音乐配置。
- `profile.css`：电视介绍页的三色稚拙设计。
- `projects.css`：案例图文页。
- `assets/`：头像、项目图片及自托管字体。
- `vendor/three.module.js`：本地 Three.js。

不需要 npm 安装、Next.js 服务或构建步骤。字体已经通过 next/font 构建为本地静态资源；字体许可证位于 assets/fonts/licenses。音乐使用官方 Bandcamp 嵌入播放器，需要网络访问 Bandcamp。

官方发布文档：https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
