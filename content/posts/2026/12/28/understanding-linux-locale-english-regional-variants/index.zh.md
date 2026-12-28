+++
title = "理解 Linux Locale：为什么英语有这么多地区变体？"
slug = "understanding-linux-locale-english-regional-variants"
date = 2026-12-28T17:42:00+08:00
lastmod = 2026-12-28T17:42:00+08:00
description = "了解 Linux Locale 的工作原理、英语地区变体的区别，以及 locale-gen 如何生成 UTF-8 语言环境。"
tags = ["Linux", "Locale", "Ubuntu", "系统管理", "UTF-8"]
categories = ["Linux"]

toc = true

image = "cover.png"
image_alt = "Understanding Linux Locale with regional English variants, UTF-8 encoding, and locale configuration displayed on a Linux terminal."

+++

# 理解 Linux Locale：为什么英语有这么多地区变体？

在 Linux 系统中生成 Locale 时，你可能会看到类似下面的输出：

```text
en_AG.UTF-8... done
en_AU.UTF-8... done
en_BW.UTF-8... done
en_CA.UTF-8... done
en_DK.UTF-8... done
en_GB.UTF-8... done
en_HK.UTF-8... done
en_IE.UTF-8... done
en_IN.UTF-8... done
en_NZ.UTF-8... done
en_SG.UTF-8... done
en_US.UTF-8... done
zh_CN.UTF-8... done
zh_SG.UTF-8... done
Generation complete.
```

乍一看，可能会觉得有些奇怪：为什么 Linux 需要生成这么多种英语 Locale？

英语不是一种语言吗？为什么还要区分美国英语、英国英语、加拿大英语、澳大利亚英语等？

这些 Locale 代码又分别代表什么？Linux 为什么不直接使用一种通用的英语环境？

下面我们从 Linux Locale 的基本概念开始了解。

## 1. 什么是 Linux Locale？

Locale 是 Linux 系统中的一组本地化配置，用于决定软件如何处理与语言和地区相关的信息。

它不仅仅控制应用程序显示什么语言，还会影响很多数据的格式化方式。

例如：

- 日期和时间格式
- 货币符号及其显示方式
- 数字格式
- 小数点和千位分隔符
- 字符编码
- 文本排序和比较规则
- 默认纸张尺寸

以日期格式为例，同样的日期，在不同 Locale 下可能显示为不同的形式：

```text
en_US.UTF-8: 12/28/2026
en_GB.UTF-8: 28/12/2026
```

两者表示的是同一天，只是遵循了不同国家和地区的日期书写习惯。

这也是 Linux 为同一种语言提供多个地区变体的原因。

## 2. 如何理解 Locale 命名规则？

Linux 中常见的 Locale 命名格式如下：

```text
language_TERRITORY.CHARSET
```

例如：

```text
en_US.UTF-8
```

每个部分都有明确的含义：

| 组成部分 | 含义 | 示例 |
|---|---|---|
| `en` | 语言代码 | English，英语 |
| `US` | 国家或地区代码 | United States，美国 |
| `UTF-8` | 字符编码 | UTF-8 编码 |

其中：

- 语言代码通常遵循 ISO 639 标准。
- 国家或地区代码通常遵循 ISO 3166 标准。
- UTF-8 是一种能够支持多种语言字符的编码方式。

一些常见的 Locale：

| Locale | 对应语言和地区 |
|---|---|
| `en_US.UTF-8` | 美国英语 |
| `en_GB.UTF-8` | 英国英语 |
| `en_CA.UTF-8` | 加拿大英语 |
| `en_AU.UTF-8` | 澳大利亚英语 |
| `en_IN.UTF-8` | 印度英语 |
| `en_SG.UTF-8` | 新加坡英语 |
| `zh_CN.UTF-8` | 中国简体中文 |
| `zh_SG.UTF-8` | 新加坡中文 |

其中 `.UTF-8` 表示该 Locale 使用 UTF-8 字符编码。

UTF-8 可以支持大量不同语言的字符，因此非常适合多语言系统环境。

## 3. 为什么英语有这么多地区变体？

虽然英语在世界各地广泛使用，但不同国家和地区有自己的数据格式和使用习惯。

这些差异不仅体现在语言拼写上，还体现在操作系统和应用程序处理数据的方式上。

### 3.1 日期和时间格式

日期格式是最容易观察到的区别之一。

例如：

| Locale | 日期格式 | 示例 |
|---|---|---|
| `en_US` | 月/日/年 | 12/28/2026 |
| `en_GB` | 日/月/年 | 28/12/2026 |
| `en_CA` | 地区格式存在差异 | 2026-12-28 |

如果应用程序使用了不合适的 Locale，就可能导致日期显示不符合用户习惯，甚至在处理用户输入时产生解析错误。

对于面向国际用户的应用程序来说，日期格式尤其需要注意。

### 3.2 货币格式

不同国家和地区使用不同的货币，货币符号以及显示格式也有所区别。

| Locale | 货币 |
|---|---|
| `en_US` | 美元（$） |
| `en_GB` | 英镑（£） |
| `en_CA` | 加拿大元（CA$） |
| `en_AU` | 澳大利亚元（A$） |
| `en_IN` | 印度卢比（₹） |
| `en_ZA` | 南非兰特（R） |

Locale 可以帮助应用程序确定合适的地区货币显示方式。

不过需要注意，不能仅仅根据 Locale 判断用户实际使用的货币。对于涉及金融数据的应用程序，应该单独管理货币类型和用户偏好。

### 3.3 数字格式

不同国家的数字格式也可能不同。

例如，印度使用一种独特的数字分组方式，与国际上常见的三位分组方式有所区别。

```text
国际数字格式：

1,000,000

印度数字格式：

10,00,000
```

此外，不同地区的小数点和千位分隔符也可能不同。

这意味着同一个数字，在不同 Locale 下可能呈现出完全不同的显示形式。

### 3.4 度量衡单位

不同地区对于度量衡单位也有不同的使用习惯。

例如：

- 美国：主要使用英里、华氏度和磅。
- 英国：英制和公制单位混合使用。
- 澳大利亚：主要使用公制单位。
- 加拿大：主要使用公制单位，同时保留部分英制使用习惯。

需要注意，Locale 可能提供地区相关的度量信息，但实际单位转换逻辑仍然应该由应用程序单独处理。

### 3.5 纸张尺寸

纸张尺寸也是地区差异的一部分。

| 地区 | 常见纸张尺寸 |
|---|---|
| 美国 | Letter |
| 英国 | A4 |
| 澳大利亚 | A4 |
| 德国 | A4 |

这类差异在文档生成、PDF 导出以及打印功能中比较常见。

## 4. 为什么还会有一些不太常见的英语 Locale？

在生成日志中，你可能还会看到下面这些代码：

```text
en_AG.UTF-8
en_BW.UTF-8
en_NG.UTF-8
en_ZM.UTF-8
en_ZW.UTF-8
```

它们分别代表不同国家或地区的英语环境：

| Locale | 国家或地区 |
|---|---|
| `en_AG` | 安提瓜和巴布达 |
| `en_BW` | 博茨瓦纳 |
| `en_NG` | 尼日利亚 |
| `en_ZM` | 赞比亚 |
| `en_ZW` | 津巴布韦 |
| `en_PH` | 菲律宾 |
| `en_IE` | 爱尔兰 |
| `en_IL` | 以色列 |

英语不仅在美国和英国使用，在很多其他国家也是官方语言或广泛使用的语言。

即使这些国家使用相同的语言，在日期、数字、货币等方面也可能有自己的地区规范。

因此，Linux 提供了不同地区的 Locale 定义，以便应用程序能够按照当地习惯处理和显示数据。

## 5. Linux 是如何生成 Locale 的？

Linux 并不会在所有情况下都生成系统支持的全部 Locale。

通常情况下，系统会通过配置文件决定需要生成哪些语言环境。

在 Ubuntu 和 Debian 系统中，常见的配置文件是：

```bash
/etc/locale.gen
```

可以通过下面的命令查看：

```bash
cat /etc/locale.gen
```

已经启用的配置通常类似这样：

```text
en_US.UTF-8 UTF-8
zh_CN.UTF-8 UTF-8
```

而被禁用的配置通常以 `#` 开头：

```text
# fr_FR.UTF-8 UTF-8
# ja_JP.UTF-8 UTF-8
```

一般情况下，`locale-gen` 只会生成配置文件中启用的 Locale。

手动生成配置中启用的语言环境：

```bash
sudo locale-gen
```

系统会将选中的 Locale 定义编译成应用程序可以使用的格式。

在很多 Ubuntu 和 Debian 系统中，生成后的 Locale 数据会存储在：

```text
/usr/lib/locale/locale-archive
```

这种机制可以避免不必要地生成和编译所有可能的语言环境。

## 6. 如何查看当前系统的 Locale？

如果想了解当前 Linux 系统正在使用什么 Locale，可以执行：

```bash
locale
```

示例输出：

```text
LANG=en_US.UTF-8
LC_CTYPE="en_US.UTF-8"
LC_TIME="en_US.UTF-8"
LC_MONETARY="en_US.UTF-8"
LC_NUMERIC="en_US.UTF-8"
LC_COLLATE="en_US.UTF-8"
```

其中比较重要的配置包括：

| 配置 | 作用 |
|---|---|
| `LANG` | 默认 Locale |
| `LC_CTYPE` | 字符分类和字符处理 |
| `LC_TIME` | 日期和时间格式 |
| `LC_MONETARY` | 货币格式 |
| `LC_NUMERIC` | 数字格式 |
| `LC_COLLATE` | 字符排序规则 |

如果想查看系统当前已经生成的所有 Locale，可以使用：

```bash
locale -a
```

示例输出：

```text
C
C.utf8
en_US.utf8
en_GB.utf8
zh_CN.utf8
```

需要注意，`locale -a` 的输出格式可能与 `/etc/locale.gen` 中的格式略有不同。

## 7. 如何修改系统默认 Locale？

如果想修改 Linux 系统默认使用的语言环境，可以使用：

```bash
sudo update-locale LANG=en_US.UTF-8
```

如果希望系统默认使用简体中文：

```bash
sudo update-locale LANG=zh_CN.UTF-8
```

也可以单独设置某些 Locale 分类：

```bash
sudo update-locale \
    LANG=en_US.UTF-8 \
    LC_TIME=en_GB.UTF-8
```

这意味着：

- 系统整体使用美国英语环境。
- 日期和时间使用英国地区的格式。

需要注意，目标 Locale 必须已经生成并且可用。

修改之后，部分应用程序或系统服务可能需要重新启动，或者重新登录，才能读取新的环境变量。

## 8. 对开发人员有什么帮助？

理解 Linux Locale，对于开发跨地区应用程序非常有帮助。

例如，在 PHP 项目中，Locale 可能影响日期、数字和货币等数据的格式化。

可以通过 PHP 查看当前 Locale：

```php
<?php

echo setlocale(LC_ALL, 0);
```

也可以尝试设置指定的 Locale：

```php
<?php

setlocale(LC_TIME, 'en_US.UTF-8');
```

但是需要注意，操作系统中必须已经安装并生成对应的 Locale。

如果指定的 Locale 不存在，`setlocale()` 可能无法成功切换到目标环境。

另外，对于现代国际化应用程序，还需要区分操作系统 Locale 和应用程序自身的国际化处理机制。

例如，PHP 的 `Intl` 扩展使用 ICU 提供国际化功能，在日期、数字和货币格式化等场景中通常是更合适的选择。

## 总结

Linux Locale 并不只是一个简单的语言选择机制，它定义了不同国家和地区的数据处理及显示习惯。

英语之所以拥有这么多 Locale 变体，主要是因为不同英语国家在日期、货币、数字、度量衡等方面存在地区差异。

需要记住的几个核心知识点：

1. `en_US.UTF-8` 表示使用 UTF-8 编码的美国英语环境。
2. 不同 Locale 变体代表不同国家和地区的本地化规范。
3. `/etc/locale.gen` 用于控制 Ubuntu 和 Debian 系统需要生成的 Locale。
4. `locale-gen` 用于生成配置中启用的 Locale。
5. `locale -a` 用于查看系统当前可用的 Locale。
6. 操作系统 Locale 与应用程序自身的国际化处理机制有关联，但并不是同一个概念。

理解这些基础知识之后，再遇到 Linux 系统生成 Locale 的日志，就能够快速理解每一行输出的含义，以及它们为什么存在。