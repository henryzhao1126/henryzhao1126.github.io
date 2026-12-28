# 赵信涵 · 个人网站与简历

[个人网站](https://henryzhao1126.github.io/) · [在线简历](https://henryzhao1126.github.io/cv/)

## 在 GitHub 网页上更新

| 想更新的内容 | 打开的文件 |
| --- | --- |
| 首页介绍、研究兴趣 | [`_pages/about.md`](_pages/about.md) |
| 硕士计划（首页和简历共用） | [`_data/graduate_study.yml`](_data/graduate_study.yml) |
| 其他教育经历、项目、技能 | [`_pages/cv.md`](_pages/cv.md) |
| 头像、侧栏简介、GitHub 账号 | [`_config.yml`](_config.yml) 的 `author` 部分 |
| 顶部菜单 | [`_data/navigation.yml`](_data/navigation.yml) |

1. 打开要改的文件，点右上角的铅笔。页面最上方两个 `---` 之间是 Jekyll 配置，正文从第二个 `---` 后开始。
2. 编辑正文，用 **Preview** 看 Markdown。点 **Commit changes**，选择新建分支并提交，再打开 Pull Request。
3. 在 Pull Request 的 **Files changed** 核对内容。合并到 `master` 后，到 **Actions** 查看 Pages 发布进度。仓库的 **Settings → Pages** 可查看发布来源。按分支发布时，应选 `master` 和 `/ (root)`。
4. 发布完成后打开首页及 `/cv/`。要存简历 PDF，打开简历并按 `⌘P`（Mac）或 `Ctrl+P`（Windows），在打印窗口选择 **存储为 PDF**，需要时关闭浏览器页眉和页脚。

简历正文维护在 `_pages/cv.md`，硕士计划从 `_data/graduate_study.yml` 读取。旧版 `/resume`、`/cv-json/` 和 `/resume-json` 会跳转到 `/cv/`。本仓库和网站均可公开访问，提交前请检查公开内容。

## 在本地预览

安装 Ruby 3.3 和 Bundler，在仓库根目录运行：

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

打开 [本地预览](http://127.0.0.1:4000/)。改动 `_config.yml` 后重启预览。

网站基于 [Academic Pages](https://github.com/academicpages/academicpages.github.io)，使用 MIT 许可证，详见 [LICENSE](LICENSE)。
