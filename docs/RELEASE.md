# Release Guide

这份文档用于把项目整理成“别人可以下载使用”的 GitHub Release。

## 目标

发布时分清三件事:

1. 仓库源码是否完整
2. 可执行产物是否能启动
3. LuckMail 是否随产物一起发布，还是要求用户自行放置

## 发布前检查

在仓库根目录执行:

```bash
git status
python webui.py --host 127.0.0.1 --port 8000
```

确认点:

1. 工作区干净
2. 页面可打开
3. “邮箱服务”页有 LuckMail 添加入口
4. “注册设置”页邮箱服务下拉里有 LuckMail

## LuckMail 发布策略

有两种做法。

### 方案 A：Release 不内置 LuckMail SDK

适合:

- SDK 不方便公开分发
- SDK 来自商业服务或私有代码

做法:

1. Release 里只放程序本体
2. 在 Release 说明里明确写:
   `如需 LuckMail，请将 SDK 放到 luckmail/ 或 tools/luckmail/`

### 方案 B：Release 内置 LuckMail SDK

适合:

- 你有权限把 SDK 随程序一起分发

打包前把 SDK 放到下面任意位置:

```text
luckmail/__init__.py
```

或:

```text
tools/luckmail/__init__.py
```

当前 `codex_register.spec` 会在打包时自动收集这两个位置中的一个。

## 本地打包

### macOS / Linux

```bash
bash build.sh
```

### Windows

```bat
build.bat
```

默认产物示例:

```text
dist/codex-console-macos-arm64
dist/codex-console-linux-x86_64
dist/codex-console-windows-AMD64.exe
```

## 打包后检查

拿产物做最少一次冷启动验证:

```bash
./dist/codex-console-macos-arm64 --host 127.0.0.1 --port 8001
```

检查:

1. 程序能启动
2. 首页能打开
3. 静态资源不丢
4. LuckMail 相关页面存在
5. 如果内置了 LuckMail SDK，运行时不会报 “未找到 LuckMail SDK”

## 推荐的 Release 附件

建议不要直接上传裸二进制，最好打包成压缩包。

示例:

```text
codex-console-macos-arm64.zip
codex-console-linux-x86_64.tar.gz
codex-console-windows-x64.zip
```

压缩包内建议包含:

```text
codex-console(.exe)
README.md
.env.example
```

如果你希望开箱即用，也可以附带一个空的:

```text
data/
logs/
```

但不要把你自己的真实数据库、日志、账号数据打进去。

## 发布到 GitHub

最基本流程:

```bash
git tag v1.0.5
git push origin main
git push origin v1.0.5
```

然后到 GitHub 的 `Releases` 页面:

1. 选择刚推送的 tag
2. 填写版本说明
3. 上传压缩包附件

## Release 说明建议包含

建议写清楚以下信息:

1. 支持的系统
2. 默认启动方式
3. LuckMail 是否内置
4. 如果未内置，SDK 应放到哪里
5. 首次访问地址和默认端口

示例:

```text
- 默认启动后访问 http://127.0.0.1:8000
- 如需 LuckMail，请将 SDK 放到程序同级的 luckmail/ 或 tools/luckmail/
- data/ 和 logs/ 会在首次运行时自动创建
```
