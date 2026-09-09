# Danbooru Prompt Extractor

一个用于 [Danbooru](https://danbooru.donmai.us/) 的图片标签提取器脚本。

## 功能

- 🏷️ 提取帖子的所有标签（通用、画师、版权、角色、元）
- 📋 一键复制单个标签或全部标签
- 🎨 移动端友好的浮动面板，可拖拽位置
- 🗑️ 删除模式：一键进入删除模式，点击标签后的 × 删除指定标签
- 🧹 预设过滤：按规则一键删除审查/乱码类标签（NAI / Anima / 自定义三套规则）
- 🔍 搜索高亮：输入关键词实时搜索标签，自动高亮定位
- ⚙️ 设置面板：自定义悬浮球图标（支持 GIF 动图）、切换/编辑过滤规则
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

### 工具栏说明

| 按钮 | 功能 |
|------|------|
| 🔍 | 搜索标签并高亮定位 |
| 🧹 | 按当前规则过滤标签 |
| 🗑️ | 进入删除模式（标签后出现 ×） |
| ✓ | 确认删除并退出删除模式 |
| ⚙️ | 打开设置（图标库 + 过滤规则） |
| ✕ | 关闭面板（面板可能挡住悬浮球时用） |
| 🔄 | 刷新标签数据 |

### ⚙️ 设置面板

**图标更换**
- 点 ➕ 从相册/文件添加图片，自动压缩为 96×96 圆形图标
- GIF 动图原样保留动画（上限 3MB）
- 点缩略图切换悬浮球图标，点 × 删除，点 🏷 恢复默认
- 图标存储在 localStorage，刷新页面不丢失

**过滤规则**
- **NAI**（默认）：过滤马赛克/审查类，保留 `pubic_hair`
- **Anima**：NAI 基础上额外过滤 `commentary*`、`*commentary`、`translated*`、`speech_bubble`、`text*` 等易致文字乱码的词
- **自定义**：可自由增删过滤词（初始复制 Anima 词表）
- 切换规则后点 🧹 生效

**通配符语法**（自定义词表同样支持）

| 写法 | 匹配方式 | 示例 |
|------|---------|------|
| `mosaic` | 精确匹配 | 只删 `mosaic` |
| `commentary*` | 前缀匹配 | `commentary`、`commentary_request` |
| `*commentary` | 后缀匹配 | `korean_commentary`、`chinese_commentary` |
| `text*` | 前缀匹配 | `text`、`text_only`（不会误伤 `context`） |

## 技术栈

- 纯 JavaScript (UserScript)
- 无需依赖
- 支持 JSON API + DOM 回退方案

## 版本历史

- v1.1.1 - 过滤支持通配符（`commentary*` 前缀 / `*commentary` 后缀，可匹配 korean_commentary 等组合词）
- v1.1.0 - ⚙️设置面板：自选图标(GIF动图支持) + 过滤规则(NAI/Anima/自定义)，修复 pubic_hair 误过滤
- v1.0.8 - 新增删除模式、预设过滤、搜索高亮
- v1.0.7 - 修复拖动漂移问题，面板可滚动
- v1.0.6 - 双事件锁，面板方向自适应
- v1.0.5 - 初始版本

## License

MIT License - 自由使用和修改

## 贡献

欢迎提交 Issue 和 Pull Request！