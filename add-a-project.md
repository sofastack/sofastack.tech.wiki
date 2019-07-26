本文是对如何新增一个 project 的指南。

假如我们现在要创建一个名为 sofa-new 的项目，首先在 `/content/zh/projects/` 目录下创建一个 `sofa-new` 目录。

然后在 `sofa-new` 目录下创建一个 `_index.md` 的索引文件，并在文件中输入以下配置：

```yaml
---
title: "项目名称"
description: "项目描述。"
github: "GitHub 地址"
level: "项目分类，目前支持的分类有：main、incubating、tool 和 ecosystem"
weight:  在项目列表中排列的优先级（数字）
icon: "图标位置（如 /img/icons/sofatracer.png）"
link: "https://www.sofastack.tech"
sidebar:
  - title: 'SOFANew 介绍'
    link: '目录'
---
```

注意：若配置了 `link` 则在项目列表页面上点击项目名称将直接跳转到外部链接。若官网中已上传了文档的话则不要配置 `link`。