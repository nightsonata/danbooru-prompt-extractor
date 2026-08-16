# Danbooru Prompt Extractor

一个用于 [Danbooru](https://danbooru.donmai.us/) 的图片标签提取器脚本。

## 功能

- 🏷️ 提取帖子的所有标签（通用、画师、版权、角色、元）
- 📋 一键复制单个标签或全部标签
- 🎨 移动端友好的浮动面板，可拖拽位置
- 📱 支持 Android Via 浏览器及任何用户脚本管理器

## 安装

### 方式一：GreasyFork（推荐）

1. 访问 https://greasyfork.org/zh-CN/scripts
2. 搜索 "Danbooru Prompt Extractor"
3. 点击「安装」按钮

### 方式二：直接链接

将以下 URL 添加到你的脚本管理器（Tampermonkey/Violentmonkey/Via内置）：

```
https://raw.githubusercontent.com/YOUR_USERNAME/danbooru-prompt-extractor/main/danboori_extractor.js
```

### 支持的平台

| 浏览器/App | 脚本管理器 |
|-----------|-----------|
| Android Via | Via 内置油猴管理器 |
| Chrome/Firefox/Edge | Tampermonkey / Violentmonkey |
| Safari | GreaseKit / Tampermonkey Mobile |

## 使用方法

1. 打开任意 Danbooru 帖子页面
2. 点击右下角紫色浮动按钮 🏷️
3. 查看标签列表，点击单个标签可复制
4. 拖动按钮可移动面板位置
5. 点击「📋 复制」复制全部标签

## 技术栈

- 纯 JavaScript (UserScript)
- 无需依赖
- 支持 JSON API + DOM 回退方案

## 版本历史

- v1.0.7 - 修复拖动漂移问题，面板可滚动
- v1.0.6 - 双事件锁，面板方向自适应
- v1.0.5 - 初始版本

## License

MIT License - 自由使用和修改

## 贡献

欢迎提交 Issue 和 Pull Request！