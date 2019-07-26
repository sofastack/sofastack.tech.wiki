单页指 `FAQ` 这样有单独路由的页面，下面以新增 `FAQ` 页面为例：


## 新增单页

在 `content/zh` 下新建 `faq/_index.md` 文档，文件夹的名字就是文档访问路径

多语言文档同样创建


## 编写内容

在新建文档中写入 `front matters` 和具体内容

```yaml
# front matters 示例
layout: singlepage
title: FAQ
```

- `layout` 需指定为 `singlepage`，告知 hugo 将其渲染为单页的样式
- `title` 决定浏览器 Tab 页的显示名称

## 添加到 `menu`

如果需要在 `menu` 中出现，则需要在 `config.toml` 中参照现有的 `menu` 选项添加新项

