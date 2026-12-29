# 赵信涵 · 个人网站与简历

[英文首页](https://henryzhao1126.github.io/) · [中文首页](https://henryzhao1126.github.io/zh/) · [英文简历](https://henryzhao1126.github.io/cv/) · [中文简历](https://henryzhao1126.github.io/zh/cv/)

## 更新内容

| 内容 | 文件 |
| --- | --- |
| 双语介绍、教育经历、科研与课程项目、荣誉、社会实践、技能 | [`_data/profile.yml`](_data/profile.yml) |
| 两种语言的硕士计划、学科代码与年份 | [`_data/graduate_study.yml`](_data/graduate_study.yml) |
| 头像和 GitHub 账号 | [`_config.yml`](_config.yml) 的 `author` |
| 页面标题、搜索摘要、网址和旧地址跳转 | [英文首页](_pages/about.md)、[中文首页](_pages/zh.md)、[英文简历](_pages/cv.md)、[中文简历](_pages/cv-zh.md) |
| 四页共用模板与导航 | [`_layouts/profile.html`](_layouts/profile.html) |
| 屏幕和打印样式 | [网页样式](assets/css/profile.css)、[打印样式](assets/css/cv-print.css) |

首页文案按 `en` 和 `zh` 分组。简历每项都要填写 `en` 和 `zh`，两种语言共用同一日期和排列顺序。年份、日期和学科代码用引号括起来。文字包含英文冒号和空格时，请用引号包住整段。发布前核对两种语言，避免提交私人信息或带有定位数据的照片。

## 发布和打印

在 GitHub 上编辑后可新建分支并发起 Pull Request。在 **Files changed** 中核对改动，合并到 `master` 后查看 **Actions** 中的构建与部署结果。仓库的 **Settings → Pages** 可查看发布来源。

打开任一简历页，点击打印按钮或按 `⌘P`（Mac）或 `Ctrl+P`（Windows），选择 A4、保存为 PDF，并关闭浏览器页眉和页脚。旧地址 `/resume`、`/cv-json/` 和 `/resume-json` 仍跳到英文简历。

## 在本地预览

安装 Ruby 3.3 和 Bundler，在仓库根目录运行：

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

打开 [本地预览](http://127.0.0.1:4000/)。改动 `_config.yml` 后重启预览。

网站基于 [Academic Pages](https://github.com/academicpages/academicpages.github.io)，使用 MIT 许可证，详见 [LICENSE](LICENSE)。
