# Binwalk 固件识别与提取

> 分类：安全工具 / 固件分析
>
> 学习阶段：Day 1（固件识别）
>
> 最后更新：2026-12-07
>
> 关联项目：[TP-Link TL-WR886N V2.0 固件静态分析](../11-Projects/TP-Link-WR886N-Firmware-Security/01-Firmware-Security-Assessment.md)

## 1. 工具介绍

Binwalk 是一款用于嵌入式设备固件分析的开源工具，主要用来识别固件镜像中包含的文件类型、文件系统、压缩数据及其他数据结构，并支持对部分识别结果进行提取。

在路由器固件分析中，固件往往不是一个单一文件，而是由 Bootloader、系统镜像、文件系统、配置数据等多个数据区域拼接或压缩而成的二进制镜像。直接用文本编辑器打开只能看到乱码，因此需要先借助 Binwalk 做结构识别，再决定后续分析路径。

**核心定位**：Binwalk 负责"认出这块数据是什么"，`strings` / `grep` 负责"读出里面写了什么"。两者分工不同，不要混为一谈。

## 2. 工作原理

### 2.1 文件签名（File Signature）

Binwalk 的核心是**签名扫描**：按内置规则扫描二进制数据，寻找符合特定文件头特征（魔数）的字节序列，从而定位 embedded file / 压缩块 / 文件系统的起始位置。

常见文件签名：

| 文件类型 | 常见文件签名        |
| ---- | ------------- |
| ELF  | `7F 45 4C 46` |
| ZIP  | `50 4B 03 04` |
| PNG  | `89 50 4E 47` |
| GZIP | `1F 8B`       |

例如在偏移 `0x2000` 处出现 `1F 8B`，Binwalk 会报告此处为 gzip 数据。

### 2.2 三种扫描模式

| 模式   | 参数   | 作用                          |
| ---- | ---- | --------------------------- |
| 签名扫描 | 默认   | 按文件头特征识别嵌入的文件、压缩块、文件系统      |
| 熵分析  | `-E` | 观察数据"有规律"还是"压缩/加密"，辅助判断数据边界 |
| 指令扫描 | `-A` | 识别可执行代码，辅助判断 CPU 架构         |

### 2.3 从识别到确证

签名命中先告诉我们"这块数据大概是什么"，真正下结论要靠提取和交叉验证。TP-Link 项目里就是一步步做实的：

- Binwalk 扫出 LZMA 压缩块，标准 `unsquashfs` 解不动 → 判定它不是标准 SquashFS，而是 TP-Link 定制的 LZMA 方案；改用 Binwalk 自带处理 + 手动 LZMA 解压，成功拿到根文件系统。
- A200 的 `file` 结果是 "AppleSoft BASIC"，明显不靠谱 → 再用 `binwalk A200` 扫出 VxWorks 签名、`strings` 提取版本串，交叉印证后确认是 VxWorks 5.5.1。

**每一层结论都有对应证据支撑，识别只是起点，验证才是落点。**

## 3. 常用命令

```bash
# 查看原始固件文件类型（第一层粗判，固件场景容易失效）
file wr886ngv2.bin

# 签名扫描：识别固件内部结构
binwalk wr886ngv2.bin

# 自动提取可识别的数据
binwalk -e wr886ngv2.bin

# 递归解包（提取结果里还有嵌套时）
binwalk -Me wr886ngv2.bin

# 主动扫描 LZMA 压缩（TP-Link 固件常用）
binwalk -Z wr886ngv2.bin

# 熵分析 / 指令扫描
binwalk -E wr886ngv2.bin
binwalk -A wr886ngv2.bin
```

不同版本的提取行为和依赖不同。

## 4. 扫描结果说明

Binwalk 输出的常见字段：

| 字段          | 含义          |
| ----------- | ----------- |
| DECIMAL     | 十进制偏移量      |
| HEXADECIMAL | 十六进制偏移量     |
| DESCRIPTION | 识别到的数据类型或结构 |

示例：

```
DECIMAL       HEXADECIMAL     DESCRIPTION
8192          0x2000          gzip compressed data
32768         0x8000          Squashfs filesystem
```

**Offset（偏移量）** 表示对应数据在**原始固件文件**中的位置，从文件开头（0）算起，`0x2000` 即第 8192 字节。注意它**不是**提取后文件系统里的目录路径。

一个有意思的联系：用 `binwalk -e` 提取出的文件，常常直接以十六进制 offset 命名。TP-Link 项目里记录的 `37BC`、`A200`、`C4500`、`C3240` 等文件名，正是这种"以偏移量为名"的产物。

## 5. 固件分析五步流程

固件分析可以理解为层层剥洋葱，每一步的输出是下一步的输入：

1. **识别**：`file` / `binwalk` 判断类型与结构。
2. **解包**：`binwalk -e` 等分离内部数据。
3. **内容分析**：`strings` / `grep` 抽取文本、搜索敏感词。
4. **结构重建**：还原目录、配置、启动逻辑。
5. **漏洞挖掘**：结合组件版本对照 CVE、验证问题。

## 6. 项目实践：TP-Link TL-WR886N V2.0

### 6.1 样本信息（已确认，来自复盘记录）

| 项目   | 内容                                              |
| ---- | ----------------------------------------------- |
| 设备型号 | TP-Link TL-WR886N 千兆版 V2.0                      |
| 固件版本 | 标准版 170513（2017-05-13）                          |
| 固件文件 | `wr886ngv2.bin`（约 1.28 MB）                      |
| MD5  | `bf2c9226a119045028f3b71c60ddd1bd`              |
| 主芯片  | Qualcomm Atheros QCA9563（MIPS）                  |
| 操作系统 | VxWorks 5.5.1（编译日期 2017-05-13，与固件版本一致）          |
| 环境   | Linux 虚拟机                                       |
| 工具   | binwalk v2.4.3、file、strings、grep、squashfs-tools |

### 6.2 亲手复现：原始固件扫描

在 Linux 虚拟机里执行：

```bash
cd ~/firmware
binwalk wr886ngv2.bin
```

输出的关键条目（DECIMAL / HEXADECIMAL / DESCRIPTION）：

| 十六进制偏移                                        | 描述                                                                                          | 解读                             |
| --------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------ |
| `0x3280`                                      | U-Boot version string, "U-Boot 1.1.4 (May 5 2016 - 09:35:09)"                               | 引导程序版本串                        |
| `0x377C`                                      | uImage header, ... OS: Linux, CPU: MIPS, compression type: lzma, image name: "u-boot image" | ⚠️ 这里的 "OS: Linux" 是误导信息，见 6.6 |
| `0x37BC`                                      | LZMA compressed data, uncompressed size: 59996 bytes                                        | 解压后即 U-Boot                    |
| `0xA200`                                      | LZMA compressed data, uncompressed size: 2393440 bytes                                      | 解压后为主镜像                        |
| `0xC3240` / `0xC36ED` / `0xC3C49` / `0xC3D2C` | LZMA compressed data                                                                        | 根文件系统散块                        |

📷 证据：[原始固件扫描截图](./images/binwalk-01-scan-original.png)

### 6.3 亲手复现：提取与文件类型核对

```bash
binwalk -e wr886ngv2.bin
cd ~/firmware/_wr886ngv2.bin.extracted
ls -lh A200 C4500 C3240 C46C3 37BC
file A200 C4500 C3240 C46C3 37BC
```

`file` 给出的实际类型：

| 文件      | 大小   | `file` 识别结果                                        |
| ------- | ---- | -------------------------------------------------- |
| `A200`  | 2.3M | AppleSoft BASIC program data, first line number 16 |
| `C4500` | 493  | PEM RSA private key                                |
| `C3240` | 1.7K | PEM certificate                                    |
| `C46C3` | 2.8K | ASCII text                                         |
| `37BC`  | 59K  | data                                               |

**两个值得记住的实测结论：**

1. `file` 把 `A200` 误判成了 "AppleSoft BASIC program data"——因为 VxWorks 镜像没有标准 magic，工具只能猜。**这正是"file 只能做第一层粗判、固件场景容易失效"的活例子。**
2. `C3240` 实际是 PEM 证书、`C4500` 是 PEM RSA 私钥，不是笼统的"根文件系统散文件"。之前复盘记录里的笼统说法，被这次实测纠正了。

📷 证据：[提取目录与文件分类截图](./images/binwalk-02-file-types.png) · [提取目录生成截图](./images/binwalk-05-extracted-dir.png)

### 6.4 亲手复现：A200 内部结构

对提取出来的主镜像单独扫描：

```bash
binwalk A200
```

关键命中（DECIMAL / HEXADECIMAL / DESCRIPTION）：

| 十六进制偏移（在 A200 内） | 描述                                                                             |
| ---------------- | ------------------------------------------------------------------------------ |
| `0x1E5D30`       | VxWorks operating system version "5.5.1", compiled: "May 13 2017, 13:35:07"    |
| `0x1EDEC`        | VxWorks WIND kernel version "2.6"                                              |
| `0x1ED8F0`       | Copyright string: "Copyright (C) 2001-2011 by TP-LINK TECHNOLOGIES CO., LTD."  |
| `0x1FD2E`        | PEM certificate                                                                |
| `0x1FD32`        | PEM RSA private key                                                            |
| —                | Certificate in DER format (x509 v3) × 2、CRC32 / SHA1 / SHA256 常量表、XML document |

这里直接扫出了 **VxWorks version 5.5.1** 和编译时间 **May 13 2017 13:35:07**，与固件的 170513 版本日期一致。

📷 证据：[A200 内部结构截图](./images/binwalk-03-a200-internal.png)

### 6.5 亲手复现：版本交叉验证

```bash
strings -a A200 | grep -i "vxworks"
strings -a A200 | grep -iE "5\.5\.1|170513"
```

输出里能看到 `VxWorks`、`VxWorks 5.5.1`、`vxWorks/5.5 UPnP/1.0 %s/%s` 等字符串，和 6.4 的 binwalk 结果相互印证。

**这里要修正一个旧说法**：之前复盘里写"binwalk 只负责认出 VxWorks，strings 才读出 5.5.1"。实测证明 binwalk 本身就扫出了版本串和编译时间，strings 是交叉验证而不是唯一来源。**以实测为准。**

> 截图里还出现了固件自带的内网地址（`192.168.1.x`）和厂商构建路径（`D:\jenkins\workspace\...`），这些是固件内部的字符串，不是本机信息。公开仓库若需脱敏，替换截图即可。

📷 证据：[VxWorks 版本交叉验证截图](./images/binwalk-04-vxworks-crosscheck.png)

### 6.6 实测纠正的认知偏差

- **`uImage header` 里的 "OS: Linux, CPU: MIPS" 不能当真**：它是跨产品共用的默认串，A200 实测是 VxWorks 5.5.1。判断系统类型要看具体签名和版本串。
- **`binwalk -A` 不会生成提取目录**：产生 `_wr886ngv2.bin.extracted/` 的是 `binwalk -e`（提取）。`-A` 是指令扫描，用来识别 CPU 架构，两者别混。

### 6.7 排障记录（来自复盘记录）

- binwalk 2.4.3 曾与 capstone 5.x 冲突，报 `CS_ARCH_ARM64`；处理方式是把 `disasm.py` 里的 `CS_ARCH_ARM64` 改为 `CS_ARCH_AARCH64`。
- 官网下载遇到 403，用浏览器 UA + Referer 伪装绕过；压缩包内中文名 GBK 乱码，用 `find -name "*.bin"` 直接定位固件，不手输乱码目录名。

## 7. 分析注意事项

- 把 Binwalk 的识别结果当线索，最终结论要靠提取和验证做实。
- 签名命中只是起点，文件是否完整可用要进一步检查。
- 提取失败不一定是固件损坏，也可能是格式、压缩方式或工具支持问题。
- 对识别出的关键文件要逐个核对真实类型，避免仅凭文件名判断作用。
- 判断操作系统类型要依赖签名与版本串的实锤，而非可能复用的默认字符串。

## 8. 自检

不看上文，尝试回答：

1. Binwalk 通过什么方式识别固件中的数据结构？
2. Offset 表示什么？它和提取后的目录路径有什么区别？
3. 签名扫描、熵分析、指令扫描各自的作用是什么？
4. Binwalk 扫描和提取有什么区别？
5. 为什么"识别到 SquashFS 签名"不能直接当作"文件系统完整可用"的结论？

## 9. 参考资料

- 官方文档：<https://github.com/ReFirmLabs/binwalk>
- 相关实验或项目：[TP-Link 静态分析记录](../11-Projects/TP-Link-WR886N-Firmware-Security/02-Static-Analysis-Record.md)
- 固件五步流程：[固件安全评估](../11-Projects/TP-Link-WR886N-Firmware-Security/01-Firmware-Security-Assessment.md)
