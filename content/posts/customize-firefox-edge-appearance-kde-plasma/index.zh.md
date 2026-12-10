+++
title = "KDE Plasma 浏览器外观定制：Firefox 去圆角与 Edge 自定义主题"
slug = "customize-firefox-edge-appearance-kde-plasma-zh"
date = 2026-12-10T15:00:00+08:00
lastmod = 2026-12-10T15:00:00+08:00
description = "介绍如何在 KDE Plasma 下通过 GTK3 CSS 修改 Firefox 窗口圆角，以及使用 Edge Theme Studio 可视化生成并安装 Microsoft Edge 自定义主题。"
categories = ["Linux", "Desktop Customization"]
tags = ["KDE Plasma", "Firefox", "Microsoft Edge", "GTK3", "Python", "浏览器主题"]
draft = false

toc = true

image = "cover.png"
image_alt = "Customizing Firefox and Microsoft Edge browser appearance on KDE Plasma with GTK CSS and Edge Theme Studio"
+++

在 Linux 桌面环境中定制浏览器外观，有时候并不像修改一个简单的设置那么容易。

特别是在 KDE Plasma 桌面下，Firefox 和 Microsoft Edge 使用了不同的界面渲染机制，因此可能出现窗口圆角不一致、主题设置无法保存，以及重启浏览器后外观恢复默认等问题。

本文记录了两个实际遇到的问题及解决方案：

- 通过 GTK3 CSS 去掉 Firefox 额外的窗口圆角。
- 使用 Python 开发一个可视化工具 Edge Theme Studio，为 Microsoft Edge 生成可以持久使用的自定义主题。

## 1. 解决 KDE Plasma 下 Firefox 窗口圆角问题

在 KDE Plasma 桌面环境中，Firefox 的窗口顶部圆角可能明显大于 Microsoft Edge 和 Google Chrome。

尤其是在隐藏系统标题栏、使用客户端窗口装饰（CSD）的情况下，这种差异会更加明显。

### 1.1 关闭 KDE 窗口底部圆角

首先打开：

**系统设置 → 颜色与主题 → 窗口装饰**

编辑当前使用的窗口装饰主题，找到：

`对无边框窗口的底部边角使用圆角`

取消勾选并应用。

另外，也可以检查 Firefox 自身的配置：

1. 打开 `about:config`。
2. 搜索 `widget.gtk.rounded-bottom-corners.enabled`。
3. 如果存在，将其设置为 `false`。
4. 重启 Firefox。

这样可以处理底部圆角，但顶部两侧的圆角可能依然存在。

### 1.2 通过 GTK3 CSS 去掉 Firefox 顶部圆角

Firefox 在 Linux 下使用 GTK3 处理部分窗口界面，而 GTK 主题可能会为客户端窗口装饰添加额外的圆角。

如果直接修改全局 GTK 样式，可能会影响 GIMP、Inkscape、FileZilla 等其他 GTK 应用。

因此，可以使用 Firefox 专属的 `#MozillaGtkWidget` 选择器进行限制。

首先创建 GTK3 配置目录：

```bash
mkdir -p ~/.config/gtk-3.0
```

编辑配置文件：

```bash
nano ~/.config/gtk-3.0/gtk.css
```

添加以下内容：

```css
#MozillaGtkWidget decoration,
#MozillaGtkWidget window.csd,
#MozillaGtkWidget headerbar,
#MozillaGtkWidget .titlebar {
    border-radius: 0px;
    border-top-left-radius: 0px;
    border-top-right-radius: 0px;
}
```

这里使用 `#MozillaGtkWidget` 限定样式作用范围，避免直接修改其他 GTK3 软件的窗口装饰。

**注意：** GTK CSS 不支持浏览器 CSS 中相同的 `!important` 写法，因此不要添加 `!important`，否则可能导致规则无法正常解析。

保存后，彻底关闭 Firefox 并重新打开。

Firefox 顶部额外的圆角就可以通过这组规则进行调整。

如果没有生效，可以通过 `about:support` 检查 Firefox 的版本以及当前使用的是 Wayland 还是 XWayland。不同版本和运行模式可能存在差异。

## 2. 解决 Microsoft Edge 自定义主题无法保存的问题

另一个问题出现在 Microsoft Edge 上。

我发现，在浏览器外观设置中选择颜色主题后，当前窗口可以正常显示预览效果，但关闭浏览器重新打开后，主题又恢复成了默认外观。

当时的环境：

- Ubuntu 26.04
- KDE Plasma 6
- Wayland
- Microsoft Edge 158.0.4370.61

Edge 的外观设置位于：

`edge://settings/appearance`

但通过页面选择的颜色并没有稳定地保留下来。

### 2.1 检查 Edge 主题配置

Linux 下 Edge 默认配置目录通常为：

```text
~/.config/microsoft-edge/Default/
```

其中保存浏览器设置的文件是：

```text
Preferences
```

可以通过 Python 检查主题相关配置：

```python
import json
from pathlib import Path

preferences = Path.home() / ".config/microsoft-edge/Default/Preferences"

with preferences.open(encoding="utf-8") as f:
    data = json.load(f)

print("extensions.theme:", data.get("extensions", {}).get("theme"))
print("browser.theme:", data.get("browser", {}).get("theme"))
```

当时得到的结果是：

```text
extensions.theme: {'id': '', 'system_theme': 0}
browser.theme: {'color_scheme2': 1}
```

这说明浏览器配置中并没有记录一个已激活的主题扩展 ID。

接下来检查 Edge 扩展目录：

```bash
ls -la ~/.config/microsoft-edge/Default/Extensions/
```

通过读取每个扩展目录中的 `manifest.json`，可以确认扩展的真实类型。

最终发现，当时新下载的扩展实际上是一个新标签页扩展，并不是浏览器主题扩展。

这也让我意识到，需要区分普通扩展和专门用于修改浏览器外观的主题扩展。

### 2.2 使用本地 manifest.json 创建主题

Chromium 系浏览器支持通过主题扩展自定义浏览器界面颜色。

主题扩展使用 `manifest.json` 描述配色，不需要编写后台脚本。

例如：

```json
{
  "manifest_version": 3,
  "name": "My Custom Theme",
  "version": "1.0",
  "theme": {
    "colors": {
      "frame": [219, 234, 254],
      "frame_inactive": [226, 232, 240],
      "toolbar": [248, 250, 252],
      "tab_text": [30, 41, 59],
      "tab_background_text": [51, 65, 85],
      "bookmark_text": [30, 41, 59],
      "ntp_background": [248, 250, 252]
    }
  }
}
```

其中颜色使用 RGB 数组表示。

几个常用字段：

| 字段 | 作用 |
|---|---|
| `frame` | 浏览器窗口顶部及标签栏背景 |
| `frame_inactive` | 非活动窗口背景 |
| `toolbar` | 工具栏背景 |
| `tab_text` | 当前标签文字 |
| `tab_background_text` | 后台标签文字 |
| `bookmark_text` | 书签文字 |
| `ntp_background` | 新标签页背景 |

这种方式可以绕过外观页面中无法稳定保存自定义颜色的问题，直接生成本地主题包。

不过，如果每次修改颜色都需要手动编辑 JSON 和转换 RGB 数值，使用起来并不方便。

因此，我决定把这个过程做成一个可视化工具。

## 3. Edge Theme Studio：可视化浏览器主题生成器

项目地址：

[https://github.com/durban89/edge-theme-studio](https://github.com/durban89/edge-theme-studio)

**Edge Theme Studio** 是一个使用 Python 编写的轻量级本地主题生成工具，可以通过网页界面选择浏览器颜色，并自动生成主题所需的 `manifest.json`。

它的主要目标是简化浏览器主题创建过程，不再需要手动编辑 JSON 文件。

### 3.1 主要功能

目前项目提供以下功能：

- 实时预览：修改颜色时，可以实时查看模拟浏览器的外观。
- 预设配色：内置多套常用配色方案。
- 自定义颜色：可以分别调整浏览器不同界面的颜色。
- 自定义名称：为生成的主题设置名称。
- 自动生成配置：自动创建符合 Chromium 主题格式的 `manifest.json`。
- 本地运行：配置和主题文件均在本地处理。
- 零外部依赖：仅使用 Python 标准库，不需要额外安装第三方 Python 包。

目前内置的预设包括：

- Soft Blue：柔和浅蓝
- Mint Green：薄荷绿
- Warm Sand：暖调米黄
- Lavender：淡雅浅紫
- Nord Dark：Nord 深色
- Slate Dark：石板深色

### 3.2 下载并运行

首先克隆 GitHub 仓库：

```bash
git clone https://github.com/durban89/edge-theme-studio.git

cd edge-theme-studio
```

运行程序：

```bash
python3 edge_theme_studio.py
```

建议使用 Python 3.7 或更新版本。

程序启动后，会运行一个本地 HTTP 服务，并自动打开浏览器访问工具界面。

默认访问地址：

```text
http://127.0.0.1:18765
```

也可以通过命令行自定义端口和输出目录：

```bash
python3 edge_theme_studio.py \
  --port 8080 \
  --dir ~/my-custom-theme \
  --no-browser
```

其中：

- `--port`：指定本地服务端口。
- `--dir`：指定主题文件的输出目录。
- `--no-browser`：启动服务后不自动打开浏览器。

### 3.3 选择并自定义主题颜色

打开页面后，可以看到预设配色和独立的颜色选择器。

可以直接选择预设方案，也可以根据自己的喜好修改每个颜色。

修改颜色时，页面中的浏览器模拟预览会同步更新，可以直观地看到不同颜色组合的效果。

确认配色后，点击：

**Generate & Write manifest.json**

程序就会自动在目标目录生成主题配置文件。

### 3.4 在 Edge 中安装生成的主题

生成主题文件后，还需要将它加载到 Microsoft Edge 中。

具体步骤：

1. 打开 `edge://extensions`。
2. 开启开发人员模式。
3. 点击页面上的「加载解压缩的扩展」。
4. 选择 Edge Theme Studio 页面显示的目标目录。

加载成功后，浏览器就会应用生成的主题颜色。

**注意：** 第一次使用需要手动加载主题。之后修改配色并重新生成 `manifest.json`，需要通过扩展管理页面重新加载主题才能应用新的颜色。

另外，不要删除或移动生成的主题目录，因为 Edge 会引用本地主题文件。

## 4. 为什么开发这个项目？

最初遇到的问题其实很简单：

- Firefox 在 KDE Plasma 下的顶部圆角比 Edge 更明显。
- Edge 外观设置中的自定义颜色无法稳定保存，重启后恢复默认。

但在排查过程中，我发现浏览器外观涉及多个不同的技术层：

- GTK 样式和客户端窗口装饰。
- KDE Plasma 窗口装饰。
- 浏览器自身的外观配置。
- Chromium 主题扩展及其 Manifest 配置。

与其每次手动修改 JSON、转换 RGB 数值，不如将整个过程做成一个独立的小工具。

因此，Edge Theme Studio 就这样诞生了。

它通过可视化界面、预设配色、实时预览和自动生成配置文件，让创建浏览器主题变得简单得多。

## 5. 总结

Linux 桌面环境中的浏览器定制，有时候需要同时理解桌面环境和应用程序自身的实现机制。

对于 Firefox，可以通过 GTK3 CSS 调整窗口装饰，同时尽量避免影响其他 GTK 应用。

对于 Microsoft Edge，则可以通过本地主题扩展生成自定义配色，并在浏览器重启后继续使用。

如果你也遇到了类似的浏览器主题定制问题，可以尝试我开发的开源项目：

[Edge Theme Studio](https://github.com/durban89/edge-theme-studio)

这是一个轻量级、无需额外 Python 依赖的本地工具，欢迎使用和参与改进。