## shortcode

hugo 的 shortcode 可以用于增强 markdown

[什么是 hugo shortcode？](https://gohugo.io/content-management/shortcodes/)

以下是一些本站点自定义的 shortcode

## video

#### 使用示例

```
### 视频示例 1
{{< video src="https://gw.alipayobjects.com/mdn/rms_91f3e6/afts/file/A*aLSCTI2VVX8AAAAAAAAAAABkARQnAQ" >}}

### 视频示例 2：自动播放
{{< video src="http://xxxxxx" autoplay="true" >}}
```

#### 参数

`src` 视频地址

`autoplay` 视频是否自动播放