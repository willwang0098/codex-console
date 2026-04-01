# codex-console

基于 [cnlimiter/codex-manager](https://github.com/cnlimiter/codex-manager) 持续修复和维护的增强版本。

这个版本的目标很直接: 把近期 OpenAI 注册链路里那些“昨天还能跑，今天突然翻车”的坑补上，让注册、登录、拿 token、打包运行都更稳一点。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)

## QQ群

- 交流群: https://qm.qq.com/q/ZTCKxawxeo

## 致谢

首先感谢上游项目作者 [cnlimiter](https://github.com/cnlimiter) 提供的优秀基础工程。

本仓库是在原项目思路和结构之上进行兼容性修复、流程调整和体验优化，适合作为一个“当前可用的修复维护版”继续使用。

## 这个分支修了什么

为适配当前注册链路，这个分支重点补了下面几个问题:

1. 新增 Sentinel POW 求解逻辑  
   OpenAI 现在会强制校验 Sentinel POW，原先直接传空值已经不行了，这里补上了实际求解流程。

2. 注册和登录拆成两段  
   现在注册完成后通常不会直接返回可用 token，而是跳转到绑定手机或后续页面。  
   本分支改成“先注册成功，再单独走一次登录流程拿 token”，避免卡死在旧逻辑里。

3. 去掉重复发送验证码  
   登录流程里服务端本身会自动发送验证码邮件，旧逻辑再手动发一次，容易让新旧验证码打架。  
   现在改成直接等待系统自动发来的那封验证码邮件。

4. 修复重新登录流程的页面判断问题  
   针对重新登录时页面流转变化，调整了登录入口和密码提交逻辑，减少卡在错误页面的情况。

5. 优化终端和 Web UI 提示文案  
   保留可读性的前提下，把一些提示改得更友好一点，出错时至少不至于像在挨骂。

## 核心能力

- Web UI 管理注册任务和账号数据
- 支持批量注册、日志实时查看、基础任务管理
- 支持多种邮箱服务接码
- 支持 SQLite 和远程 PostgreSQL
- 支持打包为 Windows/Linux/macOS 可执行文件
- 更适配当前 OpenAI 注册与登录链路

## 环境要求

- Python 3.10+
- `uv`（推荐）或 `pip`
- Git

## 安装依赖

```bash
# 使用 uv（推荐）
uv sync

# 或使用 pip
pip install -r requirements.txt
```

推荐的首次启动流程:

```bash
git clone https://github.com/willwang0098/codex-console.git
cd codex-console
uv sync
python webui.py --host 127.0.0.1 --port 8000
```

## 环境变量配置

可选。复制 `.env.example` 为 `.env` 后按需修改:

```bash
cp .env.example .env
```

常用变量如下:

| 变量 | 说明 | 默认值 |
| --- | --- | --- |
| `APP_HOST` | 监听主机 | `0.0.0.0` |
| `APP_PORT` | 监听端口 | `8000` |
| `APP_ACCESS_PASSWORD` | Web UI 访问密钥 | `admin123` |
| `APP_DATABASE_URL` | 数据库连接字符串 | `data/database.db` |

优先级:

`命令行参数 > 环境变量(.env) > 数据库设置 > 默认值`

## 启动 Web UI

```bash
# 默认启动（127.0.0.1:8000）
python webui.py

# 指定地址和端口
python webui.py --host 0.0.0.0 --port 8080

# 调试模式（热重载）
python webui.py --debug

# 设置 Web UI 访问密钥
python webui.py --access-password mypassword

# 组合参数
python webui.py --host 0.0.0.0 --port 8080 --access-password mypassword
```

说明:

- `--access-password` 的优先级高于数据库中的密钥设置
- 该参数只对本次启动生效
- 打包后的 exe 也支持这个参数

例如:

```bash
codex-console.exe --access-password mypassword
```

启动后访问:

[http://127.0.0.1:8000](http://127.0.0.1:8000)

## 数据目录

运行过程中会自动生成下面这些本地目录，默认都不会提交到 Git:

- `data/`：SQLite 数据库、账号数据、LuckMail 状态缓存
- `logs/`：运行日志
- `dist/`：PyInstaller 打包产物

如果你是第一次启动，看不到这些目录是正常的，程序跑起来后会按需创建。

## 邮箱服务说明

当前 Web UI 已支持以下邮箱类型:

- `Tempmail.lol`
- `Outlook`
- `MoeMail`
- `Temp-Mail` 自部署
- `DuckMail`
- `Freemail`
- `CloudMail`
- `IMAP 邮箱`
- `LuckMail`

邮箱服务统一在 Web UI 的“邮箱服务”页面里配置。

## LuckMail SDK 安装与放置

LuckMail 不是仓库内默认附带的公开依赖。为了避免把第三方 SDK 或私有代码直接打进仓库，推荐使用下面两种方式之一。

### 方式 1：安装到当前 Python 环境

如果你手里拿到的是一个可安装的 `luckmail` Python 包，直接装到当前环境即可:

```bash
uv pip install /path/to/luckmail
```

或者:

```bash
pip install /path/to/luckmail
```

### 方式 2：以本地目录方式放入项目

如果你拿到的是源码目录，推荐放在下面任意一个位置:

```text
codex-console/
├── luckmail/
│   ├── __init__.py
│   └── ...
```

或:

```text
codex-console/
├── tools/
│   └── luckmail/
│       ├── __init__.py
│       └── ...
```

要求是最终目录中必须存在:

```text
luckmail/__init__.py
```

或:

```text
tools/luckmail/__init__.py
```

程序启动后，如果 LuckMail 运行时不可导入，注册任务会直接报错并提示你检查 SDK 路径。

### LuckMail 配置项

在“邮箱服务 -> 添加服务”里新增 LuckMail 时，常用字段如下:

| 字段 | 说明 | 常见值 |
| --- | --- | --- |
| `base_url` | 平台地址 | `https://mails.luckyous.com/` |
| `api_key` | 平台 API Key | `ak_xxx` |
| `project_code` | 项目编码 | `openai` |
| `email_type` | 邮箱类型 | `ms_graph` |
| `preferred_domain` | 优先域名 | `outlook.com` |
| `poll_interval` | 轮询验证码间隔 | `3` |

说明:

- 程序会优先尝试复用 LuckMail 已购邮箱
- 如果已购库存列表读取失败，当前版本不会盲目继续新购，避免误判库存后又报“余额不足”
- LuckMail 的注册成功/失败结果会写入本地状态文件，避免重复撞同一个邮箱

## Docker 部署

### 使用 docker-compose

```bash
docker-compose up -d
```

你可以在 `docker-compose.yml` 中修改环境变量，比如端口和访问密码。

### 使用 docker run

```bash
docker run -d \
  -p 1455:1455 \
  -e WEBUI_HOST=0.0.0.0 \
  -e WEBUI_PORT=1455 \
  -e WEBUI_ACCESS_PASSWORD=your_secure_password \
  -v $(pwd)/data:/app/data \
  --name codex-console \
  ghcr.io/<yourname>/codex-console:latest
```

说明:

- `WEBUI_HOST`: 监听主机，默认 `0.0.0.0`
- `WEBUI_PORT`: 监听端口，默认 `1455`
- `WEBUI_ACCESS_PASSWORD`: Web UI 访问密码
- `DEBUG`: 设为 `1` 或 `true` 可开启调试模式
- `LOG_LEVEL`: 日志级别，例如 `info`、`debug`

注意:

`-v $(pwd)/data:/app/data` 很重要，这会把数据库和账号数据持久化到宿主机。否则容器一重启，数据也可能跟着表演消失术。

## 使用远程 PostgreSQL

```bash
export APP_DATABASE_URL="postgresql://user:password@host:5432/dbname"
python webui.py
```

也支持 `DATABASE_URL`，但优先级低于 `APP_DATABASE_URL`。

## 打包为可执行文件

```bash
# Windows
build.bat

# Linux/macOS
bash build.sh
```

如果你要把 LuckMail 一起打进可执行文件，打包前先确认以下两者至少满足一个:

- 当前 Python 环境里已经能 `import luckmail`
- 项目根目录存在 `luckmail/` 或 `tools/luckmail/`

当前 `codex_register.spec` 已支持在打包时自动收集本地 vendored LuckMail SDK。

Windows 打包完成后，默认会在 `dist/` 目录生成类似下面的文件:

```text
dist/codex-console-windows-X64.exe
```

如果打包失败，优先检查:

- Python 是否已加入 PATH
- 依赖是否安装完整
- 杀毒软件是否拦截了 PyInstaller 产物
- 终端里是否有更具体的报错日志

## 给别人下载使用的推荐发布方式

推荐同时维护两部分:

1. GitHub 仓库
   放源码、README、更新记录
2. GitHub Releases
   放打包后的压缩包或可执行文件

推荐的 Release 附件结构:

```text
codex-console-macos-arm64.zip
codex-console-linux-x86_64.tar.gz
codex-console-windows-x64.zip
```

如果 Release 不打算内置 LuckMail SDK，建议在 Release 页面写清楚:

- LuckMail 需要用户自行放入 `luckmail/` 或 `tools/luckmail/`
- 或者使用不依赖 LuckMail 的其他邮箱服务

## Release 打包清单

发布前建议至少确认以下几点:

1. `git status` 干净，没有把 `data/`、`logs/`、数据库文件打进去。
2. `python webui.py --host 127.0.0.1 --port 8000` 能正常启动。
3. Web UI 的“邮箱服务”页面里能看到 LuckMail。
4. Web UI 的“注册设置”页面里能选择 LuckMail。
5. `bash build.sh` 或 `build.bat` 能生成 `dist/` 产物。
6. 如果需要 LuckMail，确认产物中已包含本地 SDK，或在说明里明确要求用户自行放置。

更完整的发布步骤见:

- [docs/RELEASE.md](docs/RELEASE.md)

## 项目定位

这个仓库更适合作为:

- 原项目的修复增强版
- 当前注册链路的兼容维护版
- 自己二次开发的基础版本

如果你准备公开发布，建议在仓库描述里明确写上:

`Forked and fixed from cnlimiter/codex-manager`

这样既方便别人理解来源，也对上游作者更尊重。

## 仓库命名

当前仓库名:

`codex-console`

## 免责声明

本项目仅供学习、研究和技术交流使用，请遵守相关平台和服务条款，不要用于违规、滥用或非法用途。

因使用本项目产生的任何风险和后果，由使用者自行承担。
