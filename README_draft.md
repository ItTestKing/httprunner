# HttpRunner

[![Github Actions](https://github.com/httprunner/httprunner/actions/workflows/unittest.yml/badge.svg)](https://github.com/httprunner/httprunner/actions)
[![codecov](https://codecov.io/gh/httprunner/httprunner/branch/master/graph/badge.svg)](https://codecov.io/gh/httprunner/httprunner)
[![Go Reference](https://pkg.go.dev/badge/github.com/httprunner/httprunner.svg)](https://pkg.go.dev/github.com/httprunner/httprunner)
[![downloads](https://pepy.tech/badge/httprunner)](https://pepy.tech/project/httprunner)
[![pypi version](https://img.shields.io/pypi/v/httprunner.svg)](https://pypi.python.org/pypi/httprunner)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

**HttpRunner** 是一款开源的一站式 API 测试工具，支持 HTTP(S)/HTTP2/WebSocket/RPC 等网络协议，涵盖接口测试、性能测试、数字体验监测 (DEM) 等多种测试类型。

![flow chart](https://httprunner.com/image/hrp-flow.jpg)

[版本发布日志](docs/CHANGELOG.md) | [English](README.en.md)

---

## 特性

| 能力 | 说明 |
|------|------|
| **多协议支持** | HTTP(S)/HTTP2/WebSocket，可扩展 TCP/UDP/RPC |
| **多格式用例** | YAML / JSON / Go Test / pytest，格式间可互相转换 |
| **双执行引擎** | Go 引擎（高性能）+ Python/pytest 引擎（丰富生态） |
| **录制生成** | 从 HAR / Postman / Swagger / curl 一键生成测试用例 |
| **复杂场景编排** | variables / extract / validate / hooks 机制，支持任意复杂业务场景 |
| **插件化扩展** | 支持 Go / Python / Java 自定义函数，hashicorp plugin & go plugin 双模式 |
| **性能测试** | 无需额外工作即可压测；单机 1w+ VUM，支持分布式发压 |
| **网络性能采集** | DNS 解析、TCP 连接、SSL 握手、网络传输等全链路指标 |
| **移动端支持** | 内置 Android (adb) 和 iOS 设备管理与 UI 自动化能力 |
| **跨平台部署** | 单一二进制分发，macOS / Linux / Windows 一键安装 |

## 快速开始

### 安装

```bash
bash -c "$(curl -ksSL https://httprunner.com/script/install.sh)"
```

安装完成后即可使用 `hrp` 命令行工具：

```bash
hrp -v          # 查看版本
hrp -h          # 查看帮助
```

### 创建脚手架项目

```bash
hrp startproject demo
```

### 运行测试

```bash
# 使用 Go 引擎运行
hrp run demo/testcases/

# 使用 pytest 引擎运行
hrp pytest demo/testcases/
```

### 性能测试

```bash
hrp boom demo/testcases/ --spawn-count 100 --spawn-rate 10
```

### 用例转换

```bash
# 将 HAR 文件转换为 YAML 测试用例
hrp convert --to-yaml demo.har
```

## CLI 命令一览

| 命令 | 说明 |
|------|------|
| `hrp run` | 使用 Go 引擎运行接口测试 |
| `hrp pytest` | 使用 pytest 引擎运行接口测试 |
| `hrp boom` | 执行性能 / 压力测试 |
| `hrp convert` | 多源格式转换为 YAML/JSON/gotest/pytest 用例 |
| `hrp build` | 构建自定义插件 |
| `hrp startproject` | 创建脚手架项目 |
| `hrp adb` | Android 设备管理工具 |
| `hrp ios` | iOS 设备管理工具 |

## 项目结构

```
httprunner/
├── hrp/                    # Go 核心引擎
│   ├── cmd/                # CLI 命令入口
│   │   ├── cli/main.go     # 主程序入口
│   │   ├── adb/            # Android 设备管理命令
│   │   └── ios/            # iOS 设备管理命令
│   └── pkg/                # 核心功能包
│       ├── boomer/         # 性能测试引擎 (基于 locust/boomer)
│       ├── convert/        # 用例格式转换
│       ├── gadb/           # Android ADB 协议实现
│       ├── gidevice/       # iOS 设备通信协议
│       ├── httpstat/       # HTTP 网络性能指标采集
│       └── uixt/           # UI 自动化测试扩展
├── httprunner/             # Python SDK
├── examples/               # 示例项目
└── docs/                   # 文档
```

## 设计理念

- **约定大于配置** - 测试用例采用标准化结构，格式统一，便于协作维护
- **标准开放** - 基于 HAR / Postman / Swagger / curl / JMeter 等开放标准，轻松对接
- **一次投入多维复用** - 一套脚本同时覆盖接口测试、性能测试、数字体验监测
- **融入最佳工程实践** - 面向网络协议的一站式测试解决方案

## 开发

### 环境要求

- Go 1.18+
- Python 3.7+（使用 pytest 引擎时需要）

### 构建

```bash
cd hrp/cmd/cli
go build -o hrp
```

### 运行测试

```bash
go test ./...
```

## 用户案例

<a href="https://httprunner.com/docs/cases/dji-ibg"><img src="https://httprunner.com/image/logo/dji.jpeg" title="大疆" width="60"></a>
<a href="https://httprunner.com/docs/cases/youmi"><img src="https://httprunner.com/image/logo/youmi.png" title="有米科技" width="60"></a>
<a href="https://httprunner.com/docs/cases/umcare"><img src="https://httprunner.com/image/logo/umcare.png" title="通用环球医疗" width="100"></a>
<a href="https://httprunner.com/docs/cases/mihoyo"><img src="https://httprunner.com/image/logo/miHoYo.png" title="米哈游" width="100"></a>

## 相关链接

- 官网：https://httprunner.com
- GitHub：https://github.com/httprunner/httprunner
- PyPI：https://pypi.python.org/pypi/httprunner

## License

[Apache-2.0](LICENSE)
