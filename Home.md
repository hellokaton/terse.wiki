## 使用说明

1. 安装、启用主题

将下载的压缩包解压，放至你的主题文件夹下 `/usr/themes/Terse`

2. 安装插件

友链插件：[Links](https://github.com/biezhi/terse/releases/download/0.0.1/Links.zip)

3. 修改多说评论

在 `comments.php` 文件中修改 `{short_name:"blog-biezhi"}` 为你自己的

4. 显示音乐(可选项)

在 `header.php` 中的首页链接下方添加代码：

```php
<a<?php if($this->is('category', 'music')): ?> class="current"<?php endif; ?> href="<?php $this->options->siteUrl('/index.php/music'); ?>"><?php _e('音乐'); ?></a>
```

这里你的分类名称也要是 `music`

添加音乐：

例如：`What Are Words` 这首歌

在网易云音乐的 `http://music.163.com/#/outchain/2/1210496/` 页面复制html代码即可。

我这里有一个样本你只需要把歌曲id修改即可：

```html
<iframe frameborder="no" border="0" marginwidth="0" marginheight="0" width=510 height=190 src="https://music.163.com/outchain/player?type=2&id=2529311&auto=0&height=90"></iframe>
```
