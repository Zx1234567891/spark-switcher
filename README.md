# Spark Switcher

在 Windows 笔记本上选择 GLM、DeepSeek 或 Qwen，两台 NVIDIA DGX Spark 共同运行选中的模型。双机就绪后，可以用同一个模型打开 ZCode、DeepSeek Harness 桌面版或 OpenCode。

[新机部署命令](deploy/commands.md) · [完整部署指南](deploy/README.md) · [下载 Word 手册](deploy/spark-switcher-deployment-guide.docx?raw=true) · [Windows 使用指南](USAGE.md)

![切换器界面预览。GLM 已选中，DeepSeek 和 Qwen 可切换，下方可打开三种桌面客户端。](assets/readme/control-panel.png)

*图为公开版内置界面预览，以 GLM 就绪为例。*

## 在已部署的设备上切换模型

1. 接好笔记本与主 Spark 的直连网线，以及两台 Spark 间的高速互连线。在 Windows 仓库目录双击 [Launch.cmd](Launch.cmd)。
2. 选择模型并点击 **启动模型** 或 **切换模型**。控制器在同一时间只运行一款模型。如果新模型加载失败，控制器会尝试恢复此前的模型。
3. 等待 **双机服务已就绪**，点击客户端按钮。切换模型后，从切换器重新打开客户端，使它使用相应的模型配置。推理期间保持切换器打开，以维持 SSH 端口转发。
4. 要验证客户端能读写本地文件，可直接使用[离线演示材料](demo/README.md)。用完后点击 **停止模型**，释放两台 Spark 的模型内存。

## 连接和部署新设备

![Windows 切换器经 RJ45 网线和 SSH 连接主 Spark，主、从 Spark 经 ConnectX-7 RoCE 协同推理。](assets/readme/topology.svg)

Windows 通过 SSH 将模型 API 转发到本机回环地址。主 Spark 上的控制器管理两个节点，模型权重和容器镜像在两台 Spark 上各存一份。部署三款模型时，每台 Spark 至少预留 **1 TB 可用空间**。

首次部署按[命令清单](deploy/commands.md)的编号在对应设备上执行。先配置两台 Spark 的 RoCE 和 SSH，再填写[服务端配置](server/server.example.json)。在主 Spark 的仓库根目录运行预检，通过后再准备三款模型。

```bash
bash deploy/prepare.sh check
bash deploy/prepare.sh all
```

联网部署会下载并校验所需资产。使用离线介质时，按[完整部署指南](deploy/README.md)导入最终镜像与完整权重。Windows 端按[连接配置样例](connection.example.json)填写直连地址，配置专用 SSH 密钥与主机指纹，并安装所需客户端。三台设备准备好后，日常启动、切换和本地推理都可在断开外网时通过网线完成。

## 模型与本机 API

| 模型 | Windows 本机端口 | 上下文 | 单次输出配置 |
| --- | ---: | ---: | ---: |
| GLM-5.3 Flash | `8888` | 1,048,576 | 131,072 |
| DeepSeek V4.1 Flash | `18888` | 1,048,576 | 393,216 |
| Qwen3.8 Flash Next | `18300` | 262,144 | 131,072 |

表中长度单位为 token。单次输出包含思考和正文，实际额度受当轮剩余上下文约束。模型 ID、推理档位和客户端版本见 [Windows 使用指南](USAGE.md#模型配置)，配置值见 [models.json](models.json)。

以 DeepSeek 为例，界面显示就绪后，在 Windows PowerShell 查询当前模型 ID。

```powershell
(Invoke-RestMethod 'http://127.0.0.1:18888/v1/models').data.id
```

## 开发与来源

在仓库根目录运行控制器测试。

```bash
python3 -m unittest discover -s server -v
```

要重新生成上面的界面预览，可在 Windows PowerShell 中执行以下命令。

```powershell
powershell.exe -NoProfile -STA -ExecutionPolicy Bypass -File .\SparkSwitcher.ps1 -PreviewPath "$env:TEMP\spark-switcher.png"
```

仓库随附三套部署代码、模型启动组件及其许可证。品牌标志归相应权利人所有。[上游来源与版本](vendor/SOURCES.md) · [图标来源](assets/sources.md)

## 相关项目

- **Cyper Harness** 基于 DeepSeek Harness 增加本地知识库、工作区挂载和研究写作功能，插件在独立仓库发布。[查看桌面插件](https://github.com/Zx1234567891/cyper-harness)
- **TensorFold Copy Drafts** 提供 DeepSeek 双机推理的候选 token 生成与验证改动、补丁和实测结果，采用该优化时按引擎项目的说明部署。[查看引擎优化](https://github.com/Zx1234567891/tensorfold-copy-drafts)
